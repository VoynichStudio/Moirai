# Thomas - gRPC Protobuf Definitions

This repository contains the protobuf definitions for the gRPC Chat Server and other related services. It defines the message structures and RPC service interfaces used for communication.

## Features
- Defines protobuf messages for users, channels, and messages
- Supports gRPC and Buf's Connect RPC protocol
- Well-structured API definitions for chat services

## Installation

### Prerequisites
- Buf CLI
- Protobuf Compiler (protoc)

### Setup
1. Clone the repository:
   ```sh
   git clone https://github.com/VoynichStudio/Moirai.git
   cd Thomas
   ```
2. Install dependencies:
   ```sh
   buf mod update
   ```

## Generating Code

To generate Go code from the protobuf definitions:
```sh
buf generate
```

To check for linting issues:
```sh
buf lint
```

## Directory Structure
```
├── proto/
│   ├── chat/
│   │   ├── v1/
│   │   │   ├── chat.proto
│   ├── google/
│   │   ├── protobuf/
│   │   │   ├── timestamp.proto
├── buf.yaml
├── buf.lock
```

## Contributing
Please follow the repository structure and keep the protobuf definitions well-organized.

## License
MIT License

