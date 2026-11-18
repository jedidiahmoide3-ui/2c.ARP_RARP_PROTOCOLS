# 2c.SIMULATING ARP /RARP PROTOCOLS
## NAME : JEDIDIAH M D
## REG NO : 212225230116
## AIM
To write a python program for simulating ARP protocols using TCP.
## ALGORITHM:
## Client:
1. Start the program
2. Using socket connection is established between client and server.
3. Get the IP address to be converted into MAC address.
4. Send this IP address to server.
5. Server returns the MAC address to client.
## Server:
1. Start the program
2. Accept the socket which is created by the client.
3. Server maintains the table in which IP and corresponding MAC addresses are
stored.
4. Read the IP address which is send by the client.
5. Map the IP address with its MAC address and return the MAC address to client.
P
## PROGRAM - ARP
client.py
```
import socket 
s=socket.socket() 
s.bind(('localhost',9000)) 
s.listen(5) 
c,addr=s.accept() 
address={"165.165.80.80":"6A:08:AA:C2","165.165.79.1":"8A:BC:E3:FA"}; 
while True: 
    ip=c.recv(1024).decode() 
    try: 
        c.send(address[ip].encode()) 
    except KeyError: 
        c.send("Not Found".encode())
```
server.py
```
import socket 
s=socket.socket() 
s.connect(('localhost',9000)) 
while True: 
    ip=input("Enter logical Address : ") 
    s.send(ip.encode()) 
    print("MAC Address",s.recv(1024).decode())
```
## OUPUT - ARP
<img width="925" height="402" alt="image" src="https://github.com/user-attachments/assets/fdeef604-2f1c-4d1f-9065-f40621adffd4" />

## PROGRAM - RARP
client.py
```
import socket 
s=socket.socket() 
s.bind(('localhost',7000)) 
s.listen(5)
c,addr=s.accept() 
address={"6A:08:AA:C2":"192.168.1.100","8A:BC:E3:FA":"192.168.1.99"}; 
while True:
    ip=c.recv(1024).decode() 
    try: 
        c.send(address[ip].encode()) 
    except KeyError: 
        c.send("Not Found".encode())

```
server.py
```
import socket 
s=socket.socket() 
s.connect(('localhost',7000))
while True: 
    ip=input("Enter MAC Address : ") 
    s.send(ip.encode()) 
    print("Logical Address", s.recv(1024).decode())

```

## OUPUT -RARP
<img width="1317" height="417" alt="image" src="https://github.com/user-attachments/assets/1695f10b-d10d-4638-99ae-4ff4701a4600" />

## RESULT
Thus, the python program for simulating ARP protocols using TCP was successfully 
executed.
