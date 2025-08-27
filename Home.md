📖 srvfalar – Speech Synthesis Service
📌 Índice

[🇧🇷 Português](https://github.com/marcelomaurin/srvFalar/wiki/Home/)

[🇬🇧 English](https://github.com/marcelomaurin/srvFalar/wiki/Home/)

[🇪🇸 Español](https://github.com/marcelomaurin/srvFalar/wiki/Home/)

# 🇧🇷 Português
## 🎯 Objetivo

O srvfalar é um serviço de síntese de fala multiplataforma, capaz de operar tanto em modo offline quanto online:

Offline: motores locais como eSpeak (Linux e Windows) ou sintetizador nativo do Windows.

Online: integração com Google TTS ou outros serviços em nuvem.

Isso garante independência de plataforma e aproveita os recursos de cada sistema operacional.

## ⚙️ Instalação

### Linux (x86 ou ARM):

sudo apt install ./srvfalar-1.2_amd64.deb


Para ARM, use o pacote equivalente (armhf/aarch64).
No Windows, instale o executável fornecido.

## 🚀 Uso

Serviço escuta na porta TCP 8096.

Cliente conecta via socket TCP e envia texto UTF-8 terminado em ASCII 13 (\r).

O texto é imediatamente convertido em fala.

Exemplo (Python)
import socket
HOST = "127.0.0.1"
PORT = 8096

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((HOST, PORT))
s.sendall(b"Bom dia, sistema iniciado!\r")
s.close()

## 🛠️ Ferramentas

# ToolFalar (cliente Windows/Linux): simulação e testes.

App Windows: uso direto com vozes nativas.

# 🇬🇧 English
🎯 Goal

srvfalar is a cross-platform speech synthesis service, supporting both offline and online modes:

Offline: engines such as eSpeak (Linux and Windows) or Windows native speech synthesis.

Online: integration with Google TTS or other cloud services.

Ensures platform independence while leveraging each OS’s capabilities.

## ⚙️ Installation

### Linux (x86 or ARM):

sudo apt install ./srvfalar-1.2_amd64.deb


For ARM, use the appropriate armhf/aarch64 package.
On Windows, install the provided executable.

## 🚀 Usage

The service listens on TCP port 8096.

Client connects via TCP socket and sends UTF-8 text terminated with ASCII 13 (\r).

The text is instantly converted into speech.

## Example (Python)
import socket
HOST = "127.0.0.1"
PORT = 8096

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((HOST, PORT))
s.sendall(b"Hello, the system is now running!\r")
s.close()

## 🛠️ Tools

ToolFalar (Windows/Linux client): simulate and test speech.

Windows App: direct use with native voices.

# 🇪🇸 Español
## 🎯 Objetivo

srvfalar es un servicio de síntesis de voz multiplataforma, con soporte tanto offline como online:

Offline: motores como eSpeak (Linux y Windows) o el sintetizador nativo de Windows.

Online: integración con Google TTS u otros servicios en la nube.

Garantiza independencia de plataforma y aprovecha los recursos de cada sistema.

## ⚙️ Instalación

### Linux (x86 o ARM):

sudo apt install ./srvfalar-1.2_amd64.deb


Para ARM, use el paquete correspondiente (armhf/aarch64).
En Windows, instale el ejecutable proporcionado.

## 🚀 Uso

El servicio escucha en el puerto TCP 8096.

El cliente se conecta vía socket TCP y envía texto UTF-8 terminado con ASCII 13 (\r).

El texto se convierte inmediatamente en voz.

Ejemplo (Python)
import socket
HOST = "127.0.0.1"
PORT = 8096

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((HOST, PORT))
s.sendall(b"Buenos días, el sistema está en marcha!\r")
s.close()

## 🛠️ Herramientas

### ToolFalar (cliente Windows/Linux): simulación de voz.

Aplicación Windows: uso directo con voces nativas.

# 💌 Contato / Contact / Contacto: [marcelomaurinmartins@gmail.com](mailto:marcelomaurinmartins@gmail.com)