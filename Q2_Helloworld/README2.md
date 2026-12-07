# TCP Socket Programming – Sending One Message (Client-Server Communication)

## 1. Sender Code

```c
#include<stdio.h>
#include<stdlib.h>
#include<sys/types.h>
#include<sys/socket.h>
#include<netinet/in.h>
#include<unistd.h>

int main()
{
//create Socket
int clientsocket,a,b,sum;
//char serverresponse[256];
struct sockaddr_in serveraddress;

clientsocket=socket(AF_INET,SOCK_STREAM,0);// create socket
//SOCKET function returns the integer
if(clientsocket<0)
printf("socket is not created\n");
else 
printf("socket is created succesfully\n");

serveraddress.sin_family=AF_INET;
serveraddress.sin_port=htons(9000);
//serveraddress.sin_addr.s_addr= htons("192.168.56.1");
serveraddress.sin_addr.s_addr= INADDR_ANY;

int constatus=connect(clientsocket,(struct sockaddr *) &serveraddress, sizeof(serveraddress));
 
 if(constatus==-1)
 printf("there was an error in the connection\n");
 else 
 printf("connection is estableshed");
 

 char serverresponse[256];
 int len=sizeof(serverresponse);
 recv(clientsocket,&serverresponse,len,0);
 
 printf("The reply from the server is:%s\n",serverresponse);
 
 close(clientsocket);
 
 return 0;
 
 }
```

## 2. Receiver Code

```c
#include<stdio.h>
#include<stdlib.h>
#include<sys/types.h>
#include<sys/socket.h>
#include<netinet/in.h>
#include <unistd.h>

int main()
{
int serversocket,client_socket,bindstatus,a,b,sum=0;
char servermessage[256]="Hello Client and we are connected now";
struct sockaddr_in serveraddress;


serversocket=socket(AF_INET,SOCK_STREAM,0);
if(serversocket<0)
printf("socket failed");
serveraddress.sin_family=AF_INET;
serveraddress.sin_port=htons(9000);
//serveraddress.sin_addr.s_addr= htons("192.168.56.1");
serveraddress.sin_addr.s_addr= INADDR_ANY;

bindstatus=bind(serversocket,(struct sockaddr *)&serveraddress, sizeof(serveraddress));
if(bindstatus<0)
printf("binding failed\n");
else
printf("binding is successful\n");

listen(serversocket,3);
printf("Send reply to the client\n");

//clientsocket=accept(serversocket,( struct sockaddr *)&clientsocket, sizeof(clientsocket));
client_socket=accept(serversocket,NULL,NULL);
if(client_socket<0)
printf("connection is rejected by server\n");
else
printf("connection is accepted by server\n");
printf("\n");

send(client_socket,servermessage,sizeof(servermessage),0);

close(serversocket);
return 0;

}
```

## 3. Sender Code Explanation

1. **Header Files:** The program includes the required header files for input/output operations, socket programming, network communication and closing sockets.

2. **Variable Declaration:** `clientsocket` is used to create the socket, while `serveraddress` stores the server's address information. `serverresponse` stores the message received from the server.

3. **Socket Creation:** The `socket()` function creates a TCP socket using `AF_INET` for IPv4 and `SOCK_STREAM` for TCP communication.

4. **Socket Checking:** The program checks whether the socket is created successfully. If the returned value is negative, it displays an error message.

5. **Server Address Configuration:** The program sets the address family to IPv4 and the port number to `9000` using `htons()`.

6. **Connection Establishment:** The `connect()` function establishes a connection between the client and server using the server's address information.

7. **Receiving Message:** The `recv()` function receives the message sent by the server and stores it in the `serverresponse` array.

8. **Displaying Message:** The `printf()` function displays the message received from the server.

9. **Closing Socket:** Finally, the `close()` function closes the client socket and terminates the connection.

## 4. Receiver Code Explanation

1. **Header Files:** The receiver includes the required header files for input/output operations, socket programming, network communication and closing sockets.

2. **Variable Declaration:** `serversocket` is used for the main server socket, while `client_socket` handles the accepted client connection. `servermessage` stores the message that will be sent to the client.

3. **Socket Creation:** The `socket()` function creates a TCP socket using `AF_INET` and `SOCK_STREAM`.

4. **Server Address Configuration:** The program sets the address family to IPv4 and the port number to `9000`. `INADDR_ANY` allows the server to accept connections through any available local network interface.

5. **Binding:** The `bind()` function assigns the specified IP address and port number to the server socket.

6. **Listening:** The `listen()` function makes the server ready to accept incoming client connections. Here, `3` represents the maximum pending connection queue length.

7. **Accepting Connection:** The `accept()` function accepts the connection request from the client. It creates a new socket called `client_socket` for communication with the client.

8. **Sending Message:** The `send()` function sends the predefined message stored in `servermessage` to the connected client.

9. **Closing Socket:** Finally, the `close()` function closes the server socket and terminates the program.

## Conclusion

TCP Socket Programming allows a client and server to communicate reliably over a network. In this program, the client establishes a connection with the server, and the server sends a predefined message to the client using the `send()` and `recv()` functions.