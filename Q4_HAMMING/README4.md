# Practical: Error Detection and Correction for 16-Bit Data Using Hamming Code

## 1. Sender Code

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <unistd.h>
#include <arpa/inet.h>

int main()
{
    int sock;
    struct sockaddr_in server;
    char *hamming;
    int length;

    printf("Enter length of Hamming code: ");
    scanf("%d", &length);

    hamming = (char *)malloc((length + 1) * sizeof(char));

    if (hamming == NULL)
    {
        printf("Memory allocation failed\n");
        return 1;
    }

    printf("Enter Hamming code: ");
    scanf("%s", hamming);

    sock = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(8080);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    connect(sock, (struct sockaddr *)&server, sizeof(server));

    // Send length first
    send(sock, &length, sizeof(length), 0);

    send(sock, hamming, strlen(hamming) + 1, 0);

    printf("Hamming code sent: %s\n", hamming);

    close(sock);
    free(hamming);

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

int main()
{
    int server_sock, client_sock;
    struct sockaddr_in server, client;
    socklen_t size = sizeof(client);

    char *hamming;
    int length;

    int c1, c2, c4, c8, c16;
    int error_position;

    server_sock = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(8080);
    server.sin_addr.s_addr = INADDR_ANY;

    bind(server_sock,
         (struct sockaddr *)&server,
         sizeof(server));

    listen(server_sock, 1);

    printf("Waiting for sender...\n");

    client_sock = accept(server_sock,
                         (struct sockaddr *)&client,
                         &size);

    // Receive length first
    recv(client_sock, &length, sizeof(length), 0);

    hamming = (char *)malloc((length + 1) * sizeof(char));

    if (hamming == NULL)
    {
        printf("Memory allocation failed\n");
        return 1;
    }

    recv(client_sock, hamming, length + 1, 0);

    /*
       Positions:

       1  2  3  4  5  6  7  8  9  10 11
       P1 P2 D  P4 D  D  D  P8 D  D  D

       12 13 14 15 16 17 18 19 20 21
       D  D  D  D  P16 D  D  D  D  D
    */

    c1 = 0;
    c2 = 0;
    c4 = 0;
    c8 = 0;
    c16 = 0;

    for (int i = 0; i < length; i++)
    {
        int bit = hamming[i] - '0';
        int position = i + 1;

        if (position & 1)
            c1 ^= bit;

        if (position & 2)
            c2 ^= bit;

        if (position & 4)
            c4 ^= bit;

        if (position & 8)
            c8 ^= bit;

        if (position & 16)
            c16 ^= bit;
    }

    printf("\nReceived Hamming code: %s\n", hamming);

    printf("C1  = %d\n", c1);
    printf("C2  = %d\n", c2);
    printf("C4  = %d\n", c4);
    printf("C8  = %d\n", c8);
    printf("C16 = %d\n", c16);

    error_position = c1 + (2 * c2) + (4 * c4)
                         + (8 * c8) + (16 * c16);

    if (error_position == 0)
    {
        printf("\nNo error detected\n");
    }
    else if (error_position <= length)
    {
        printf("\nError detected at position: %d\n",
               error_position);

        /* Correct the error */
        if (hamming[error_position - 1] == '0')
            hamming[error_position - 1] = '1';
        else
            hamming[error_position - 1] = '0';

        printf("Corrected Hamming code: %s\n", hamming);
    }
    else
    {
        printf("\nInvalid error position\n");
    }

    close(client_sock);
    close(server_sock);
    free(hamming);

    return 0;
}
```

## 3. Sender Code Explanation

1. **Header Files:** The program includes libraries for input/output, string handling, dynamic memory allocation and TCP socket communication.

2. **Input:** The sender accepts the length of the Hamming code and the actual Hamming code from the user.

3. **Memory Allocation:** `malloc()` dynamically allocates memory to store the entered Hamming code.

4. **Socket Creation:** `socket()` creates a TCP socket for communication.

5. **Server Address:** The sender sets the server IP address to `127.0.0.1` and port number to `8080`.

6. **Connection:** `connect()` establishes a connection with the receiver.

7. **Sending Data:** The sender first sends the length of the Hamming code and then sends the actual Hamming code using `send()`.

8. **Closing Connection:** `close()` closes the socket, and `free()` releases the allocated memory.

## 4. Receiver Code Explanation

1. **Socket Creation:** `socket()` creates a TCP socket to receive the Hamming code.

2. **Server Setup:** `bind()` assigns port 8080 to the receiver, and `listen()` waits for an incoming connection.

3. **Accept Connection:** `accept()` accepts the connection request from the sender.

4. **Receiving Data:** The receiver first receives the length of the Hamming code and then dynamically allocates memory to receive the complete code.

5. **Parity Checking:** Five parity checks are performed using XOR operations:
   - `c1` checks positions whose binary representation has the first bit set.
   - `c2` checks positions whose second bit is set.
   - `c4` checks positions whose third bit is set.
   - `c8` checks positions whose fourth bit is set.
   - `c16` checks positions whose fifth bit is set.

6. **Error Position Calculation:** The error position is calculated using:

   `Error Position = C1 + 2C2 + 4C4 + 8C8 + 16C16`

7. **Error Detection:**
   - If the error position is 0, no error is detected.
   - If the error position is non-zero and within the code length, an error is detected at that position.

8. **Error Correction:** The receiver changes the incorrect bit from `0` to `1` or from `1` to `0` using the calculated error position.

9. **Output and Cleanup:** The receiver displays the received and corrected Hamming code, closes the sockets and releases allocated memory.

## 5. Conclusion

The Hamming code technique was implemented using TCP socket programming for error detection and correction. Five parity bits are used for 16 data bits. The receiver calculates the error position using XOR operations and corrects a single-bit error in the received Hamming code.