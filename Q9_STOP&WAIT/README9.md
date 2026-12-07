# Practical: Simulation of Stop-and-Wait and Stop-and-Wait ARQ Protocol Using TCP Sockets

## 1. Sender Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>
#include <sys/time.h>

#define PORT 9000

struct Config
{
    int mode, n, lostFrame;
    float Tt, Tp;
};

struct Frame
{
    int frameNo, attempt;
    float sendTime;
};

int main()
{
    int sock;
    struct sockaddr_in receiver;
    struct Config config;
    struct Frame frame;
    int ack;

    float currentTime = 0;
    float timeout, ackTime;

    struct timeval tv;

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

    printf("1. Stop and Wait\n");
    printf("2. Stop and Wait ARQ\n");

    printf("Enter protocol mode: ");
    scanf("%d", &config.mode);

    printf("Enter number of frames: ");
    scanf("%d", &config.n);

    printf("Enter transmission time (Tt): ");
    scanf("%f", &config.Tt);

    printf("Enter propagation time (Tp): ");
    scanf("%f", &config.Tp);

    if (config.mode == 2)
    {
        printf("Enter frame number to simulate loss (0 for no loss): ");
        scanf("%d", &config.lostFrame);
    }
    else
    {
        config.lostFrame = 0;
    }

    if (config.n <= 0 || config.n > 100 ||
        config.Tt <= 0 || config.Tp < 0 ||
        (config.mode != 1 && config.mode != 2) ||
        config.lostFrame < 0 || config.lostFrame > config.n)
    {
        printf("Invalid input!\n");
        close(sock);
        return 1;
    }

    send(sock, &config, sizeof(config), 0);

    timeout = 2 * config.Tt + 2 * config.Tp;

    tv.tv_sec = 3;
    tv.tv_usec = 0;

    setsockopt(sock, SOL_SOCKET, SO_RCVTIMEO,
               &tv, sizeof(tv));

    printf("\n--- SENDER SIDE SIMULATION ---\n");

    for (int i = 1; i <= config.n; i++)
    {
        int attempt = 1;

        while (1)
        {
            frame.frameNo = i;
            frame.attempt = attempt;
            frame.sendTime = currentTime;

            printf("\nSender Window: [%d]\n", i);
            printf("Time: %.2f\n", currentTime);

            printf("Frame %d transmitted.\n", i);

            printf("Timer started for Frame %d.\n", i);

            printf("Timer expiry time: %.2f\n",
                   currentTime + timeout);

            send(sock, &frame, sizeof(frame), 0);

            if (recv(sock, &ack, sizeof(ack), 0) <= 0)
            {
                printf("\nTimeout occurred for Frame %d.\n", i);

                if (config.mode == 2)
                {
                    printf("Retransmitting Frame %d.\n", i);
                    printf("Timer restarted for Frame %d.\n", i);

                    currentTime += timeout;
                    attempt++;
                    continue;
                }
                else
                {
                    printf("No ACK received. Stopping transmission.\n");
                    close(sock);
                    return 1;
                }
            }

            if (ack == i)
            {
                ackTime = currentTime + config.Tt +
                          2 * config.Tp;

                currentTime = ackTime;

                printf("ACK %d received at %.2f\n",
                       ack, currentTime);

                printf("Timer stopped for Frame %d.\n", i);
                break;
            }
        }
    }

    frame.frameNo = 0;
    frame.attempt = 0;
    frame.sendTime = currentTime;

    send(sock, &frame, sizeof(frame), 0);

    printf("\nTotal Sender Time: %.2f\n", currentTime);

    printf("\nAll frames transmitted successfully.\n");

    close(sock);

    return 0;
}
```

## 2. Receiver Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>

#define PORT 9000

struct Config
{
    int mode, n, lostFrame;
    float Tt, Tp;
};

struct Frame
{
    int frameNo, attempt;
    float sendTime;
};

int main()
{
    int server, client;
    struct sockaddr_in address;
    int opt = 1;

    struct Config config;
    struct Frame frame;

    int addrlen = sizeof(address);
    float receiveTime;
    float totalReceiverTime = 0;

    server = socket(AF_INET, SOCK_STREAM, 0);

    if (server < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    setsockopt(server, SOL_SOCKET, SO_REUSEADDR,
               &opt, sizeof(opt));

    address.sin_family = AF_INET;
    address.sin_addr.s_addr = INADDR_ANY;
    address.sin_port = htons(PORT);

    if (bind(server, (struct sockaddr *)&address,
             sizeof(address)) < 0)
    {
        perror("Bind failed");
        close(server);
        return 1;
    }

    listen(server, 3);

    printf("Receiver waiting for connection...\n");

    client = accept(server, (struct sockaddr *)&address,
                    (socklen_t *)&addrlen);

    if (client < 0)
    {
        perror("Accept failed");
        close(server);
        return 1;
    }

    recv(client, &config, sizeof(config), MSG_WAITALL);

    printf("\n--- RECEIVER SIDE SIMULATION ---\n");

    while (1)
    {
        int ack;

        if (recv(client, &frame, sizeof(frame),
                 MSG_WAITALL) <= 0)
            break;

        if (frame.frameNo == 0)
            break;

        printf("\nReceiver Window: [%d]\n", frame.frameNo);

        if (config.mode == 2 &&
            frame.frameNo == config.lostFrame &&
            frame.attempt == 1)
        {
            printf("Frame %d was lost during transmission.\n",
                   frame.frameNo);

            printf("Receiver is waiting for retransmission.\n");

            continue;
        }

        receiveTime = frame.sendTime +
                      config.Tt + config.Tp;

        printf("Time: %.2f\n", receiveTime);

        if (frame.attempt > 1)
        {
            printf("Retransmitted Frame %d received successfully.\n",
                   frame.frameNo);
        }
        else
        {
            printf("Frame %d received successfully.\n",
                   frame.frameNo);
        }

        printf("ACK %d sent.\n", frame.frameNo);

        ack = frame.frameNo;

        send(client, &ack, sizeof(ack), 0);

        printf("ACK %d sent to sender.\n", ack);

        totalReceiverTime = receiveTime;
    }

    printf("\nTotal Receiver Time: %.2f\n",
           totalReceiverTime);

    printf("\nAll frames received successfully.\n");

    close(client);
    close(server);

    return 0;
}
```

## 3. Sender Code Explanation

1. **Socket Creation:** The sender creates a TCP socket using `socket()` to establish communication with the receiver.

2. **Connection:** The `connect()` function establishes a TCP connection with the receiver running on port 9000.

3. **Protocol Mode:** The sender allows the user to select between Stop-and-Wait and Stop-and-Wait ARQ.

4. **Input:** The sender takes the number of frames, transmission time (Tt), and propagation time (Tp) as input.

5. **Frame Transmission:** The sender transmits one frame at a time using the `send()` function and waits for its acknowledgement.

6. **Sender Window:** The sender window size is always 1 because only one frame can be transmitted before receiving its acknowledgement.

7. **Timer:** After transmitting a frame, the sender starts a timer. The timeout is calculated using `2*Tt + 2*Tp`.

8. **Acknowledgement:** The sender receives an ACK from the receiver using the `recv()` function and stops the timer after receiving the correct acknowledgement.

9. **Timeout and Retransmission:** In Stop-and-Wait ARQ, if the ACK is not received before the socket timeout, the sender retransmits the same frame and restarts its timer.

10. **Total Sender Time:** It displays the total time taken until the acknowledgement for the last frame is received.

11. **Connection Closing:** The sender sends a termination frame and closes the TCP socket using `close()`.

## 4. Receiver Code Explanation

1. **Socket Creation:** The receiver creates a TCP socket using the `socket()` function.

2. **Binding:** The `bind()` function attaches the receiver socket to port 9000.

3. **Listening:** The `listen()` function allows the receiver to wait for incoming TCP connection requests.

4. **Connection Acceptance:** The `accept()` function accepts the connection request from the sender.

5. **Receiving Configuration:** The receiver receives the protocol mode, number of frames, transmission time, propagation time, and selected lost-frame number.

6. **Frame Reception:** The receiver receives frames from the sender using the `recv()` function.

7. **Receiver Window:** The receiver window size is always 1 because it accepts one frame at a time.

8. **Acknowledgement:** After successfully receiving a frame, the receiver sends its acknowledgement back to the sender using `send()`.

9. **Lost Frame:** In ARQ mode, the receiver simulates the loss of the selected frame by discarding its first transmission without sending an ACK.

10. **Retransmission:** When the sender retransmits the lost frame, the receiver accepts it and sends the corresponding acknowledgement.

11. **Total Receiver Time:** It displays the arrival time of the last successfully received frame.

12. **Connection Closing:** After receiving the termination frame, the receiver closes the client and server sockets using `close()`.

**Conclusion:** Stop-and-Wait allows the sender to transmit one frame at a time and wait for its acknowledgement. Stop-and-Wait ARQ uses timers and retransmission to recover from lost frames. TCP sockets are used to establish communication between the sender and receiver.