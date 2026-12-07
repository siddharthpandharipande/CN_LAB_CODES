# Practical: File Transfer Using TCP Socket Programming (Text File Only)

## 1. Sender Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>
#include <sys/stat.h>

#define PORT 9000
#define SERVER_IP "127.0.0.1"
#define BUFFER_SIZE 4096
#define SOURCE_DIR "source_files"

int sendAll(int sock, const void *data, size_t size)
{
    size_t sent = 0;
    const char *ptr = (const char *)data;

    while (sent < size)
    {
        ssize_t n = send(sock, ptr + sent, size - sent, 0);

        if (n <= 0)
            return 0;

        sent += n;
    }

    return 1;
}

uint64_t hostToNetwork64(uint64_t value)
{
    uint32_t high = htonl((uint32_t)(value >> 32));
    uint32_t low = htonl((uint32_t)value);

    return ((uint64_t)low << 32) | high;
}

int main(void)
{
    int sock;
    struct sockaddr_in serverAddress;
    char filename[256];
    char path[512];
    char buffer[BUFFER_SIZE];

    uint16_t nameLength;
    uint64_t fileSize;
    size_t bytesRead;

    mkdir(SOURCE_DIR, 0777);

    sock = socket(AF_INET, SOCK_STREAM, 0);

    if (sock < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    memset(&serverAddress, 0, sizeof(serverAddress));
    serverAddress.sin_family = AF_INET;
    serverAddress.sin_port = htons(PORT);

    inet_pton(AF_INET, SERVER_IP, &serverAddress.sin_addr);

    if (connect(sock, (struct sockaddr *)&serverAddress,
                sizeof(serverAddress)) < 0)
    {
        perror("Connection failed. Start the receiver first");
        close(sock);
        return 1;
    }

    printf("Connected to receiver!\n");

    printf("Enter text filename (including .txt): ");
    scanf("%255s", filename);

    if (strchr(filename, '/') != NULL ||
        strchr(filename, '\\') != NULL ||
        strlen(filename) <= 4 ||
        strcmp(filename + strlen(filename) - 4, ".txt") != 0)
    {
        printf("Invalid text filename.\n");
        close(sock);
        return 1;
    }

    snprintf(path, sizeof(path), "%s/%s",
             SOURCE_DIR, filename);

    FILE *fp = fopen(path, "rb");

    if (fp == NULL)
    {
        printf("File not found: %s\n", path);
        close(sock);
        return 1;
    }

    // Determine file size
    fseek(fp, 0, SEEK_END);
    fileSize = (uint64_t)ftell(fp);
    fseek(fp, 0, SEEK_SET);

    nameLength = htons((uint16_t)strlen(filename));
    uint64_t netFileSize = hostToNetwork64(fileSize);

    // Send filename length, file size and filename
    if (!sendAll(sock, &nameLength, sizeof(nameLength)) ||
        !sendAll(sock, &netFileSize, sizeof(netFileSize)) ||
        !sendAll(sock, filename, strlen(filename)))
    {
        printf("Failed to send file information.\n");
        fclose(fp);
        close(sock);
        return 1;
    }

    // Send file contents in chunks
    while ((bytesRead = fread(buffer, 1, sizeof(buffer), fp)) > 0)
    {
        if (!sendAll(sock, buffer, bytesRead))
        {
            printf("File transfer failed.\n");
            fclose(fp);
            close(sock);
            return 1;
        }
    }

    if (ferror(fp))
    {
        printf("Error reading file.\n");
        fclose(fp);
        close(sock);
        return 1;
    }

    fclose(fp);

    // Send end-of-transfer marker
    uint16_t endMarker = 0;

    if (!sendAll(sock, &endMarker, sizeof(endMarker)))
    {
        printf("Failed to send end marker.\n");
        close(sock);
        return 1;
    }

    printf("Text file sent successfully: %s\n", filename);

    close(sock);

    return 0;
}
```

## 2. Receiver Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sys/socket.h>
#include <sys/stat.h>

#define PORT 9000
#define BUFFER_SIZE 4096
#define SAVE_DIR "received_files"

int receiveAll(int sock, void *data, size_t size)
{
    size_t received = 0;
    char *ptr = (char *)data;

    while (received < size)
    {
        ssize_t n = recv(sock, ptr + received,
                         size - received, 0);

        if (n <= 0)
            return 0;

        received += n;
    }

    return 1;
}

uint64_t networkToHost64(uint64_t value)
{
    uint32_t high = ntohl((uint32_t)(value >> 32));
    uint32_t low = ntohl((uint32_t)value);

    return ((uint64_t)low << 32) | high;
}

int main(void)
{
    int serverSocket, clientSocket;
    struct sockaddr_in serverAddress;

    uint16_t nameLength;
    uint64_t fileSize;

    char filename[256];
    char path[512];
    char buffer[BUFFER_SIZE];

    mkdir(SAVE_DIR, 0777);

    serverSocket = socket(AF_INET, SOCK_STREAM, 0);

    if (serverSocket < 0)
    {
        perror("Socket creation failed");
        return 1;
    }

    int opt = 1;

    setsockopt(serverSocket, SOL_SOCKET, SO_REUSEADDR,
               &opt, sizeof(opt));

    memset(&serverAddress, 0, sizeof(serverAddress));
    serverAddress.sin_family = AF_INET;
    serverAddress.sin_addr.s_addr = INADDR_ANY;
    serverAddress.sin_port = htons(PORT);

    if (bind(serverSocket, (struct sockaddr *)&serverAddress,
             sizeof(serverAddress)) < 0)
    {
        perror("Bind failed");
        close(serverSocket);
        return 1;
    }

    if (listen(serverSocket, 5) < 0)
    {
        perror("Listen failed");
        close(serverSocket);
        return 1;
    }

    printf("Receiver is waiting on port %d...\n", PORT);

    clientSocket = accept(serverSocket, NULL, NULL);

    if (clientSocket < 0)
    {
        perror("Accept failed");
        close(serverSocket);
        return 1;
    }

    printf("Transmitter connected!\n");

    while (1)
    {
        if (!receiveAll(clientSocket, &nameLength,
                        sizeof(nameLength)))
            break;

        nameLength = ntohs(nameLength);

        // Zero-length filename signals the end
        if (nameLength == 0)
        {
            printf("File transfer completed.\n");
            break;
        }

        if (nameLength >= sizeof(filename))
        {
            printf("Invalid filename length.\n");
            break;
        }

        if (!receiveAll(clientSocket, &fileSize,
                        sizeof(fileSize)))
            break;

        fileSize = networkToHost64(fileSize);

        if (!receiveAll(clientSocket, filename, nameLength))
            break;

        filename[nameLength] = '\0';

        // Accept only safe text filenames
        if (strchr(filename, '/') != NULL ||
            strchr(filename, '\\') != NULL ||
            strcmp(filename, ".") == 0 ||
            strcmp(filename, "..") == 0 ||
            nameLength <= 4 ||
            strcmp(filename + nameLength - 4, ".txt") != 0)
        {
            printf("Invalid text filename received.\n");
            break;
        }

        snprintf(path, sizeof(path), "%s/%s",
                 SAVE_DIR, filename);

        FILE *fp = fopen(path, "wb");

        if (fp == NULL)
        {
            perror("Cannot create destination file");
            break;
        }

        uint64_t remaining = fileSize;
        int failed = 0;

        // Receive file contents in chunks
        while (remaining > 0)
        {
            size_t chunk = remaining > BUFFER_SIZE
                         ? BUFFER_SIZE : (size_t)remaining;

            if (!receiveAll(clientSocket, buffer, chunk))
            {
                failed = 1;
                break;
            }

            if (fwrite(buffer, 1, chunk, fp) != chunk)
            {
                failed = 1;
                break;
            }

            remaining -= chunk;
        }

        fclose(fp);

        if (failed)
        {
            remove(path);
            printf("File transfer failed.\n");
            break;
        }

        // Display received text file content
        printf("\nFile Content:\n");

        FILE *readFile = fopen(path, "r");

        if (readFile != NULL)
        {
            int ch;

            while ((ch = fgetc(readFile)) != EOF)
                putchar(ch);

            fclose(readFile);
        }

        printf("\nReceived successfully: %s (%llu bytes)\n",
               filename, (unsigned long long)fileSize);
    }

    close(clientSocket);
    close(serverSocket);

    return 0;
}
```

## 3. Sender Code Explanation

1. **Header files:** Required libraries are included for file handling, socket programming, IP conversion, and directory creation.

2. **socket():** Creates a TCP socket for communication with the receiver.

3. **connect():** Connects the sender to the receiver using its IP address and port number.

4. **File selection:** The sender enters the name of the `.txt` file. The file must be present inside the `source_files` folder.

5. **fopen():** Opens the text file in binary read mode (`rb`).

6. **File size:** `fseek()` and `ftell()` are used to calculate the total size of the file.

7. **File information:** The sender transmits the filename length, file size, and filename to the receiver.

8. **File transfer:** `fread()` reads the file in chunks, and `sendAll()` sends all the data through the TCP socket.

9. **End marker:** A zero-length filename indicates that the file transfer is complete.

10. **close():** Closes the socket after completing the transfer.

## 4. Receiver Code Explanation

1. **socket():** Creates a TCP socket to receive the file.

2. **bind():** Binds the receiver socket to port 9000.

3. **listen():** Makes the receiver wait for incoming connections.

4. **accept():** Accepts the connection request from the sender.

5. **File information:** Receives the filename length, file size, and filename sent by the sender.

6. **File creation:** Creates the received text file inside the `received_files` folder using `fopen()` in write mode (`wb`).

7. **File reception:** `receiveAll()` receives the file data in chunks, and `fwrite()` writes the received data into the destination file.

8. **Display content:** After receiving the complete file, `fopen()` opens it in read mode (`r`), `fgetc()` reads it character by character, and `putchar()` displays the content on the receiver terminal.

9. **End marker:** When the receiver gets a zero-length filename, it understands that the transfer is complete.

10. **close():** Closes the client and server sockets.