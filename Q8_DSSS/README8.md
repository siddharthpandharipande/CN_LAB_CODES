# Practical: Direct Sequence Spread Spectrum (DSSS)

## 1. Sender Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

int main()
{
    int server_socket, client_socket;
    struct sockaddr_in server_addr;
    socklen_t len;

    char data[100];
    char chip[] = "10110111000";

    char *spread;

    int data_len;
    int chip_len;
    int spread_len;
    int k = 0;

    printf("Enter data bits: ");
    scanf("%99s", data);

    data_len = strlen(data);
    chip_len = strlen(chip);

    // Required size = data bits × chip bits
    spread_len = data_len * chip_len;

    // Dynamic memory allocation
    spread = (char *)calloc(spread_len + 1, sizeof(char));

    // Check memory
    if(spread == NULL)
    {
        printf("Memory allocation failed\n");
        return 1;
    }

    // DSSS spreading
    for(int i = 0; i < data_len; i++)
    {
        for(int j = 0; j < chip_len; j++)
        {
            // XOR without using ^
            if(data[i] == chip[j])
                spread[k] = '0';
            else
                spread[k] = '1';

            k++;
        }
    }

    spread[k] = '\0';

    printf("\nOriginal Data : %s", data);
    printf("\nChip Sequence : %s", chip);
    printf("\nSpread Signal : %s\n", spread);

    // Create socket
    server_socket = socket(AF_INET, SOCK_STREAM, 0);

    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(9001);
    server_addr.sin_addr.s_addr = INADDR_ANY;

    // Bind
    bind(server_socket,
         (struct sockaddr *)&server_addr,
         sizeof(server_addr));

    // Listen
    listen(server_socket, 5);

    printf("\nWaiting for receiver...\n");

    len = sizeof(server_addr);

    // Accept
    client_socket = accept(server_socket,
                           (struct sockaddr *)&server_addr,
                           &len);

    // First send the length
    send(client_socket,
         &spread_len,
         sizeof(spread_len),
         0);

    // Send spread signal
    send(client_socket,
         spread,
         spread_len,
         0);

    printf("Spread signal sent successfully.\n");

    close(client_socket);
    close(server_socket);

    free(spread);

    return 0;
}
```

## 2. Receiver Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

int main()
{
    int client_socket;
    struct sockaddr_in server_addr;

    char chip[] = "10110111000";

    char *spread;
    char *data;

    int spread_len;
    int chip_len;
    int data_len;
    int k = 0;

    chip_len = strlen(chip);

    // Create socket
    client_socket = socket(AF_INET, SOCK_STREAM, 0);

    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(9001);
    server_addr.sin_addr.s_addr = inet_addr("127.0.0.1");

    // Connect
    connect(client_socket,
            (struct sockaddr *)&server_addr,
            sizeof(server_addr));

    // Receive spread signal length
    recv(client_socket,
         &spread_len,
         sizeof(spread_len),
         0);

    // Allocate memory for spread signal
    spread = (char *)calloc(spread_len + 1, sizeof(char));

    if(spread == NULL)
    {
        printf("Memory allocation failed\n");
        return 1;
    }

    // Receive spread signal
    recv(client_socket,
         spread,
         spread_len,
         0);

    spread[spread_len] = '\0';

    printf("\nReceived Spread Signal : %s\n", spread);
    printf("Chip Sequence          : %s\n", chip);

    // Number of original data bits
    data_len = spread_len / chip_len;

    // Allocate memory for original data
    data = (char *)calloc(data_len + 1, sizeof(char));

    if(data == NULL)
    {
        printf("Memory allocation failed\n");
        return 1;
    }

    // DSSS Despreading
    for(int i = 0; i < spread_len; i = i + chip_len)
    {
        int ones = 0;

        for(int j = 0; j < chip_len; j++)
        {
            // XOR without using ^
            if(spread[i + j] != chip[j])
                ones++;
        }

        // If all 11 XOR results are 1
        if(ones == chip_len)
            data[k++] = '1';

        // Otherwise original bit is 0
        else
            data[k++] = '0';
    }

    data[k] = '\0';

    printf("\nRecovered Data : %s\n", data);

    close(client_socket);

    free(spread);
    free(data);

    return 0;
}
```

## 3. Sender Code Explanation

1. **Header Files:** The program includes standard libraries for input/output, memory allocation, string operations, and socket communication.

2. **Data and Chip Sequence:**
   - `data[]` stores the original binary data entered by the user.
   - `chip[]` stores the fixed 11-bit chip sequence: `10110111000`.

3. **Length Calculation:**
   - `data_len` stores the number of original data bits.
   - `chip_len` stores the number of bits in the chip sequence.
   - `spread_len` calculates the total spread signal length by multiplying `data_len` and `chip_len`.

4. **Memory Allocation:** `calloc()` dynamically allocates memory for the spread signal.

5. **DSSS Spreading:**
   - The outer loop selects each original data bit.
   - The inner loop compares it with every bit of the chip sequence.
   - If both bits are equal, it stores `0`; otherwise, it stores `1`.
   - This performs XOR operation without using the `^` operator.

6. **Socket Creation:** `socket()` creates a TCP socket for communication.

7. **Server Setup:**
   - `bind()` assigns port number 9001 to the server.
   - `listen()` waits for incoming connections.
   - `accept()` accepts the receiver's connection.

8. **Sending Data:** The sender first transmits the length of the spread signal using `send()`, followed by the actual spread signal.

9. **Memory Cleanup:** `close()` closes the sockets, and `free()` releases the dynamically allocated memory.

## 4. Receiver Code Explanation

1. **Header Files:** The receiver includes libraries for input/output, memory allocation, string handling, and socket communication.

2. **Chip Sequence:** The receiver uses the same fixed 11-bit chip sequence `10110111000` that was used by the sender.

3. **Socket Connection:**
   - `socket()` creates a TCP client socket.
   - `server_addr` stores the server address and port number 9001.
   - `connect()` establishes a connection with the sender.

4. **Receiving Spread Signal:** The receiver first uses `recv()` to receive the spread signal length and then receives the actual spread signal.

5. **Memory Allocation:** `calloc()` allocates memory for storing the received spread signal and the recovered original data.

6. **Data Length Calculation:** The original data length is calculated by dividing `spread_len` by `chip_len`.

7. **DSSS Despreading:**
   - The outer loop processes the spread signal in groups of 11 bits.
   - The inner loop compares each group with the original chip sequence.
   - It counts the number of positions where the bits are different.
   - If all 11 bits are different, the recovered original bit is `1`.
   - Otherwise, the recovered original bit is `0`.

8. **Displaying Output:** The receiver displays the received spread signal, chip sequence, and recovered original data.

9. **Memory Cleanup:** `close()` closes the client socket, while `free()` releases the allocated memory.

## 5. Conclusion

The Direct Sequence Spread Spectrum (DSSS) technique was successfully implemented using TCP socket programming. The sender spreads the original binary data using a fixed chip sequence, and the receiver performs despreading using the same chip sequence to recover the original data.