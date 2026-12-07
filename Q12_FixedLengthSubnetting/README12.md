# Fixed Length Subnet Masking (FLSM)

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
    int prefix, n, i;
    int borrowed = 0;
    int newPrefix;

    unsigned int network, mask;
    unsigned int current, blockSize;

    char ip[20];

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

    while ((1U << borrowed) < (unsigned int)n)
        borrowed++;

    newPrefix = prefix + borrowed;

    if (newPrefix > 30)
    {
        printf("Too many subnets for usable host allocation.\n");
        return 1;
    }

    blockSize = 1U << (32 - newPrefix);
    current = network;

    for (i = 0; i < n; i++)
    {
        printf("\n--- Subnet %d ---\n", i + 1);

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

6. **Calculating Network Address:** The `ipToInt()` function converts the IP address into an integer. The subnet mask is generated using bitwise shifting, and the network address is calculated using the AND (`&`) operator.

7. **Taking Number of Subnets:** The program asks the user to enter how many subnets are required. It checks whether the entered number is valid.

8. **Calculating Borrowed Bits:** A `while` loop calculates the number of bits to borrow from the host portion. It finds the minimum number of bits required to create the requested number of subnets using the formula:

   **Number of Subnets = 2^Borrowed Bits**

9. **Calculating New CIDR Prefix:** The new prefix is calculated by adding the borrowed bits to the original prefix.

   **New Prefix = Original Prefix + Borrowed Bits**

10. **Calculating Block Size:** The block size is calculated using the formula:

    **Block Size = 2^(32 - New Prefix)**

    It determines the total number of IP addresses available in each subnet.

11. **Generating Subnets:** A `for` loop generates all the required subnets. The `displaySubnet()` function displays the details of each subnet, and `current += blockSize` moves to the starting address of the next subnet.

12. **Displaying Subnet Details:** For every subnet, the program displays:
    - Network Address
    - Subnet Mask
    - Usable Host Range
    - Broadcast Address

## 3. Conclusion

Fixed Length Subnet Masking (FLSM) divides a single network into multiple subnets having the same subnet mask and equal-sized address blocks. This program calculates the borrowed bits, new CIDR prefix and block size, and displays the network address, subnet mask, usable host range and broadcast address for each subnet.