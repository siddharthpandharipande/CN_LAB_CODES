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
    int sock, i;
    int base = 1, nextFrame = 1;
    int currentTime = 0;
    int totalTransmitted = 0;
    int totalACK = 0;

    int attempts[100] = {0};
    int sendTime[100] = {0};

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

    printf("Enter sender window size: ");
    scanf("%d", &config.windowSize);

    printf("Enter Transmission Time (Tt): ");
    scanf("%d", &config.Tt);

    printf("Enter Propagation Time (Tp): ");
    scanf("%d", &config.Tp);

    printf("Enter frame number to simulate loss (0 for no loss): ");
    scanf("%d", &config.lostFrame);

    if (config.n <= 0 || config.n >= 100 ||
        config.windowSize <= 0 ||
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

    timeout.tv_sec = 2;
    timeout.tv_usec = 0;

    setsockopt(sock, SOL_SOCKET, SO_RCVTIMEO,
               &timeout, sizeof(timeout));

    printf("\n--- SENDER WINDOW ---\n");

    while (base <= config.n)
    {
        // Transmit frames within the sender window

        while (nextFrame < base + config.windowSize &&
               nextFrame <= config.n)
        {
            frame.frameNo = nextFrame;
            frame.attempt = ++attempts[nextFrame];
            frame.sendTime = currentTime;

            sendTime[nextFrame] = currentTime;

            printf("\nTime: %d\n", currentTime);
            printf("Sending Frame: %d\n", nextFrame);
            printf("Transmission Attempt: %d\n", frame.attempt);

            if (!sendAll(sock, &frame, sizeof(frame)))
            {
                printf("Frame transmission failed\n");
                close(sock);
                return 1;
            }

            totalTransmitted++;

            if (nextFrame == base)
            {
                printf("Timer started for Frame %d\n", base);
                printf("Timer expiry time: %d\n",
                       sendTime[base] +
                       2 * config.Tt + 2 * config.Tp);
            }

            nextFrame++;
            currentTime += config.Tt;
        }

        // Wait for acknowledgement

        int result = recvAll(sock, &ack, sizeof(ack));

        if (result == -1)
        {
            printf("\nTIMEOUT OCCURRED!\n");
            printf("Timer expired for Frame %d\n", base);

            currentTime = sendTime[base] +
                          2 * config.Tt + 2 * config.Tp;

            printf("Go-Back-N: Retransmitting all unacknowledged frames\n");

            // Retransmit all outstanding frames

            for (i = base; i < nextFrame; i++)
            {
                frame.frameNo = i;
                frame.attempt = ++attempts[i];
                frame.sendTime = currentTime;

                sendTime[i] = currentTime;

                printf("\nTime: %d\n", currentTime);
                printf("Retransmitting Frame: %d\n", i);
                printf("Transmission Attempt: %d\n", frame.attempt);

                if (!sendAll(sock, &frame, sizeof(frame)))
                {
                    printf("Retransmission failed\n");
                    close(sock);
                    return 1;
                }

                totalTransmitted++;
                currentTime += config.Tt;
            }

            printf("\nTimer restarted for Frame %d\n", base);

            printf("New Timer Expiry: %d\n",
                   sendTime[base] +
                   2 * config.Tt + 2 * config.Tp);
        }
        else if (result == 0)
        {
            printf("Receiver disconnected\n");
            close(sock);
            return 1;
        }
        else
        {
            if (ack.ackNo >= base && ack.ackNo < nextFrame)
            {
                printf("\nACK received: %d\n", ack.ackNo);

                totalACK += ack.ackNo - base + 1;

                base = ack.ackNo + 1;

                currentTime = ack.ackTime > currentTime ?
                              ack.ackTime : currentTime;

                if (base <= config.n)
                {
                    printf("Window slides forward\n");
                    printf("New Sender Window: ");

                    for (i = base;
                         i < base + config.windowSize &&
                         i <= config.n; i++)
                    {
                        printf("[%d] ", i);
                    }

                    printf("\n");

                    printf("Timer started for Frame %d\n", base);

                    printf("Timer expiry time: %d\n",
                           sendTime[base] +
                           2 * config.Tt + 2 * config.Tp);
                }
            }
            else
            {
                printf("Duplicate ACK received: %d\n", ack.ackNo);
            }
        }
    }

    frame.frameNo = -1;
    frame.attempt = 0;
    frame.sendTime = 0;

    sendAll(sock, &frame, sizeof(frame));

    printf("\nTransmission Completed\n");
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

    printf("\n--- RECEIVER WINDOW ---\n");

    while (1)
    {
        if (!recvAll(clientSock, &frame, sizeof(frame)))
            break;

        if (frame.frameNo == -1)
            break;

        printf("\nFrame Received: %d\n", frame.frameNo);
        printf("Transmission Attempt: %d\n", frame.attempt);

        // Simulate loss of the selected frame once

        if (frame.frameNo == config.lostFrame &&
            frame.attempt == 1 && lostOnce == 0)
        {
            printf("Frame %d LOST!\n", frame.frameNo);
            printf("Receiver discards this frame\n");

            lostOnce = 1;
        }
        else if (frame.frameNo == expectedFrame)
        {
            printf("Frame %d accepted successfully\n",
                   frame.frameNo);

            totalReceived++;

            totalTime = frame.sendTime +
                        config.Tt + config.Tp;

            expectedFrame++;

        }
        else
        {
            printf("Out-of-order frame received\n");
            printf("Frame discarded by Receiver\n");
        }

        // Send cumulative acknowledgement

        ack.ackNo = expectedFrame - 1;

        ack.ackTime = frame.sendTime +
                      config.Tt + 2 * config.Tp;

        printf("Cumulative ACK Sent: %d\n", ack.ackNo);

        if (!sendAll(clientSock, &ack, sizeof(ack)))
            break;
    }

    printf("\nReception Completed\n");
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
   - `Ack` stores the cumulative acknowledgement number and ACK arrival time.

3. **TCP Connection:** The sender creates a TCP socket using `socket()` and connects to the receiver using `connect()`.

4. **Input:** The sender accepts the number of frames, window size, transmission time, propagation time, and frame number to simulate as lost.

5. **Setup Information:** The sender transfers the input values to the receiver using `sendAll()`.

6. **Window Transmission:** The sender transmits multiple frames as long as the sender window has available space.

7. **Timer:** A timer is started for the oldest unacknowledged frame. Its logical expiry time is calculated as:

   `Timer = Send Time + 2*Tt + 2*Tp`

8. **ACK Reception:** The sender waits for cumulative acknowledgements from the receiver using `recvAll()`.

9. **Window Sliding:** When a valid cumulative ACK is received, the sender moves its base forward and removes all acknowledged frames from the window.

10. **Timeout:** If the sender does not receive an ACK before the socket timeout, it considers a timeout to have occurred.

11. **Go-Back-N Retransmission:** After timeout, the sender retransmits all outstanding frames, starting from the oldest unacknowledged frame up to the last frame already transmitted.

12. **Timer Restart:** After retransmission, the timer is restarted for the oldest outstanding frame.

13. **Total Time:** After all frames are acknowledged, the sender displays the total transmitted frames, ACK count, and total sender time.

# 4) Receiver Code Explanation

1. **Header Files:** The receiver uses standard input/output, TCP socket functions, and system functions.

2. **Socket Creation:** The receiver creates a TCP socket using `socket()`.

3. **Binding:** The `bind()` function attaches the receiver to port 9000.

4. **Listening and Accepting:** The receiver waits for the sender using `listen()` and establishes the TCP connection using `accept()`.

5. **Receiving Setup Information:** The receiver gets the number of frames, window size, Tt, Tp, and selected lost frame from the sender.

6. **Expected Frame:** The variable `expectedFrame` initially contains 1. It represents the next frame that the receiver expects.

7. **Frame Reception:** The receiver continuously receives frames from the sender using `recvAll()`.

8. **Simulating Frame Loss:** If the selected frame is received for the first time, the receiver simulates its loss by discarding it without accepting it.

9. **Sequential Reception:** If the received frame matches `expectedFrame`, the receiver accepts it and increments `expectedFrame`.

10. **Discarding Out-of-Order Frames:** If a frame does not match the expected frame number, the receiver discards it because Go-Back-N accepts frames only in order.

11. **Cumulative ACK:** The receiver sends an acknowledgement for the last correctly received frame. This is calculated using:

    `ACK Number = expectedFrame - 1`

12. **Retransmission:** When the sender retransmits the lost frame and the remaining outstanding frames, the receiver accepts them in the correct order.

13. **Total Time:** The receiver displays the total number of successfully accepted frames and the logical reception time of the last accepted frame.

14. **Connection Closing:** After receiving the termination frame, the receiver closes the TCP connection.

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

**Run in two separate terminals:**

Terminal 1:
```bash
./receiver
```

Terminal 2:
```bash
./sender
```

---

## Important formulas

| Calculation | Formula |
|---|---|
| Frame arrival time | Send Time + Tt + Tp |
| ACK arrival time | Send Time + Tt + 2Tp |
| Logical timer expiry | Send Time + 2Tt + 2Tp |
| Cumulative ACK | Expected Frame - 1 |

## Important points for viva

- Go-Back-N allows multiple frames to be transmitted before receiving ACKs.
- The sender maintains a window of multiple frames.
- The receiver window size is 1.
- The receiver accepts only the next expected frame.
- If one frame is lost, subsequent out-of-order frames are discarded.
- On timeout, the sender retransmits all outstanding frames from the lost frame onward.
- ACKs are cumulative: an ACK for frame 3 confirms that frames 1, 2, and 3 have been received in order.

**Note:** This is an application-level Go-Back-N simulation using TCP. Frame loss is simulated by the receiver deliberately discarding the selected first attempt. The displayed protocol times are logical values; the actual socket timeout is set to 2 seconds. TCP itself is reliable, so this program demonstrates Go-Back-N behaviour rather than actual network-layer packet loss.