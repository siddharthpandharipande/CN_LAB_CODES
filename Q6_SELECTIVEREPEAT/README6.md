# 1) Sender Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/socket.h>
#include <arpa/inet.h>
#include <sys/time.h>
#include <errno.h>

#define PORT 9000
#define MAX 100

struct Config
{
    int n, windowSize, Tt, Tp, lostFrame;
};

struct Frame
{
    int frameNo;
    int attempt;
    int sendTime;
};

struct Ack
{
    int ackNo;
    int ackTime;
};

int sendAll(int sock, void *data, int size)
{
    int total = 0, bytes;

    while (total < size)
    {
        bytes = send(sock, (char *)data + total,
                     size - total, 0);

        if (bytes <= 0)
            return 0;

        total += bytes;
    }

    return 1;
}

int recvAll(int sock, void *data, int size)
{
    int total = 0, bytes;

    while (total < size)
    {
        bytes = recv(sock, (char *)data + total,
                     size - total, 0);

        if (bytes < 0)
        {
            if ((errno == EAGAIN || errno == EWOULDBLOCK)
                && total == 0)
                return -1;

            return 0;
        }

        if (bytes == 0)
            return 0;

        total += bytes;
    }

    return 1;
}

int main()
{
    int sock, i, base, end;
    int currentTime = 0;
    int totalTransmitted = 0;
    int totalACK = 0;
    int attempts[MAX] = {0};
    int acked[MAX] = {0};
    int sendTime[MAX] = {0};

    struct sockaddr_in receiver;
    struct Config config;
    struct Frame frame;
    struct Ack ack;
    struct timeval timeout;

    sock = socket(AF_INET, SOCK_STREAM, 0);

    if (sock < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    receiver.sin_family = AF_INET;
    receiver.sin_port = htons(PORT);
    receiver.sin_addr.s_addr = inet_addr("127.0.0.1");

    if (connect(sock, (struct sockaddr *)&receiver,
                sizeof(receiver)) < 0)
    {
        perror("Connection failed");
        close(sock);
        return 1;
    }

    printf("Connected to Receiver using TCP\n");

    printf("Enter number of frames: ");
    scanf("%d", &config.n);

    printf("Enter window size: ");
    scanf("%d", &config.windowSize);

    printf("Enter Transmission Time (Tt): ");
    scanf("%d", &config.Tt);

    printf("Enter Propagation Time (Tp): ");
    scanf("%d", &config.Tp);

    printf("Enter frame number to simulate loss (0 for no loss): ");
    scanf("%d", &config.lostFrame);

    if (config.n <= 0 || config.n >= MAX ||
        config.windowSize <= 0 ||
        config.windowSize > config.n ||
        config.Tt <= 0 || config.Tp < 0 ||
        config.lostFrame < 0 ||
        config.lostFrame > config.n)
    {
        printf("Invalid input\n");
        close(sock);
        return 1;
    }

    if (!sendAll(sock, &config, sizeof(config)))
    {
        printf("Setup transmission failed\n");
        close(sock);
        return 1;
    }

    // Set socket timeout to 2 seconds
    timeout.tv_sec = 2;
    timeout.tv_usec = 0;

    setsockopt(sock, SOL_SOCKET, SO_RCVTIMEO,
               &timeout, sizeof(timeout));

    printf("\n--- SELECTIVE REPEAT SENDER WINDOW ---\n");

    base = 1;

    while (base <= config.n)
    {
        end = base + config.windowSize - 1;

        if (end > config.n)
            end = config.n;

        printf("\nCurrent Sender Window: ");

        for (i = base; i <= end; i++)
            printf("[%d] ", i);

        printf("\n");

        // Initially transmit all frames in the window
        for (i = base; i <= end; i++)
        {
            if (!acked[i])
            {
                frame.frameNo = i;
                frame.attempt = ++attempts[i];
                frame.sendTime = currentTime;

                sendTime[i] = currentTime;

                printf("\nTime: %d\n", currentTime);
                printf("Sending Frame: %d\n", i);
                printf("Transmission Attempt: %d\n",
                       frame.attempt);

                printf("Timer started for Frame %d\n", i);

                printf("Timer expiry time: %d\n",
                       sendTime[i] +
                       2 * config.Tt + 2 * config.Tp);

                if (!sendAll(sock, &frame, sizeof(frame)))
                {
                    printf("Frame transmission failed\n");
                    close(sock);
                    return 1;
                }

                totalTransmitted++;

                currentTime += config.Tt;
            }
        }

        // Receive individual acknowledgements
        while (1)
        {
            int completed = 1;

            for (i = base; i <= end; i++)
            {
                if (!acked[i])
                {
                    completed = 0;
                    break;
                }
            }

            if (completed)
                break;

            int result = recvAll(sock, &ack, sizeof(ack));

            if (result == -1)
            {
                printf("\nTIMEOUT OCCURRED!\n");

                // Retransmit only frames without ACK
                for (i = base; i <= end; i++)
                {
                    if (!acked[i])
                    {
                        printf("\nTimer expired for Frame %d\n", i);

                        currentTime = sendTime[i] +
                                      2 * config.Tt +
                                      2 * config.Tp;

                        frame.frameNo = i;
                        frame.attempt = ++attempts[i];
                        frame.sendTime = currentTime;

                        sendTime[i] = currentTime;

                        printf("Retransmitting only Frame %d\n", i);
                        printf("Transmission Attempt: %d\n",
                               frame.attempt);

                        if (!sendAll(sock, &frame, sizeof(frame)))
                        {
                            printf("Retransmission failed\n");
                            close(sock);
                            return 1;
                        }

                        totalTransmitted++;

                        printf("New Timer Expiry: %d\n",
                               sendTime[i] +
                               2 * config.Tt + 2 * config.Tp);

                        currentTime += config.Tt;
                    }
                }
            }
            else if (result == 0)
            {
                printf("Receiver disconnected\n");
                close(sock);
                return 1;
            }
            else
            {
                if (ack.ackNo >= base &&
                    ack.ackNo <= end &&
                    !acked[ack.ackNo])
                {
                    acked[ack.ackNo] = 1;
                    totalACK++;

                    printf("\nACK %d received at time %d\n",
                           ack.ackNo, ack.ackTime);

                    printf("Timer stopped for Frame %d\n",
                           ack.ackNo);

                    if (ack.ackTime > currentTime)
                        currentTime = ack.ackTime;
                }
                else
                {
                    printf("\nDuplicate or invalid ACK: %d\n",
                           ack.ackNo);
                }
            }
        }

        // Slide the window after all its frames are acknowledged
        printf("\nAll frames in current window acknowledged.\n");

        base = end + 1;

        if (base <= config.n)
        {
            printf("Sender Window slides forward.\n");
        }
    }

    frame.frameNo = -1;
    frame.attempt = 0;
    frame.sendTime = 0;

    sendAll(sock, &frame, sizeof(frame));

    printf("\n--- TRANSMISSION COMPLETED ---\n");
    printf("Total Transmitted Frames: %d\n", totalTransmitted);
    printf("Total ACK Received: %d\n", totalACK);
    printf("Total Sender Time: %d\n", currentTime);

    close(sock);

    return 0;
}
```

# 2) Receiver Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>

#define PORT 9000
#define MAX 100

struct Config
{
    int n, windowSize, Tt, Tp, lostFrame;
};

struct Frame
{
    int frameNo;
    int attempt;
    int sendTime;
};

struct Ack
{
    int ackNo;
    int ackTime;
};

int sendAll(int sock, void *data, int size)
{
    int total = 0, bytes;

    while (total < size)
    {
        bytes = send(sock, (char *)data + total,
                     size - total, 0);

        if (bytes <= 0)
            return 0;

        total += bytes;
    }

    return 1;
}

int recvAll(int sock, void *data, int size)
{
    int total = 0, bytes;

    while (total < size)
    {
        bytes = recv(sock, (char *)data + total,
                     size - total, 0);

        if (bytes <= 0)
            return 0;

        total += bytes;
    }

    return 1;
}

int main()
{
    int serverSock, clientSock;
    int expectedFrame = 1;
    int totalReceived = 0;
    int totalTime = 0;
    int lostOnce = 0;

    int received[MAX] = {0};

    struct sockaddr_in server, client;
    socklen_t len = sizeof(client);

    struct Config config;
    struct Frame frame;
    struct Ack ack;

    serverSock = socket(AF_INET, SOCK_STREAM, 0);

    if (serverSock < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    int opt = 1;

    setsockopt(serverSock, SOL_SOCKET, SO_REUSEADDR,
               &opt, sizeof(opt));

    server.sin_family = AF_INET;
    server.sin_port = htons(PORT);
    server.sin_addr.s_addr = INADDR_ANY;

    if (bind(serverSock, (struct sockaddr *)&server,
             sizeof(server)) < 0)
    {
        perror("Bind failed");
        close(serverSock);
        return 1;
    }

    listen(serverSock, 1);

    printf("Receiver waiting for Sender...\n");

    clientSock = accept(serverSock,
                        (struct sockaddr *)&client, &len);

    if (clientSock < 0)
    {
        perror("Connection failed");
        close(serverSock);
        return 1;
    }

    printf("Sender connected using TCP\n");

    if (!recvAll(clientSock, &config, sizeof(config)))
    {
        printf("Setup information not received\n");
        close(clientSock);
        close(serverSock);
        return 1;
    }

    printf("\nSetup Information Received\n");
    printf("Number of Frames: %d\n", config.n);
    printf("Window Size: %d\n", config.windowSize);
    printf("Transmission Time: %d\n", config.Tt);
    printf("Propagation Time: %d\n", config.Tp);
    printf("Frame Selected for Loss: %d\n", config.lostFrame);

    printf("\n--- SELECTIVE REPEAT RECEIVER WINDOW ---\n");

    while (1)
    {
        if (!recvAll(clientSock, &frame, sizeof(frame)))
            break;

        if (frame.frameNo == -1)
            break;

        printf("\nFrame Received: %d\n", frame.frameNo);
        printf("Transmission Attempt: %d\n", frame.attempt);

        // Simulate loss of the selected frame on first attempt
        if (frame.frameNo == config.lostFrame &&
            frame.attempt == 1 && lostOnce == 0)
        {
            printf("Frame %d LOST!\n", frame.frameNo);
            printf("No ACK sent for this frame\n");

            lostOnce = 1;
            continue;
        }

        // Accept and buffer frames within the receiver window
        if (frame.frameNo >= expectedFrame &&
            frame.frameNo < expectedFrame + config.windowSize)
        {
            if (!received[frame.frameNo])
            {
                received[frame.frameNo] = 1;
                totalReceived++;

                printf("Frame %d accepted and buffered\n",
                       frame.frameNo);
            }
            else
            {
                printf("Duplicate Frame %d received\n",
                       frame.frameNo);
            }

            // Move receiver base over consecutive received frames
            while (expectedFrame <= config.n &&
                   received[expectedFrame])
            {
                expectedFrame++;
            }

            totalTime = frame.sendTime +
                        config.Tt + config.Tp;

            // Send individual ACK for this frame
            ack.ackNo = frame.frameNo;

            ack.ackTime = frame.sendTime +
                          config.Tt + 2 * config.Tp;

            printf("ACK %d sent\n", ack.ackNo);
            printf("ACK arrival time at Sender: %d\n",
                   ack.ackTime);
        }
        else if (received[frame.frameNo])
        {
            // Re-acknowledge a duplicate frame
            ack.ackNo = frame.frameNo;

            ack.ackTime = frame.sendTime +
                          config.Tt + 2 * config.Tp;

            printf("Duplicate frame already received\n");
            printf("ACK %d sent again\n", ack.ackNo);
        }
        else
        {
            printf("Frame outside Receiver Window discarded\n");
            continue;
        }

        if (!sendAll(clientSock, &ack, sizeof(ack)))
            break;
    }

    printf("\n--- RECEPTION COMPLETED ---\n");
    printf("Total Frames Received: %d\n", totalReceived);
    printf("Total Receiver Time: %d\n", totalTime);

    close(clientSock);
    close(serverSock);

    return 0;
}
```

# 3) Sender Code Explanation

1. **Header Files:** The program uses standard input/output, TCP socket functions, time-related functions, and error-handling functions.

2. **Structures:**
   - `Config` stores the number of frames, window size, Tt, Tp, and selected lost frame.
   - `Frame` stores the frame number, transmission attempt, and sending time.
   - `Ack` stores the acknowledged frame number and ACK arrival time.

3. **TCP Connection:** The sender creates a TCP socket using `socket()` and connects to the receiver using `connect()`.

4. **Input:** The sender accepts the number of frames, window size, transmission time, propagation time, and frame number to simulate as lost.

5. **Setup Information:** The sender sends all input values to the receiver using `sendAll()`.

6. **Window Transmission:** The sender transmits multiple frames within the available sender window without waiting for individual ACKs.

7. **Individual Timers:** Unlike Go-Back-N, Selective Repeat maintains a separate timer for every transmitted frame.

   `Timer Expiry = Send Time + 2*Tt + 2*Tp`

8. **ACK Reception:** The sender receives individual acknowledgements from the receiver using `recvAll()`.

9. **ACK Array:** The `acked[]` array maintains the acknowledgement status of every frame. When an ACK is received, the corresponding array element becomes 1.

10. **Timer Stopping:** When an ACK for a particular frame arrives, only that frame's timer is stopped. Other unacknowledged frames keep their timers.

11. **Timeout:** If an ACK is not received before the socket timeout, the sender identifies the frames that are still unacknowledged.

12. **Selective Retransmission:** The sender retransmits only those frames whose `acked[]` value is 0. Already acknowledged frames are not transmitted again.

13. **Window Sliding:** The sender moves its window forward after all frames in the current window have been acknowledged.

14. **Total Time:** After all frames are acknowledged, the sender displays the total number of transmitted frames, total ACKs received, and total sender time.

# 4) Receiver Code Explanation

1. **Header Files:** The receiver uses standard input/output, TCP socket functions, and system functions.

2. **Socket Creation:** The receiver creates a TCP socket using `socket()`.

3. **Binding:** The `bind()` function attaches the receiver to port 9000.

4. **Listening and Accepting:** The receiver waits for the sender using `listen()` and establishes a connection using `accept()`.

5. **Setup Information:** The receiver obtains the number of frames, window size, Tt, Tp, and selected lost frame from the sender.

6. **Expected Frame:** The `expectedFrame` variable initially contains 1. It represents the first frame that has not yet been received in consecutive order.

7. **Frame Reception:** The receiver continuously receives frames from the sender using `recvAll()`.

8. **Simulating Frame Loss:** If the selected frame is received for the first time, the receiver simulates its loss by discarding it without sending an ACK.

9. **Accepting Frames:** If a frame falls within the receiver's window, the receiver accepts and stores it using the `received[]` array.

10. **Out-of-Order Reception:** Unlike Go-Back-N, the receiver does not discard every out-of-order frame. It stores correctly received frames even if an earlier frame is missing.

11. **Window Sliding:** The receiver advances `expectedFrame` when the missing frame and subsequent consecutive frames have been received.

12. **Individual ACK:** The receiver sends a separate ACK for every successfully received frame using `sendAll()`.

13. **Retransmitted Frame:** When the sender retransmits the missing frame, the receiver accepts it, stores it, and sends its ACK. Previously received frames do not need to be retransmitted.

14. **Total Time:** The receiver displays the total number of successfully received frames and the logical reception time.

15. **Connection Closing:** After receiving the termination frame, the receiver closes the TCP connection.

---

## Compilation and execution

**Compile Sender:**

```bash
gcc sender.c -o sender
```

**Compile Receiver:**

```bash
gcc receiver.c -o receiver
```

Run in two separate terminals.

Terminal 1:
```bash
./receiver
```

Terminal 2:
```bash
./sender
```

## Important formulas

| Calculation | Formula |
|---|---|
| Frame arrival time | Send Time + Tt + Tp |
| ACK arrival time | Send Time + Tt + 2Tp |
| Individual timer expiry | Send Time + 2*Tt + 2*Tp |

## Important viva difference

| Go-Back-N | Selective Repeat |
|---|---|
| Receiver window size is 1 | Receiver can buffer multiple frames |
| Out-of-order frames are discarded | Out-of-order frames are stored |
| Cumulative ACKs | Individual ACKs |
| One timer for oldest unacknowledged frame | Separate timer for each frame |
| Retransmits all outstanding frames after timeout | Retransmits only missing/unacknowledged frames |

**Important implementation note:** This is a classroom Selective Repeat simulation over TCP. The receiver deliberately discards the selected first attempt to simulate loss. The sender uses a 2-second socket receive timeout to trigger retransmission; the displayed timer values use the logical Tt and Tp calculations. TCP itself is reliable, so this demonstrates Selective Repeat logic at the application level rather than actual network packet loss.