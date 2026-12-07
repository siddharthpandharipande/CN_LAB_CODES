# Bit Stuffing

## 1. Sender Code

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

int main()
{
    int sock;
    struct sockaddr_in receiver;

    char data[100];
    char frame[300] = "01111110";

    int i, j = 8;
    int count = 0;

    printf("Enter data bits: ");
    scanf("%s", data);

    // Bit stuffing
    for(i = 0; data[i] != '\0'; i++)
    {
        frame[j++] = data[i];

        if(data[i] == '1')
        {
            count++;

            if(count == 5)
            {
                frame[j++] = '0';
                count = 0;
            }
        }
        else
        {
            count = 0;
        }
    }

    // Add ending flag
    strcpy(&frame[j], "01111110");

    printf("\nOriginal Data: %s\n", data);
    printf("Stuffed Frame: %s\n", frame);

    // Create TCP socket
    sock = socket(AF_INET, SOCK_STREAM, 0);

    receiver.sin_family = AF_INET;
    receiver.sin_port = htons(9000);
    receiver.sin_addr.s_addr = inet_addr("127.0.0.1");

    // Connect to receiver
    connect(sock,
            (struct sockaddr *)&receiver,
            sizeof(receiver));

    // Send stuffed frame
    send(sock, frame, strlen(frame) + 1, 0);

    printf("Frame sent to receiver.\n");

    close(sock);

    return 0;
}
```

## 2. Receiver Code

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

int main()
{
    int sock, client;
    struct sockaddr_in receiver;

    char frame[300];
    char data[200];

    int i, j = 0;
    int count = 0;
    int length;

    // Create TCP socket
    sock = socket(AF_INET, SOCK_STREAM, 0);

    receiver.sin_family = AF_INET;
    receiver.sin_port = htons(9000);
    receiver.sin_addr.s_addr = INADDR_ANY;

    // Bind
    bind(sock,
         (struct sockaddr *)&receiver,
         sizeof(receiver));

    // Listen
    listen(sock, 5);

    printf("Waiting for sender...\n");

    // Accept connection
    client = accept(sock, NULL, NULL);

    // Receive stuffed frame
    recv(client, frame, sizeof(frame), 0);

    printf("\nReceived Stuffed Frame: %s\n", frame);

    length = strlen(frame);

    // Skip starting flag
    i = 8;

    // Remove ending flag
    while(i < length - 8)
    {
        data[j++] = frame[i];

        if(frame[i] == '1')
        {
            count++;

            if(count == 5)
            {
                // Skip stuffed 0
                i++;
                count = 0;
            }
        }
        else
        {
            count = 0;
        }

        i++;
    }

    data[j] = '\0';

    printf("Original Data: %s\n", data);

    close(client);
    close(sock);

    return 0;
}
```

## 3. Sender Code Explanation

1. **Header Files:** The program includes header files for input/output, string handling, and socket programming. These are required for reading data and communicating between sender and receiver.

2. **Variable Declaration:** `sock` is used to create the socket, and `receiver` stores the receiver's address details. `data` stores the original input bits, while `frame` stores the final stuffed frame. `count` keeps track of consecutive 1s.

3. **Input:** The sender asks the user to enter the data bits using `scanf()`.

4. **Starting Flag:** The frame is initialized with `01111110`. This is the starting flag used to identify the beginning of the frame. Since this flag contains 8 bits, `j` is initialized to 8.

5. **Bit Stuffing:** The program reads each bit of the original data and copies it into the frame. Whenever it finds a `1`, the counter is increased. If five consecutive `1`s are found, an extra `0` is inserted after them, and the counter is reset. If the current bit is `0`, the counter is also reset.

6. **Ending Flag:** After processing all the data bits, `01111110` is added at the end of the frame to mark its completion.

7. **Display:** The program displays the original data and the stuffed frame.

8. **Socket Creation:** The `socket()` function creates a TCP socket. The receiver's IP address is set to `127.0.0.1`, and the port number is set to `9000`.

9. **Connection:** The `connect()` function establishes a connection with the receiver.

10. **Sending Data:** The `send()` function sends the stuffed frame to the receiver.

11. **Closing Socket:** Finally, `close()` closes the socket and the program ends.

## 4. Receiver Code Explanation

1. **Header Files:** The receiver includes the required header files for input/output, string operations, and socket programming.

2. **Variable Declaration:** `sock` is used for the main socket, and `client` handles the accepted connection. `frame` stores the received stuffed frame, while `data` stores the original data after destuffing. `count` tracks consecutive 1s.

3. **Socket Creation:** The `socket()` function creates a TCP socket for communication.

4. **Address Setup:** The receiver uses port number `9000`. `INADDR_ANY` allows it to accept connections through any available network interface.

5. **Bind:** The `bind()` function attaches the socket to the specified port number.

6. **Listen:** The `listen()` function makes the receiver ready to accept incoming connection requests.

7. **Accept:** The `accept()` function accepts the connection request from the sender.

8. **Receiving Frame:** The `recv()` function receives the stuffed frame sent by the sender and stores it in the `frame` array.

9. **Finding Frame Length:** The `strlen()` function calculates the length of the received frame.

10. **Skipping Starting Flag:** The receiver starts reading from index `8` because the first 8 bits belong to the starting flag `01111110`.

11. **Bit Destuffing:** The receiver reads the data bits one by one. Whenever it finds five consecutive `1`s, it skips the next bit because that bit is the extra stuffed `0` added by the sender. The counter is then reset. If a `0` is found, the counter is reset as well.

12. **Removing Ending Flag:** The loop stops before the last 8 bits, so the ending flag `01111110` is not copied into the original data.

13. **Displaying Original Data:** The receiver adds `'\0'` at the end of the recovered data and displays the original data bits.

14. **Closing Sockets:** Finally, `close()` closes both the client socket and the main socket.

---

**Conclusion:** Bit Stuffing is a framing technique used to avoid confusion between data bits and the special flag pattern `01111110`. The sender inserts an extra `0` after every five consecutive `1`s, and the receiver removes this extra `0` to recover the original data.