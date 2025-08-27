# 📦 Projeto srvFalar – Arquitetura e Versões
📌 Índice

[🇧🇷 Português](https://github.com/marcelomaurin/srvFalar/wiki/_new#-portugu%C3%AAs)

[🇬🇧 English](https://github.com/marcelomaurin/srvFalar/wiki/_new#-english)

[🇪🇸 Español](https://github.com/marcelomaurin/srvFalar/wiki/_new#-espa%C3%B1ol)

# 🇧🇷 Português
## 🎯 Visão Geral

O srvFalar possui duas implementações principais:

src (C – Offline)

Versão mais antiga.

Destinada a aplicações offline, onde não há internet ou não se deseja depender de serviços externos.

Suporte a dois motores de voz:

## eSpeak (multiplataforma, mas com qualidade de fala limitada).

Biblioteca nativa do Windows (utilizando SAPI, com vozes do sistema).

Necessário instalar TTS no idioma alvo (atualmente compilado para Português).

## python (Online)

Versão mais recente.

Destinada a aplicações online, com acesso à internet.

Integração com Google TTS (melhor qualidade de voz, suporte a vários idiomas).

Flexibilidade maior para multiplataforma (Linux, Windows, ARM).

# 🇬🇧 English
🎯 Overview

srvFalar has two main implementations:

## src (C – Offline)

Older version.

Designed for offline applications, where internet is not available or desired.

Supports two speech engines:

 eSpeak (cross-platform, but limited speech quality).

Windows native library (SAPI voices).

Requires a TTS voice package for the target language (currently compiled for Portuguese).

## python (Online)

Newer version.

Designed for online applications, leveraging internet access.

Integration with Google TTS (higher quality speech, multi-language support).

Provides more flexibility across platforms (Linux, Windows, ARM).

# 🇪🇸 Español
## 🎯 Visión General

srvFalar tiene dos implementaciones principales:

## src (C – Offline)

Versión más antigua.

Diseñada para aplicaciones offline, sin dependencia de internet.

Compatible con dos motores de voz:

## eSpeak (multiplataforma, pero con calidad limitada).

Biblioteca nativa de Windows (SAPI con voces del sistema).

Requiere instalar TTS en el idioma objetivo (actualmente compilado para Portugués).

## python (Online)

Versión más reciente.

Diseñada para aplicaciones online, con acceso a internet.

Integración con Google TTS (mejor calidad de voz y soporte multilingüe).

Mayor flexibilidad multiplataforma (Linux, Windows, ARM).