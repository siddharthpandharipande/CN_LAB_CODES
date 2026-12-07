# Classful IP Address Classification (Finding Network and Host Information)

## 1. Program Code

```c
#include <stdio.h>

#define MAX 100

int main()
{
    int n, i;
    int a[MAX], b[MAX], c[MAX], d[MAX];

    char ip[MAX][20];
    char className[MAX][10];
    char noOfNW[MAX][20];
    char noOfHost[MAX][20];
    char lba[MAX][20];
    char dba[MAX][20];

    printf("Enter number of IP addresses: ");

    if (scanf("%d", &n) != 1 || n < 1 || n > MAX)
    {
        printf("Invalid number of IP addresses.\n");
        return 1;
    }

    printf("\nEnter %d IP addresses:\n\n", n);

    // Take all IP addresses first
    for (i = 0; i < n; i++)
    {
        printf("IP %d: ", i + 1);

        if (scanf("%d.%d.%d.%d",
                  &a[i], &b[i], &c[i], &d[i]) != 4)
        {
            printf("Invalid IP address format.\n");
            return 1;
        }

        if (a[i] < 0 || a[i] > 255 ||
            b[i] < 0 || b[i] > 255 ||
            c[i] < 0 || c[i] > 255 ||
            d[i] < 0 || d[i] > 255)
        {
            printf("Invalid IP address.\n");
            return 1;
        }

        snprintf(ip[i], sizeof(ip[i]), "%d.%d.%d.%d",
                 a[i], b[i], c[i], d[i]);
    }

    // Process all IP addresses
    for (i = 0; i < n; i++)
    {
        // Limited Broadcast Address
        snprintf(lba[i], sizeof(lba[i]), "255.255.255.255");

        // Class A
        if (a[i] >= 1 && a[i] <= 126)
        {
            snprintf(className[i], sizeof(className[i]), "A");
            snprintf(noOfNW[i], sizeof(noOfNW[i]), "126");
            snprintf(noOfHost[i], sizeof(noOfHost[i]), "16777214");

            snprintf(dba[i], sizeof(dba[i]),
                     "%d.255.255.255", a[i]);
        }

        // Class B
        else if (a[i] >= 128 && a[i] <= 191)
        {
            snprintf(className[i], sizeof(className[i]), "B");
            snprintf(noOfNW[i], sizeof(noOfNW[i]), "16384");
            snprintf(noOfHost[i], sizeof(noOfHost[i]), "65534");

            snprintf(dba[i], sizeof(dba[i]),
                     "%d.%d.255.255", a[i], b[i]);
        }

        // Class C
        else if (a[i] >= 192 && a[i] <= 223)
        {
            snprintf(className[i], sizeof(className[i]), "C");
            snprintf(noOfNW[i], sizeof(noOfNW[i]), "2097152");
            snprintf(noOfHost[i], sizeof(noOfHost[i]), "254");

            snprintf(dba[i], sizeof(dba[i]),
                     "%d.%d.%d.255", a[i], b[i], c[i]);
        }

        // Class D
        else if (a[i] >= 224 && a[i] <= 239)
        {
            snprintf(className[i], sizeof(className[i]), "D");
            snprintf(noOfNW[i], sizeof(noOfNW[i]), "N/A");
            snprintf(noOfHost[i], sizeof(noOfHost[i]), "N/A");
            snprintf(dba[i], sizeof(dba[i]), "N/A");
        }

        // Class E
        else if (a[i] >= 240 && a[i] <= 255)
        {
            snprintf(className[i], sizeof(className[i]), "E");
            snprintf(noOfNW[i], sizeof(noOfNW[i]), "N/A");
            snprintf(noOfHost[i], sizeof(noOfHost[i]), "N/A");
            snprintf(dba[i], sizeof(dba[i]), "N/A");
        }

        // Reserved first octets: 0 and 127
        else
        {
            snprintf(className[i], sizeof(className[i]), "Special");
            snprintf(noOfNW[i], sizeof(noOfNW[i]), "-");
            snprintf(noOfHost[i], sizeof(noOfHost[i]), "-");
            snprintf(lba[i], sizeof(lba[i]), "-");
            snprintf(dba[i], sizeof(dba[i]), "-");
        }
    }

    // Print the complete table after all inputs
    printf("\n");
    printf("+-----------------+---------+---------------+---------------+-----------------+-----------------+\n");
    printf("| IP Address      | Class   | No. of NW     | No. of Host   | LBA             | DBA             |\n");
    printf("+-----------------+---------+---------------+---------------+-----------------+-----------------+\n");

    for (i = 0; i < n; i++)
    {
        printf("| %-15s | %-7s | %-13s | %-13s | %-15s | %-15s |\n",
               ip[i], className[i], noOfNW[i], noOfHost[i],
               lba[i], dba[i]);

        printf("+-----------------+---------+---------------+---------------+-----------------+-----------------+\n");
    }

    return 0;
}
```

## 2. Program Explanation

1. **Header File and MAX:** The program includes `stdio.h` for input/output operations. `MAX` is defined as 100, which represents the maximum number of IP addresses that can be entered.

2. **Variable Declaration:** `a`, `b`, `c`, and `d` store the four octets of each IP address. Different character arrays are used to store the IP address, class name, number of networks, number of hosts, LBA and DBA.

3. **Taking Number of IP Addresses:** The program asks the user how many IP addresses they want to enter. It checks whether the number is valid and does not exceed 100.

4. **Taking IP Addresses:** A `for` loop is used to accept all IP addresses from the user. The `scanf()` function separates each IP address into four octets.

5. **IP Address Validation:** The program checks whether all four octets are within the valid range of 0 to 255. If the format or range is incorrect, it displays an error message and terminates.

6. **Storing IP Address:** The `snprintf()` function combines the four octets and stores the complete IP address in the `ip` array.

7. **Limited Broadcast Address (LBA):** The program assigns `255.255.255.255` as the Limited Broadcast Address for valid class A, B and C addresses.

8. **Class A:** If the first octet is between 1 and 126, the IP address belongs to Class A. The program stores 126 networks and 16777214 hosts. The Directed Broadcast Address is generated by keeping the first octet unchanged and setting the remaining three octets to 255.

9. **Class B:** If the first octet is between 128 and 191, the IP address belongs to Class B. The program stores 16384 networks and 65534 hosts. The last two octets are set to 255 to generate the DBA.

10. **Class C:** If the first octet is between 192 and 223, the IP address belongs to Class C. The program stores 2097152 networks and 254 hosts. The last octet is set to 255 to generate the DBA.

11. **Class D:** If the first octet is between 224 and 239, the IP address belongs to Class D. The number of networks, hosts and DBA are displayed as `N/A`.

12. **Class E:** If the first octet is between 240 and 255, the IP address belongs to Class E. The number of networks, hosts and DBA are also displayed as `N/A`.

13. **Special Addresses:** If the first octet is 0 or 127, the program classifies the address as Special and displays `-` for the network, host and broadcast information.

14. **Displaying the Table:** Finally, the program uses `printf()` to display all the IP addresses along with their classes, number of networks, number of hosts, LBA and DBA in a properly formatted table.

## 3. Conclusion

This program classifies IPv4 addresses into Class A, B, C, D and E based on their first octet. It also calculates the number of networks, number of hosts, Limited Broadcast Address (LBA) and Directed Broadcast Address (DBA) for the respective IP classes.