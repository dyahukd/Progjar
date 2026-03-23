# Progjar

# =========================
# client.py
# =========================
import socket
import threading
import os

HOST = '127.0.0.1'
PORT = 5000

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect((HOST, PORT))


def receive():
    while True:
        try:
            data = client.recv(1024)
            if not data:
                break
            print(data.decode())
        except:
            break


def send():
    while True:
        msg = input()
        if msg.startswith('/upload'):
            filename = msg.split()[1]
            if os.path.exists(filename):
                client.send(msg.encode())
                with open(filename, 'rb') as f:
                    client.sendall(f.read())
            else:
                print("File tidak ditemukan")
        else:
            client.send(msg.encode())


threading.Thread(target=receive).start()
threading.Thread(target=send).start()


# =========================
# server-thread.py
# =========================
import socket
import threading
import os

HOST = '127.0.0.1'
PORT = 5000
clients = []

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind((HOST, PORT))
server.listen(5)

print("Server thread running...")


def broadcast(message, conn):
    for client in clients:
        if client != conn:
            try:
                client.send(message)
            except:
                client.close()
                clients.remove(client)


def handle_client(conn, addr):
    print(f"Connected: {addr}")
    while True:
        try:
            data = conn.recv(1024)
            if not data:
                break

            msg = data.decode()

            if msg.startswith('/list'):
                files = os.listdir('.')
                conn.send(str(files).encode())

            elif msg.startswith('/upload'):
                filename = msg.split()[1]
                with open(filename, 'wb') as f:
                    file_data = conn.recv(4096)
                    f.write(file_data)
                conn.send(f"Upload {filename} berhasil".encode())

            elif msg.startswith('/download'):
                filename = msg.split()[1]
                if os.path.exists(filename):
                    with open(filename, 'rb') as f:
                        conn.sendall(f.read())
                else:
                    conn.send(b"File tidak ada")

            else:
                print(msg)
                broadcast(data, conn)

        except:
            break

    conn.close()
    clients.remove(conn)


while True:
    conn, addr = server.accept()
    clients.append(conn)
    threading.Thread(target=handle_client, args=(conn, addr)).start()


# =========================
# server-sync.py (simple)
# =========================
import socket

HOST = '127.0.0.1'
PORT = 5001

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind((HOST, PORT))
server.listen(1)

print("Server sync running...")

while True:
    conn, addr = server.accept()
    print("Connected:", addr)

    while True:
        data = conn.recv(1024)
        if not data:
            break
        conn.send(data)

    conn.close()


# =========================
# server-select.py
# =========================
import socket
import select

HOST = '127.0.0.1'
PORT = 5002

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind((HOST, PORT))
server.listen(5)

sockets_list = [server]
clients = {}

print("Server select running...")

while True:
    read_sockets, _, _ = select.select(sockets_list, [], [])

    for notified_socket in read_sockets:
        if notified_socket == server:
            client_socket, client_address = server.accept()
            sockets_list.append(client_socket)
            clients[client_socket] = client_address
            print("Connected:", client_address)
        else:
            try:
                message = notified_socket.recv(1024)
                if not message:
                    sockets_list.remove(notified_socket)
                    continue
                for client_socket in clients:
                    if client_socket != notified_socket:
                        client_socket.send(message)
            except:
                sockets_list.remove(notified_socket)


# =========================
# server-poll.py
# =========================
import socket
import select

HOST = '127.0.0.1'
PORT = 5003

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.bind((HOST, PORT))
server.listen(5)
server.setblocking(False)

poll = select.poll()
poll.register(server, select.POLLIN)

connections = {}

print("Server poll running...")

while True:
    events = poll.poll()

    for fd, flag in events:
        if fd == server.fileno():
            conn, addr = server.accept()
            conn.setblocking(False)
            poll.register(conn, select.POLLIN)
            connections[conn.fileno()] = conn
            print("Connected:", addr)
        else:
            conn = connections[fd]
            try:
                data = conn.recv(1024)
                if not data:
                    poll.unregister(fd)
                    conn.close()
                    continue
                for c in connections.values():
                    if c != conn:
                        c.send(data)
            except:
                poll.unregister(fd)
                conn.close()
