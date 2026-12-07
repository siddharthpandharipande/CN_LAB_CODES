# Frequency Hopping Spread Spectrum (FHSS)

## 1. Sender Code

```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<stdint.h>
#include<unistd.h>
#include<sys/socket.h>
#include<netinet/in.h>
#include<arpa/inet.h>

int sendAll(int sock, void *data, size_t size)
{
    size_t sent = 0;
    char *ptr = (char *)data;

    while(sent < size)
    {
        int n = send(sock, ptr + sent, size - sent, 0);

        if(n <= 0)
            return 0;

        sent += n;
    }

    return 1;
}

int main()
{
    int server_socket, client_socket;
    struct sockaddr_in server_addr;
    socklen_t len;

    char data[100];
    int hop[20];
    int hopCount, n, i;

    uint32_t netCount, netFreq;
    char ch;

    printf("Enter message: ");
    scanf("%99s", data);

    printf("Enter number of frequencies: ");
    scanf("%d", &hopCount);

    if(hopCount < 1 || hopCount > 20)
    {
        printf("Invalid number of frequencies.\n");
        return 1;
    }

    printf("Enter frequency sequence: ");

    for(i = 0; i < hopCount; i++)
    {
        scanf("%d", &hop[i]);
    }

    n = strlen(data);

    server_socket = socket(AF_INET, SOCK_STREAM, 0);

    if(server_socket < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    memset(&server_addr, 0, sizeof(server_addr));

    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(9000);
    server_addr.sin_addr.s_addr = INADDR_ANY;

    if(bind(server_socket,
            (struct sockaddr*)&server_addr,
            sizeof(server_addr)) < 0)
    {
        perror("Bind failed");
        close(server_socket);
        return 1;
    }

    if(listen(server_socket, 5) < 0)
    {
        perror("Listen failed");
        close(server_socket);
        return 1;
    }

    printf("\nWaiting for receiver...\n");

    len = sizeof(server_addr);

    client_socket = accept(server_socket,
                           (struct sockaddr*)&server_addr,
                           &len);

    if(client_socket < 0)
    {
        perror("Accept failed");
        close(server_socket);
        return 1;
    }

    printf("Receiver connected!\n\n");
    printf("Sender:\n\n");

    // Send total number of characters
    netCount = htonl((uint32_t)n);

    if(!sendAll(client_socket, &netCount, sizeof(netCount)))
    {
        printf("Failed to send message length.\n");
        close(client_socket);
        close(server_socket);
        return 1;
    }

    // Send characters using frequency hopping
    for(i = 0; i < n; i++)
    {
        netFreq = htonl((uint32_t)hop[i % hopCount]);
        ch = data[i];

        printf("Freq F%d -> %c\n",
               hop[i % hopCount], ch);

        if(!sendAll(client_socket, &netFreq, sizeof(netFreq)) ||
           !sendAll(client_socket, &ch, sizeof(ch)))
        {
            printf("Data sending failed.\n");
            close(client_socket);
            close(server_socket);
            return 1;
        }

        sleep(1);
    }

    printf("\nTransmission completed.\n");

    close(client_socket);
    close(server_socket);

    return 0;
}
```

## 2. Receiver Code

```c
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
#include<stdint.h>
#include<unistd.h>
#include<sys/socket.h>
#include<netinet/in.h>
#include<arpa/inet.h>

int receiveAll(int sock, void *data, size_t size)
{
    size_t received = 0;
    char *ptr = (char *)data;

    while(received < size)
    {
        int n = recv(sock, ptr + received,
                     size - received, 0);

        if(n <= 0)
            return 0;

        received += n;
    }

    return 1;
}

int main()
{
    int client_socket;
    struct sockaddr_in server_addr;

    int hop[20];
    int hopCount, n, i;

    uint32_t netCount, netFreq;
    char ch;

    printf("Enter number of frequencies: ");
    scanf("%d", &hopCount);

    if(hopCount < 1 || hopCount > 20)
    {
        printf("Invalid number of frequencies.\n");
        return 1;
    }

    printf("Enter frequency sequence: ");

    for(i = 0; i < hopCount; i++)
    {
        scanf("%d", &hop[i]);
    }

    client_socket = socket(AF_INET, SOCK_STREAM, 0);

    if(client_socket < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    memset(&server_addr, 0, sizeof(server_addr));

    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(9000);
    server_addr.sin_addr.s_addr = inet_addr("127.0.0.1");

    if(connect(client_socket,
               (struct sockaddr*)&server_addr,
               sizeof(server_addr)) < 0)
    {
        perror("Connection failed. Start sender first");
        close(client_socket);
        return 1;
    }

    printf("\nConnected to sender!\n");

    // Receive total number of characters
    if(!receiveAll(client_socket, &netCount, sizeof(netCount)))
    {
        printf("Failed to receive message length.\n");
        close(client_socket);
        return 1;
    }

    n = ntohl(netCount);

    if(n > 99)
    {
        printf("Invalid message length.\n");
        close(client_socket);
        return 1;
    }

    printf("\nReceiver:\n\n");

    // Receive characters according to hopping sequence
    for(i = 0; i < n; i++)
    {
        if(!receiveAll(client_socket, &netFreq, sizeof(netFreq)) ||
           !receiveAll(client_socket, &ch, sizeof(ch)))
        {
            printf("Data receiving failed.\n");
            break;
        }

        netFreq = ntohl(netFreq);

        printf("Listening on F%d : %c\n",
               (int)netFreq, ch);

        if((int)netFreq != hop[i % hopCount])
        {
            printf("Frequency mismatch!\n");
        }
    }

    if(i == n)
        printf("\nMessage received successfully.\n");

    close(client_socket);

    return 0;
}
```

## 3. Sender Code Explanation

1. **Header Files:** Includes the required libraries for input/output operations, string handling, socket programming and network communication.

2. **Variable Declaration:** `server_socket` creates the server socket, while `client_socket` handles communication with the receiver. `data` stores the user-entered message, and `hop[]` stores the frequency hopping sequence.

3. **Taking Input:** The sender takes the message, number of frequencies and frequency sequence from the user.

4. **sendAll() Function:** Ensures that all the data is successfully transmitted through the TCP socket, even if one `send()` call sends only part of the data.

5. **Socket Creation:** The `socket()` function creates a TCP socket using `AF_INET` and `SOCK_STREAM`.

6. **Binding:** The `bind()` function assigns port number 9000 to the sender socket.

7. **Listening and Accepting:** The `listen()` function waits for incoming connections, and `accept()` establishes a connection with the receiver.

8. **Sending Message Length:** The sender calculates the message length using `strlen()` and transmits it to the receiver using `htonl()`.

9. **Frequency Hopping:** The expression `hop[i % hopCount]` selects the frequency from the hopping sequence. The sequence repeats after all frequencies have been used.

10. **Sending Data:** The `sendAll()` function sends the selected frequency and corresponding character to the receiver.

11. **Time Delay:** The `sleep(1)` function introduces a one-second delay between transmissions to demonstrate frequency hopping.

12. **Closing Sockets:** Finally, `close()` closes the client and server sockets.

## 4. Receiver Code Explanation

1. **Header Files:** Includes the required libraries for input/output operations, string handling, socket programming and network communication.

2. **Variable Declaration:** `client_socket` creates the receiver socket, while `server_addr` stores the sender's address information. `hop[]` stores the frequency hopping sequence.

3. **Taking Input:** The receiver takes the number of frequencies and the frequency hopping sequence from the user. It must enter the same sequence as the sender.

4. **receiveAll() Function:** Ensures that the receiver collects the complete data sent by the sender using `recv()`, even if the data arrives in multiple parts.

5. **Socket Creation:** The `socket()` function creates a TCP socket using `AF_INET` and `SOCK_STREAM`.

6. **Server Address Configuration:** The program sets the IP address to `127.0.0.1` and port number to `9000`.

7. **Connection Establishment:** The `connect()` function establishes a connection with the sender.

8. **Receiving Message Length:** The receiver obtains the total number of characters from the sender using `receiveAll()`.

9. **Receiving Data:** The receiver uses a `for` loop to receive each frequency and its corresponding character.

10. **Frequency Hopping:** The receiver follows the same hopping sequence using `hop[i % hopCount]` and checks whether the received frequency matches the expected frequency.

11. **Displaying Received Data:** The `printf()` function displays the received frequency and character on the receiver terminal.

12. **Closing Socket:** Finally, `close()` closes the receiver socket and terminates the program.

## Conclusion

Frequency Hopping Spread Spectrum (FHSS) is a communication technique in which the sender and receiver switch between different frequencies according to a predefined hopping sequence. In this program, the sender transmits a user-entered message using a user-defined frequency sequence, and the receiver follows the same sequence to receive and display the characters.