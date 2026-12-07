# Byte Count Framing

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

    char data[10][50];
    char frame[500] = "";
    char count[20];

    int n, i;

    printf("Enter number of frames: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++)
    {
        printf("Enter data for frame %d: ", i + 1);
        scanf("%s", data[i]);
    }

    // Create byte-count frame
    for(i = 0; i < n; i++)
    {
        sprintf(count, "%zu", strlen(data[i]));
        strcat(frame, count);
        strcat(frame, data[i]);
    }

    printf("\nTransmitted Frame: %s\n", frame);

    // Create TCP socket
    sock = socket(AF_INET, SOCK_STREAM, 0);

    receiver.sin_family = AF_INET;
    receiver.sin_port = htons(9000);
    receiver.sin_addr.s_addr = inet_addr("127.0.0.1");

    // Connect to receiver
    connect(sock,
            (struct sockaddr *)&receiver,
            sizeof(receiver));

    // Send framed data
    send(sock, frame, sizeof(frame), 0);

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

    char frame[500];
    char data[500] = "";

    int i = 0;
    int len;
    int j;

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

    // Receive framed data
    recv(client, frame, sizeof(frame), 0);

    printf("\nReceived Frame: %s\n", frame);

    // Byte-count decoding
    while(i < strlen(frame))
    {
        len = frame[i] - '0';
        i++;

        for(j = 0; j < len; j++)
        {
            strncat(data, &frame[i], 1);
            i++;
        }
    }

    printf("\nOriginal Data: %s\n", data);

    close(client);
    close(sock);

    return 0;
}
```

## 3. Sender Code Explanation

1. **Header Files:** The program includes header files for input/output, string operations, and socket programming. These are required for handling data and communicating between sender and receiver.

2. **Variable Declaration:** `sock` is used to create the socket, and `receiver` stores the receiver's address details. `data` stores the input frames, while `frame` stores the final byte-count frame. `count` temporarily stores the length of each frame.

3. **Input:** The sender asks the user to enter the number of frames. Then, it reads the data for each frame using a `for` loop.

4. **Creating Byte-Count Frame:** The program uses `strlen()` to find the length of each frame. The `sprintf()` function converts this length into a string and stores it in `count`. Then, `strcat()` adds the count followed by the actual data to the final frame.

5. **Displaying Frame:** The program displays the complete transmitted frame containing the count and data of all frames.

6. **Socket Creation:** The `socket()` function creates a TCP socket. The receiver's IP address is set to `127.0.0.1`, and the port number is set to `9000`.

7. **Connection:** The `connect()` function establishes a connection with the receiver.

8. **Sending Data:** The `send()` function sends the framed data to the receiver.

9. **Closing Socket:** Finally, `close()` closes the socket and the program ends.

## 4. Receiver Code Explanation

1. **Header Files:** The receiver includes the required header files for input/output, string handling, and socket programming.

2. **Variable Declaration:** `sock` is used for the main socket, and `client` handles the accepted connection. `frame` stores the received framed data, while `data` stores the original data after decoding. `len` stores the length of each frame.

3. **Socket Creation:** The `socket()` function creates a TCP socket for communication.

4. **Address Setup:** The receiver uses port number `9000`. `INADDR_ANY` allows it to accept connections through any available network interface.

5. **Bind:** The `bind()` function attaches the socket to the specified port number.

6. **Listen:** The `listen()` function makes the receiver ready to accept incoming connections.

7. **Accept:** The `accept()` function accepts the connection request from the sender.

8. **Receiving Data:** The `recv()` function receives the framed data sent by the sender and stores it in the `frame` array.

9. **Byte-Count Decoding:** The receiver reads the count value from the frame. It subtracts `'0'` to convert the count character into an integer. This value tells the receiver how many data characters belong to that frame.

10. **Extracting Data:** Using a `for` loop, the receiver copies the specified number of characters from the received frame into the `data` array. It then moves to the next count and repeats the process until all frames are decoded.

11. **Displaying Original Data:** After decoding all the frames, the receiver displays the recovered original data.

12. **Closing Sockets:** Finally, `close()` closes both the client socket and the main socket.

---

**Conclusion:** Byte Count Framing is a framing technique in which the length of each frame is added before its data. The receiver reads the count to identify how many characters belong to each frame and uses it to recover the original data.