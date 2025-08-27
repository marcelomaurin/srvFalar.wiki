# 📡 Protocolo de Comunicação — srvfalar
📌 Índice

[🇧🇷 Português](https://github.com/marcelomaurin/srvFalar/wiki/_new#-portugu%C3%AAs)

[🇬🇧 English](https://github.com/marcelomaurin/srvFalar/wiki/_new#-english)

[🇪🇸 Español](https://github.com/marcelomaurin/srvFalar/wiki/_new#-espa%C3%B1ol)

# 🇧🇷 Português
## 🎯 Descrição

O protocolo do srvfalar é simples:

Conexão via socket TCP na porta 8096.

Enviar texto UTF-8, terminado com ASCII 13 (\r).

O servidor sintetiza a fala e encerra a conexão.

Cada nova fala = nova conexão.

##🔌 Exemplo (Python)
import socket

HOST = "127.0.0.1"
PORT = 8096

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect((HOST, PORT))
    s.sendall(b"Bom dia! Sistema iniciado.\r")
    # conexão é fechada automaticamente no with

## 🌐 Exemplo (cURL)
curl telnet://127.0.0.1:8096 -0 --data-binary "Bom dia! Sistema iniciado.\r"

# 🇬🇧 English
## 🎯 Description

The srvfalar protocol is straightforward:

Connect via TCP socket on port 8096.

Send UTF-8 text, terminated with ASCII 13 (\r).

The server speaks the text and closes the connection.

Each utterance requires a new connection.

## 🔌 Example (Python)
import socket

HOST = "127.0.0.1"
PORT = 8096

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect((HOST, PORT))
    s.sendall(b"Hello! The system is now running.\r")

## 🌐 Example (cURL)
curl telnet://127.0.0.1:8096 -0 --data-binary "Hello! The system is now running.\r"

# 🇪🇸 Español
## 🎯 Descripción

El protocolo de srvfalar es muy sencillo:

Conexión mediante socket TCP en el puerto 8096.

Enviar texto UTF-8, terminado con ASCII 13 (\r).

El servidor sintetiza la voz y cierra la conexión.

Cada frase requiere una nueva conexión.

## 🔌 Ejemplo (Python)
import socket

HOST = "127.0.0.1"
PORT = 8096

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect((HOST, PORT))
    s.sendall(b"¡Buenos días! El sistema está en marcha.\r")

## 🌐 Ejemplo (cURL)
curl telnet://127.0.0.1:8096 -0 --data-binary "¡Buenos días! El sistema está en marcha.\r"