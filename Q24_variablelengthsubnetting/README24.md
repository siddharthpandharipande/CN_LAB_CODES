# Variable Length Subnet Masking (VLSM)

## 1. Program Code

```c
#include <stdio.h>
#include <string.h>

unsigned int ipToInt(char ip[])
{
    unsigned int a, b, c, d;

    sscanf(ip, "%u.%u.%u.%u", &a, &b, &c, &d);

    return (a << 24) | (b << 16) | (c << 8) | d;
}

void intToIP(unsigned int ip, char str[])
{
    sprintf(str, "%u.%u.%u.%u",
            (ip >> 24) & 255,
            (ip >> 16) & 255,
            (ip >> 8) & 255,
            ip & 255);
}

void displaySubnet(unsigned int network, int prefix)
{
    unsigned int mask, broadcast;
    char netIP[20], maskIP[20];
    char firstIP[20], lastIP[20], broadIP[20];

    if (prefix == 0)
        mask = 0;
    else
        mask = 0xFFFFFFFFU << (32 - prefix);

    broadcast = network | ~mask;

    intToIP(network, netIP);
    intToIP(mask, maskIP);
    intToIP(broadcast, broadIP);

    printf("Network Address: %s/%d\n", netIP, prefix);
    printf("Subnet Mask: %s\n", maskIP);

    if (prefix <= 30)
    {
        intToIP(network + 1, firstIP);
        intToIP(broadcast - 1, lastIP);

        printf("Usable Host Range: %s - %s\n",
               firstIP, lastIP);
    }
    else
    {
        printf("No conventional usable host range\n");
    }

    printf("Broadcast Address: %s\n", broadIP);
}

int main()
{
    int prefix, n, i, j;
    int hosts[100], bits[100], temp;
    char ip[20];

    unsigned int network, mask;
    unsigned int current, blockSize;

    unsigned long long endOfNetwork, endOfSubnet;

    printf("Enter Network IP Address: ");
    scanf("%19s", ip);

    printf("Enter CIDR Prefix (e.g. 24 for /24): ");
    scanf("%d", &prefix);

    if (prefix < 1 || prefix > 30)
    {
        printf("Enter a CIDR prefix between 1 and 30.\n");
        return 1;
    }

    network = ipToInt(ip);

    mask = 0xFFFFFFFFU << (32 - prefix);

    network = network & mask;

    printf("Enter Number of Subnets: ");
    scanf("%d", &n);

    if (n < 1 || n > 100)
    {
        printf("Invalid number of subnets.\n");
        return 1;
    }

    for (i = 0; i < n; i++)
    {
        printf("Enter Required Hosts for Subnet %d: ", i + 1);
        scanf("%d", &hosts[i]);

        if (hosts[i] < 1)
        {
            printf("Invalid host requirement.\n");
            return 1;
        }

        bits[i] = 0;

        while ((1U << bits[i]) <
               (unsigned int)hosts[i] + 2U)
        {
            bits[i]++;

            if (bits[i] >= 31)
            {
                printf("Host requirement is too large.\n");
                return 1;
            }
        }

        bits[i] = 32 - bits[i];
    }

    /* Sort by descending host requirement */
    for (i = 0; i < n - 1; i++)
    {
        for (j = i + 1; j < n; j++)
        {
            if (hosts[j] > hosts[i])
            {
                temp = hosts[i];
                hosts[i] = hosts[j];
                hosts[j] = temp;

                temp = bits[i];
                bits[i] = bits[j];
                bits[j] = temp;
            }
        }
    }

    current = network;

    endOfNetwork = (unsigned long long)network +
                   (1ULL << (32 - prefix));

    for (i = 0; i < n; i++)
    {
        int newPrefix = bits[i];

        if (newPrefix < prefix || newPrefix > 30)
        {
            printf("\nSubnet %d cannot fit in the network.\n",
                   i + 1);
            return 1;
        }

        blockSize = 1U << (32 - newPrefix);

        /* Align the address to the subnet boundary */
        current = (current + blockSize - 1) &
                  ~(blockSize - 1);

        endOfSubnet = (unsigned long long)current +
                      blockSize;

        if (endOfSubnet > endOfNetwork)
        {
            printf("\nNot enough address space for Subnet %d.\n",
                   i + 1);
            return 1;
        }

        printf("\n--- Subnet %d (Required Hosts: %d) ---\n",
               i + 1, hosts[i]);

        displaySubnet(current, newPrefix);

        current += blockSize;
    }

    return 0;
}
```

## 2. Program Explanation

1. **Header Files:** The program includes `stdio.h` for input/output operations and `string.h` for string-related operations.

2. **IP to Integer Conversion:** The `ipToInt()` function converts the given IP address into an unsigned integer using bitwise left shifts and OR operations. This makes subnet calculations easier.

3. **Integer to IP Conversion:** The `intToIP()` function converts the integer IP address back into the dotted decimal format.

4. **Display Subnet Function:** The `displaySubnet()` function calculates and displays the network address, subnet mask, usable host range and broadcast address of each subnet.

5. **Taking Network IP:** The program asks the user to enter the network IP address and CIDR prefix. For example, `192.168.1.0` with prefix `/24`.

6. **Calculating Network Address:** The IP address is converted into an integer. The subnet mask is generated using bitwise shifting, and the network address is calculated using the AND (`&`) operator.

7. **Taking Number of Subnets:** The program asks the user to enter the number of subnets required and checks whether the entered value is valid.

8. **Taking Host Requirements:** Using a `for` loop, the program asks the user to enter the required number of hosts for each subnet. It checks that every host requirement is at least 1.

9. **Calculating Required Bits:** The program calculates the number of host bits required for each subnet. It considers 2 additional addresses for the network address and broadcast address.

   **Total Addresses = Required Hosts + 2**

10. **Calculating CIDR Prefix:** The new CIDR prefix is calculated by subtracting the required host bits from 32.

    **New Prefix = 32 - Host Bits**

11. **Sorting Subnets:** The program sorts the subnets in descending order according to their host requirements. This means the subnet requiring the maximum number of hosts is allocated first, followed by smaller subnets. The corresponding CIDR prefixes are also swapped.

12. **Calculating Block Size:** The block size for each subnet is calculated using:

    **Block Size = 2^(32 - New Prefix)**

    It determines the total number of IP addresses required for each subnet.

13. **Address Alignment:** The program aligns the starting IP address according to the block size so that every subnet starts at a valid subnet boundary.

14. **Checking Address Space:** The program checks whether the calculated subnet fits within the original network range. If sufficient address space is not available, it displays an error message.

15. **Generating Subnets:** A `for` loop generates each subnet according to its individual host requirement. The `displaySubnet()` function displays the details, and `current += blockSize` moves to the next available address block.

16. **Displaying Subnet Details:** For every subnet, the program displays:
    - Network Address
    - CIDR Prefix
    - Subnet Mask
    - Usable Host Range
    - Broadcast Address

## 3. Conclusion

Variable Length Subnet Masking (VLSM) divides a network into multiple subnets of different sizes according to their host requirements. This program calculates the required host bits, CIDR prefix and block size for each subnet. It allocates larger subnets first and displays the network address, subnet mask, usable host range and broadcast address.