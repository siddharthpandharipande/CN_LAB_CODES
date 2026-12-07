# Character Stuffing (Byte Stuffing)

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
    char frame[200] = "";
    char ch[2];

    int i;

    printf("Enter data: ");
    scanf("%s", data);

    // Add starting flag
    strcat(frame, "F");

    for(i = 0; data[i] != '\0'; i++)
    {
        // If data contains F or E, add escape E
        if(data[i] == 'F' || data[i] == 'E')
        {
            strcat(frame, "E");
        }

        ch[0] = data[i];
        ch[1] = '\0';

        strcat(frame, ch);
    }

    // Add ending flag
    strcat(frame, "F");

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

    char frame[200];
    char data[100];

    int i, j = 0;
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

    // Start after starting flag
    i = 1;

    // Stop before ending flag
    while(i < length - 1)
    {
        if(frame[i] == 'E')
        {
            // Skip escape character
            i++;
        }

        data[j] = frame[i];
        j++;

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

1. **Header Files:** The program includes header files for input/output, string operations, socket programming, and network communication.

2. **Variable Declaration:** `sock` is used for socket creation. `receiver` stores the receiver's address information. `data` stores the original message, and `frame` stores the stuffed frame.

3. **Input:** The sender asks the user to enter the original data using `scanf()`.

4. **Starting Flag:** The character `F` is added at the beginning of the frame to indicate the start of the frame.

5. **Character Stuffing:** The program checks every character of the original data. If a character is `F` or `E`, an extra escape character `E` is added before it. This prevents data characters from being confused with special frame characters.

6. **Ending Flag:** After processing all the characters, another `F` is added at the end of the frame to indicate the end of the frame.

7. **Display:** The program displays both the original data and the stuffed frame.

8. **Socket Creation:** A TCP socket is created using `socket()`. The receiver's IP address is set to `127.0.0.1` and the port number is set to `9000`.

9. **Connection:** The `connect()` function establishes a connection with the receiver.

10. **Sending Data:** The `send()` function sends the stuffed frame to the receiver.

11. **Closing Socket:** Finally, `close()` closes the socket and the program ends.

## 4. Receiver Code Explanation

1. **Header Files:** The receiver includes the required header files for input/output, string operations, and socket programming.

2. **Variable Declaration:** `sock` is used for the main socket, while `client` handles the accepted connection. `frame` stores the received stuffed frame, and `data` stores the original message after destuffing.

3. **Socket Creation:** The `socket()` function creates a TCP socket for communication.

4. **Address Setup:** The receiver uses port number `9000`. `INADDR_ANY` allows it to accept connections through any available network interface.

5. **Bind:** The `bind()` function attaches the socket to the specified port number.

6. **Listen:** The `listen()` function makes the receiver ready to accept incoming connections.

7. **Accept:** The `accept()` function accepts the connection request from the sender.

8. **Receiving Frame:** The `recv()` function receives the stuffed frame sent by the sender and stores it in the `frame` array.

9. **Finding Frame Length:** The `strlen()` function calculates the length of the received frame.

10. **Destuffing Process:** The receiver starts reading from index `1`, skipping the starting flag `F`. It stops before the ending flag. Whenever it finds an escape character `E`, it skips that character and copies the next character into the original data array.

11. **Displaying Original Data:** After destuffing, `'\0'` is added at the end of the data to complete the string. The receiver then displays the recovered original data.

12. **Closing Sockets:** Finally, `close()` closes both the client socket and the main socket.

---

**Conclusion:** Character Stuffing is a framing technique in which special characters are handled using an escape character. The sender adds escape characters before special data characters, and the receiver removes them to recover the original data.