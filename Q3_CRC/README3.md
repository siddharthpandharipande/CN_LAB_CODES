# Practical: Error Detection Using CRC for 16-Bit Data

## 1. Sender Code

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

void crc(char data[], char divisor[], char remainder[])
{
    char temp[100];
    int i, j;
    int n = strlen(data);
    int m = strlen(divisor);

    strcpy(temp, data);

    for (i = 0; i <= n - m; i++)
    {
        if (temp[i] == '1')
        {
            for (j = 0; j < m; j++)
                temp[i + j] =
                    (temp[i + j] == divisor[j]) ? '0' : '1';
        }
    }

    strcpy(remainder, temp + n - m + 1);
}

int main()
{
    int sock;
    struct sockaddr_in server;

    char dividend[100];
    char divisor[100];
    char remainder[100];
    char data[100];
    char codeword[100];

    sock = socket(AF_INET, SOCK_STREAM, 0);

    server.sin_family = AF_INET;
    server.sin_port = htons(8080);
    server.sin_addr.s_addr = inet_addr("127.0.0.1");

    connect(sock, (struct sockaddr *)&server, sizeof(server));

    printf("Enter 16-bit data: ");
    scanf("%16s", dividend);

    printf("Enter divisor: ");
    scanf("%99s", divisor);

    /*
       Append zeros before CRC division
    */
    int n = strlen(dividend);
    int m = strlen(divisor);

    strcpy(data, dividend);

    for (int i = 0; i < m - 1; i++)
        data[n + i] = '0';

    data[n + m - 1] = '\0';

    crc(data, divisor, remainder);

    printf("\nResulting remainder: %s\n", remainder);

    /*
       Append CRC remainder to original data
    */
    strcpy(codeword, dividend);
    strcat(codeword, remainder);

    printf("Transmitted CRC Codeword: %s\n", codeword);

    send(sock, codeword, strlen(codeword) + 1, 0);

    close(sock);

    return 0;
}
```

## 2. Receiver Code

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

void crc(char data[], char divisor[], char remainder[])
{
    char temp[100];
    int i, j;
    int n = strlen(data);
    int m = strlen(divisor);

    strcpy(temp, data);

    for (i = 0; i <= n - m; i++)
    {
        if (temp[i] == '1')
        {
            for (j = 0; j < m; j++)
                temp[i + j] =
                    (temp[i + j] == divisor[j]) ? '0' : '1';
        }
    }

    strcpy(remainder, temp + n - m + 1);
}

int main()
{
    int server_sock, client_sock;
    struct sockaddr_in server, client;
    socklen_t size = sizeof(client);

    char codeword[100];
    char divisor[100];
    char remainder[100];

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

    recv(client_sock, codeword, sizeof(codeword), 0);

    printf("\nReceived CRC Codeword: %s\n", codeword);

    printf("Enter divisor: ");
    scanf("%99s", divisor);

    /*
       Perform CRC division on received codeword
    */
    crc(codeword, divisor, remainder);

    printf("\nReceiver Remainder: %s\n", remainder);

    int error = 0;

    for (int i = 0; remainder[i] != '\0'; i++)
    {
        if (remainder[i] == '1')
        {
            error = 1;
            break;
        }
    }

    if (error == 0)
        printf("No error detected\n");
    else
        printf("Error detected\n");

    close(client_sock);
    close(server_sock);

    return 0;
}
```

## 3. Sender Code Explanation

1. **Header Files:** The program includes libraries for input/output, string operations, socket communication and network addressing.

2. **CRC Function:** The `crc()` function performs binary division using XOR operations. It compares each bit with the divisor and calculates the final remainder.

3. **Input:** The sender accepts a 16-bit binary data value and a divisor (generator polynomial) from the user.

4. **Appending Zeros:** The program appends `m-1` zeros to the original data, where `m` is the length of the divisor.

5. **CRC Calculation:** The `crc()` function performs modulo-2 division and generates the CRC remainder.

6. **Creating Codeword:** The calculated remainder is appended to the original 16-bit data to create the transmitted CRC codeword.

7. **Socket Creation:** `socket()` creates a TCP socket, and `connect()` establishes a connection with the receiver on port 8080.

8. **Sending Data:** The complete CRC codeword is transmitted using `send()`.

9. **Closing Connection:** `close()` closes the socket after transmission.

## 4. Receiver Code Explanation

1. **Socket Creation:** The receiver creates a TCP socket using `socket()`.

2. **Server Setup:** `bind()` assigns port 8080, and `listen()` waits for a connection from the sender.

3. **Accept Connection:** `accept()` establishes the connection with the sender.

4. **Receiving Codeword:** `recv()` receives the complete CRC codeword transmitted by the sender.

5. **Divisor Input:** The receiver enters the same divisor that was used by the sender.

6. **CRC Checking:** The receiver calls the same `crc()` function to divide the received codeword by the divisor.

7. **Checking Remainder:**
   - If the remainder contains only zeros, no error is detected.
   - If the remainder contains at least one `1`, an error is detected.

8. **Displaying Result:** The receiver displays the received codeword, calculated remainder and error detection result.

9. **Closing Connection:** `close()` closes both client and server sockets.

## 5. Conclusion

The CRC technique was implemented using TCP socket programming for error detection in 16-bit binary data. The sender calculates the CRC remainder using modulo-2 division and appends it to the original data. The receiver performs CRC division again and checks the remainder to detect transmission errors.