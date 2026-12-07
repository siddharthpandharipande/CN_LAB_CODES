# 1) Sender Code (Client)

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <math.h>

int min(int first, int second) {
    return (first < second) ? first : second;
}

struct setup {
    int transmission_time;
    int propagation_time;
    int maximum_packets;
    int number_of_sequence_bits;
    int sequence_number_range;
    int window_size;
};

void print_window(int first_packet, int next_packet, int sequence_number_range) {
    printf("[");
    for (int i = first_packet; i < next_packet; i++) {
        printf("%d", i % sequence_number_range);
        if (i < next_packet - 1) printf(" ");
    }
    printf("]");
}

void calculate_cycles(int first_packet, int next_packet, int window_size, int *c1, int *c2) {
    *c1 = 0;
    *c2 = 0;
    for (int i = first_packet; i < next_packet; i++) {
        if (i < window_size) (*c1)++;
        else (*c2)++;
    }
}

void print_state(int current_time, int acknowledgements_received, int c1, int c2, int T, int first_packet, int next_packet, int sequence_number_range) {
    printf("%8d %3d %3d %3d %3d   ", current_time, acknowledgements_received, c1, c2, T);
    print_window(first_packet, next_packet, sequence_number_range);
    printf("\n");
    fflush(stdout);
}

int main() {
    int socket_number;
    struct sockaddr_in receiver;

    int transmission_time, propagation_time;
    int maximum_packets, number_of_sequence_bits, sequence_number_range, window_size;

    int first_packet = 0, next_packet = 0;
    int packet, acknowledgement;
    int total_transmitted = 0, acknowledgements_received = 0;
    int current_time = 0;
    int c1 = 0, c2 = 0, T = 0;

    struct setup information;
    socklen_t address_length = sizeof(receiver);

    printf("Enter Transmission Time (seconds): ");
    scanf("%d", &transmission_time);

    printf("Enter Propagation Time (seconds): ");
    scanf("%d", &propagation_time);

    if (transmission_time <= 0 || propagation_time < 0) {
        printf("Invalid input.\n");
        return 1;
    }

    float a = (float)propagation_time / transmission_time;
    maximum_packets = 1 + (int)(2 * a);
    number_of_sequence_bits = (int)floor(log2(maximum_packets));
    sequence_number_range = (int)pow(2, number_of_sequence_bits);
    window_size = min(sequence_number_range, maximum_packets);

    printf("\nMaximum Packets        : %d\n", maximum_packets);
    printf("Sequence Bits          : %d\n", number_of_sequence_bits);
    printf("Sequence Number Range  : %d\n", sequence_number_range);
    printf("Window Size             : %d\n\n", window_size);

    socket_number = socket(AF_INET, SOCK_DGRAM, 0);
    if (socket_number < 0) {
        perror("Socket creation failed");
        return 1;
    }

    receiver.sin_family = AF_INET;
    receiver.sin_port = htons(9000);
    receiver.sin_addr.s_addr = inet_addr("127.0.0.1");

    information.transmission_time = transmission_time;
    information.propagation_time = propagation_time;
    information.maximum_packets = maximum_packets;
    information.number_of_sequence_bits = number_of_sequence_bits;
    information.sequence_number_range = sequence_number_range;
    information.window_size = window_size;

    sendto(socket_number, &information, sizeof(information), 0, (struct sockaddr *)&receiver, sizeof(receiver));

    printf("Setup information sent.\n\n");
    printf("Transmitter Started...\n\n");
    printf(" Time(s)   A   C1   C2   T   Current Window\n");

    print_state(current_time, acknowledgements_received, c1, c2, T, first_packet, next_packet, sequence_number_range);

    current_time = transmission_time;

    int *send_times = malloc(maximum_packets * sizeof(int));
    if (send_times == NULL) {
        perror("Memory allocation failed");
        close(socket_number);
        return 1;
    }

    while (acknowledgements_received < maximum_packets) {
        while (next_packet < first_packet + window_size && next_packet < maximum_packets) {
            send_times[next_packet] = current_time;
            packet = next_packet % sequence_number_range;
            sendto(socket_number, &packet, sizeof(packet), 0, (struct sockaddr *)&receiver, sizeof(receiver));

            next_packet++;
            total_transmitted++;

            calculate_cycles(first_packet, next_packet, window_size, &c1, &c2);
            T = c1 + c2;

            print_state(current_time, acknowledgements_received, c1, c2, T, first_packet, next_packet, sequence_number_range);

            sleep(transmission_time);
            current_time += transmission_time;

            if (next_packet >= first_packet + window_size || next_packet >= maximum_packets) {
                int ack_arrival_time = send_times[first_packet] + 2 * propagation_time;
                if (current_time < ack_arrival_time) {
                    print_state(current_time, acknowledgements_received, c1, c2, T, first_packet, next_packet, sequence_number_range);
                }
            }
        }

        int ack_arrival_time = send_times[first_packet] + 2 * propagation_time;

        while (current_time < ack_arrival_time) {
            sleep(1);
            current_time++;

            if (current_time < ack_arrival_time) {
                print_state(current_time, acknowledgements_received, c1, c2, T, first_packet, next_packet, sequence_number_range);
            }
        }

        recvfrom(socket_number, &acknowledgement, sizeof(acknowledgement), 0, (struct sockaddr *)&receiver, &address_length);

        if (acknowledgement == first_packet % sequence_number_range) {
            acknowledgements_received++;
            first_packet++;

            calculate_cycles(first_packet, next_packet, window_size, &c1, &c2);
            T = c1 + c2;

            if (next_packet < first_packet + window_size && next_packet < maximum_packets) {
                send_times[next_packet] = current_time;
                packet = next_packet % sequence_number_range;
                sendto(socket_number, &packet, sizeof(packet), 0, (struct sockaddr *)&receiver, sizeof(receiver));

                next_packet++;
                total_transmitted++;

                calculate_cycles(first_packet, next_packet, window_size, &c1, &c2);
                T = c1 + c2;

                print_state(current_time, acknowledgements_received, c1, c2, T, first_packet, next_packet, sequence_number_range);
                current_time += transmission_time;
            } else {
                print_state(current_time, acknowledgements_received, c1, c2, T, first_packet, next_packet, sequence_number_range);
            }
        }
    }

    printf("\nTransmission Completed.\n");
    printf("Total Transmitted   : %d\n", total_transmitted);
    printf("Total ACK            : %d\n", acknowledgements_received);
    printf("Current Window      : ");
    print_window(first_packet, next_packet, sequence_number_range);
    printf("\n");
    printf("Current Window Size : %d\n", T);

    free(send_times);
    close(socket_number);
    return 0;
}
```

# 2) Receiver Code (Server)

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

struct setup {
    int transmission_time;
    int propagation_time;
    int maximum_packets;
    int number_of_sequence_bits;
    int sequence_number_range;
    int window_size;
};

int main() {
    int socket_number;

    struct sockaddr_in receiver;
    struct sockaddr_in transmitter;

    int packet;
    int acknowledgement;

    struct setup information;

    socklen_t address_length = sizeof(transmitter);

    socket_number = socket(AF_INET, SOCK_DGRAM, 0);

    if (socket_number < 0) {
        perror("Socket creation failed");
        return 1;
    }

    receiver.sin_family = AF_INET;
    receiver.sin_port = htons(9000);
    receiver.sin_addr.s_addr = INADDR_ANY;

    if (bind(socket_number, (struct sockaddr *)&receiver, sizeof(receiver)) < 0) {
        perror("Bind failed");
        close(socket_number);
        return 1;
    }

    printf("Receiver Started...\n");
    printf("Waiting for setup information...\n\n");

    recvfrom(socket_number, &information, sizeof(information), 0, (struct sockaddr *)&transmitter, &address_length);

    printf("Setup Information Received\n");

    printf("Transmission Time       : %d ms\n", information.transmission_time);

    printf("Propagation Time        : %d ms\n", information.propagation_time);

    printf("Maximum Packets         : %d\n", information.maximum_packets);

    printf("Sequence Bits           : %d\n", information.number_of_sequence_bits);

    printf("Sequence Number Range   : %d\n", information.sequence_number_range);

    printf("Window Size             : %d\n\n", information.window_size);

    printf("Waiting for packets...\n\n");

    while (1) {
        recvfrom(socket_number, &packet, sizeof(packet), 0, (struct sockaddr *)&transmitter, &address_length);

        printf("Received Packet: %d\n", packet);

        usleep(information.propagation_time * 1000);

        acknowledgement = packet;

        sendto(socket_number, &acknowledgement, sizeof(acknowledgement), 0, (struct sockaddr *)&transmitter, address_length);

        printf("ACK Sent: %d\n\n", acknowledgement);
    }

    close(socket_number);

    return 0;
}
```

# 3) Sender Code Explanation

1. **Header Files:** The program uses standard input/output, memory allocation, sleep functions, UDP socket functions, and mathematical functions.

2. **Min Function:** The `min()` function returns the smaller of two values. It is used to calculate the window size.

3. **Setup Structure:** The `setup` structure stores:
   - Transmission time
   - Propagation time
   - Maximum packets
   - Number of sequence bits
   - Sequence number range
   - Window size

4. **Window Display Function:** The `print_window()` function displays the sequence numbers of all packets currently present in the sender's window.

5. **Cycle Calculation:** The `calculate_cycles()` function calculates the number of outstanding packets in C1 and C2.

6. **State Display:** The `print_state()` function displays the current time, ACK count, C1, C2, T, and current window in tabular format.

7. **Input:** The sender accepts Transmission Time (Tt) and Propagation Time (Tp) from the user.

8. **Maximum Packets Calculation:** The program calculates the maximum number of packets using:

   `Maximum Packets = 1 + (2 × Tp / Tt)`

   It then calculates the sequence bits, sequence number range, and window size.

9. **UDP Socket Creation:** The sender creates a UDP socket using `socket()` and specifies the receiver's IP address and port 9000.

10. **Setup Information Transmission:** The sender sends the calculated setup information to the receiver using `sendto()`.

11. **Memory Allocation:** The `malloc()` function allocates memory for the `send_times[]` array, which stores the sending time of each packet.

12. **Packet Transmission:** The sender transmits packets while the window has available space. The sequence number is calculated using:

   `packet = next_packet % sequence_number_range`

13. **Window Update:** After transmitting a packet, `next_packet` and `total_transmitted` are incremented. The C1, C2, and T values are recalculated.

14. **Time Calculation:** The sender uses `sleep()` and `current_time` to simulate transmission time and calculate ACK arrival time.

15. **ACK Reception:** The sender receives an acknowledgement using `recvfrom()`. It checks whether the received ACK matches the expected sequence number.

16. **Window Sliding:** When a valid ACK is received, `acknowledgements_received` and `first_packet` are incremented. The acknowledged packet is removed from the window.

17. **Final Output:** After all packets are acknowledged, the sender displays the total packets transmitted, total ACKs, current window, and current window size.

18. **Memory and Socket Closing:** The program frees allocated memory using `free()` and closes the socket using `close()`.

# 4) Receiver Code Explanation

1. **Header Files:** The receiver uses standard input/output, system functions, and UDP socket-related header files.

2. **Setup Structure:** The `setup` structure stores the transmission time, propagation time, maximum packets, sequence bits, sequence number range, and window size received from the sender.

3. **Socket Creation:** The receiver creates a UDP socket using `socket(AF_INET, SOCK_DGRAM, 0)`.

4. **Address Configuration:** The receiver sets its address family to IPv4, uses port 9000, and assigns `INADDR_ANY` so it can receive packets on its available network interfaces.

5. **Binding:** The `bind()` function attaches the receiver socket to port 9000.

6. **Waiting for Setup:** The receiver waits for the sender's setup information using `recvfrom()`.

7. **Displaying Setup Information:** After receiving the setup structure, the receiver displays the transmission time, propagation time, maximum packets, sequence bits, sequence number range, and window size.

8. **Packet Reception:** The receiver continuously waits for packets using `recvfrom()` inside an infinite `while` loop.

9. **Displaying Packet:** Whenever a packet arrives, the receiver displays its packet number.

10. **Propagation Delay:** The `usleep()` function introduces a delay based on the propagation time received from the sender.

11. **ACK Generation:** The receiver assigns the received packet number to the acknowledgement variable:

   `acknowledgement = packet`

12. **ACK Transmission:** The receiver sends the acknowledgement back to the sender using `sendto()`.

13. **Continuous Communication:** The receiver continues receiving packets and sending acknowledgements.

14. **Socket Closing:** The `close()` function is used to close the UDP socket after the loop terminates.

---

## Compilation and execution

**Compile the sender:**

```bash
gcc client.c -o client -lm
```

The `-lm` option is required because the sender uses `floor()`, `log2()`, and `pow()`.

**Compile the receiver:**

```bash
gcc server.c -o server
```

**Run in two terminals:**

Terminal 1:
```bash
./server
```

Terminal 2:
```bash
./client
```

**Important technical note:** This is the explanation of your supplied code, not a corrected protocol implementation. Your receiver sends an ACK for every packet it receives without checking sequence order, and the sender does not implement retransmission after packet loss. Therefore, although the sender calculates a sliding window, the supplied code does not implement complete Go-Back-N receiver behaviour.