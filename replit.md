# Replit.md

## Overview

This is a Python-based gaming bot application designed for Free Fire (a mobile battle royale game). The bot implements TCP socket connections to game servers, handles encrypted protocol buffer (protobuf) communication, and provides automated guild/friends bot functionality. The application uses custom encryption (AES-CBC) for packet encoding/decoding and interacts with game servers through protobuf-serialized messages.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Core Components

1. **Main Application (`main.py`)**
   - Entry point that orchestrates the bot functionality
   - Handles Flask web server setup for external API access
   - Manages TCP socket connections to game servers
   - Uses threading for concurrent operations

2. **Protocol Buffer Layer (`Aashish_main/` directory)**
   - Contains compiled protobuf message definitions for:
     - Login requests/responses (`aashish_MajoRLoGinrEq_pb2.py`, `aashish_MajoRLoGinrEs_pb2.py`)
     - Chat/whisper messages (`aashish_DEcwHisPErMsG_pb2.py`, `aashish_GenWhisperMsg_pb2.py`)
     - Team messaging (`aashish_Team_msg_pb2.py`)
     - Port/connection data (`aashish_PorTs_pb2.py`)
     - Friend data structures (`aashish_Fo_pb2.py`)
   - All protobuf files are pre-compiled Python modules

3. **Encryption Module (`aashish_xC4.py`)**
   - AES-CBC encryption/decryption for packet security
   - Hardcoded Key and IV for game protocol compatibility
   - UID encoding/decoding utilities for player identification
   - Variable-length integer encoding (protobuf varint style)

4. **HTTP Headers & API Client (`aashish_xHeaders.py`)**
   - Manages authentication tokens
   - Handles HTTP requests to game API endpoints
   - Token refresh mechanism running in background thread
   - Emote equipping and other API operations

### Design Patterns

- **Background Token Refresh**: Daemon thread continuously fetches fresh tokens every 5 hours from external Azure-hosted service
- **Async/Await Pattern**: Encryption functions are async-capable for non-blocking I/O
- **Protobuf Serialization**: All game communication uses Google Protocol Buffers for structured data exchange

### Data Flow

1. Load account credentials from `accounts.json`
2. Authenticate via HTTP API to obtain JWT tokens
3. Establish TCP socket connection to game server
4. Send/receive AES-encrypted protobuf messages
5. Process game events (guild actions, friend requests, chat)

## External Dependencies

### Third-Party Services

- **Azure Token Service**: `tokens-asfufvfshnfkhvbb.francecentral-01.azurewebsites.net` - External token provider for authentication refresh
- **Game API Servers**: Various `clientbp.ggblueshark.com` endpoints for game operations

### Python Libraries

| Library | Purpose |
|---------|---------|
| `google-protobuf` | Protocol buffer message serialization |
| `pycryptodome` | AES encryption for packet security |
| `requests` / `aiohttp` | HTTP client for API calls |
| `flask` | Web server for external API access |
| `PyJWT` | JWT token handling |
| `protobuf-decoder` | Parsing raw protobuf data |
| `pytz` | Timezone handling |
| `cfonts` | Terminal styling/banners |
| `psutil` | System process utilities |

### Data Storage

- **`accounts.json`**: Stores account credentials (UID -> session token mapping)
- **`token.txt`**: Cached authentication token (written by background refresh thread)
- **`aashish_emotes.json`**: Game emote ID mappings

### Network Protocol

- **TCP Sockets**: Direct socket connections to game servers
- **AES-CBC Encryption**: All packets encrypted with static Key/IV
- **Protobuf Messages**: Binary serialization format for all game data