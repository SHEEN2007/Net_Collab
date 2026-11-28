# NetCollab
### Secure Team Collaboration and Project Management Platform

NetCollab is a secure, network-enabled collaboration platform designed to simplify teamwork, project coordination, communication, and file sharing. It combines a client-server architecture with networking protocols, cryptographic mechanisms, and blockchain-based verification to provide a structured and verifiable collaborative environment.

The platform enables users to create and manage projects, coordinate tasks, communicate with teammates, share encrypted artifacts, and maintain verifiable records of project contributions.

---

## Table of Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Computer Networks Concepts](#computer-networks-concepts)
- [Security Implementation](#security-implementation)
- [Blockchain Integration](#blockchain-integration)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Team Contributions](#team-contributions)
- [Future Enhancements](#future-enhancements)
- [Disclaimer](#disclaimer)

---

## Overview

Collaborative projects often involve multiple participants working on shared tasks, exchanging messages, transferring files, and tracking progress. Managing these activities across separate platforms can create communication gaps, security concerns, and difficulties in verifying individual contributions.

NetCollab addresses these challenges through an integrated collaboration platform.

It follows a centralised client-server architecture in which the frontend communicates with the backend through REST APIs, while dedicated networking components support real-time communication. Cryptographic techniques protect sensitive information and artifact contents, while blockchain technology provides an additional layer of tamper-evident verification for selected project records.

### Core Idea

**Collaborate. Communicate. Secure. Verify.**

---

## Objectives

- Develop a centralised platform for collaborative project management.
- Enable reliable communication between multiple connected users.
- Implement network-based messaging and file-sharing mechanisms.
- Protect shared artifacts using encryption.
- Verify artifact integrity using cryptographic hashing.
- Manage project teams, tasks, milestones, and permissions.
- Maintain tamper-evident records of selected contributions and approvals using blockchain.
- Integrate networking, cybersecurity, database management, and blockchain concepts into one application.

---

## Key Features

### 1. User Authentication and Project Management

- User registration and login.
- User profile management.
- Creation and management of project teams.
- Project creation and membership management.
- Task assignment and tracking.
- Milestone management.
- Role-based access and project permissions.

### 2. Real-Time Team Communication

- Communication between connected project members.
- Client-server messaging architecture.
- TCP-based communication.
- Concurrent client handling using multithreading.
- Group-based message distribution.
- Secure communication mechanisms using AES and RSA-based key exchange.

### 3. Secure Artifact Management

- Upload and download project artifacts.
- Project-specific artifact organisation.
- Encrypted file storage and retrieval.
- AES-256-GCM encryption.
- RSA-OAEP-based AES key protection.
- SHA-256 integrity verification.
- Artifact version history.
- Secure sharing with authorised recipients.
- View and download permissions.
- Access revocation.
- Recipient-specific encryption key distribution.

### 4. Blockchain-Based Verification

- Smart-contract-based project records.
- Artifact hash registration.
- Contribution records.
- Milestone approval records.
- Transaction and event tracking.
- Verification of selected project activities.
- Blockchain-backed auditability.

---

## System Architecture

NetCollab follows a modular client-server architecture.

The frontend provides the user interface, while the backend handles application logic, authentication, database operations, networking services, and artifact management.

The blockchain layer provides an additional verification mechanism for selected records.

### Architecture Overview

```text
                 NETCOLLAB PLATFORM
                         |
              +--------------------+
              |    React Frontend  |
              |   Tailwind CSS     |
              +--------------------+
                         |
              +--------------------+
              | Communication Layer|
              +--------------------+
                    |         |
              REST APIs    TCP Sockets
                    |         |
          +---------------------------+
          |       Django Backend      |
          |     Django REST Framework |
          +---------------------------+
                    |
          +---------+----------+
          |                    |
     +---------+         +------------+
     |  MySQL  |         | Networking |
     |Database |         |  Services  |
     +---------+         +------------+
          |
     +-----------------------------+
     |     Artifact Management     |
     | Encryption / Hashing /      |
     | File Storage / Permissions  |
     +-----------------------------+
                    |
          +-----------------------+
          | Blockchain Integration|
          | Solidity Smart Contract|
          +-----------------------+
                    |
          +-----------------------+
          | Ganache / EVM Network |
          +-----------------------+
```

### Major Components

| Component | Responsibility |
|---|---|
| React Frontend | User interface and client-side interactions |
| Django Backend | Application logic and REST APIs |
| MySQL | Persistent application data |
| TCP Networking Services | Network-based communication and concurrent client handling |
| Artifact Management | File upload, download, encryption and sharing |
| Cryptographic Layer | Confidentiality and integrity mechanisms |
| Blockchain Layer | Verifiable records of selected project activities |
| Ganache | Local blockchain development and testing |

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Tailwind CSS |
| Backend | Python, Django |
| API Framework | Django REST Framework |
| Database | MySQL |
| Networking | TCP Sockets, Python Socket Programming, Multithreading |
| Symmetric Encryption | AES-256-GCM |
| Asymmetric Cryptography | RSA-OAEP |
| Hashing | SHA-256 |
| Smart Contracts | Solidity |
| Blockchain Development | Hardhat |
| Local Blockchain | Ganache |
| Blockchain Integration | ethers.js v6 |
| Wallet Integration | MetaMask |
| Version Control | Git, GitHub |

---

## Computer Networks Concepts

NetCollab demonstrates several fundamental Computer Networks concepts through its communication and file-management modules.

### 1. Client-Server Architecture

The platform uses a centralised server to coordinate requests from multiple clients. Users interact with the backend to access project information, communicate, and manage shared artifacts.

### 2. TCP Socket Programming

TCP sockets provide communication endpoints between clients and networking services.

Important socket operations include:

- `socket()` – Creates a socket.
- `bind()` – Associates the server socket with an address and port.
- `listen()` – Places the server in listening mode.
- `accept()` – Accepts incoming client connections.
- `connect()` – Establishes a client connection.
- `send()` / `sendall()` – Transmits data.
- `recv()` – Receives data.
- `close()` – Closes a socket connection.

### 3. TCP Protocol

TCP provides reliable, connection-oriented communication through:

- Three-way handshake.
- Sequencing and acknowledgements.
- Error detection and retransmission.
- Ordered byte-stream delivery.
- Flow control.
- Congestion control.

### 4. Multithreading

Python multithreading allows the server to handle multiple client connections concurrently.

A dedicated handler thread can process communication for each connected client, allowing other clients to continue interacting with the server.

### 5. Application-Level Broadcasting

For group messaging, the server receives a message from one client, identifies the relevant chat group, and forwards the message through the individual TCP connections of eligible recipients.

### 6. HTTP and REST APIs

The frontend communicates with Django through REST APIs.

HTTP POST requests support operations such as artifact uploads, while HTTP GET requests retrieve artifacts and other application data.

In the project's typical HTTP/1.1 or HTTP/2 deployment, TCP provides the underlying transport.

### 7. File Transfer

The artifact module uses HTTP-based upload and download requests through Django APIs. TCP provides reliable transport underneath the HTTP communication in the standard configuration.

Where a dedicated TCP socket transfer service is used, socket programming provides the direct application-level transfer mechanism.

### 8. Data Integrity

SHA-256 hashing is used to calculate a cryptographic digest of an artifact. The downloaded file's digest can be compared with the expected hash to detect content modifications.

---

## Security Implementation

Security is an important part of NetCollab, particularly for communication and artifact sharing.

### AES-256-GCM

AES is a symmetric encryption algorithm used to encrypt artifact contents.

AES-256-GCM provides authenticated encryption, supporting both confidentiality and detection of unauthorised modifications to encrypted data.

### RSA-OAEP

RSA is an asymmetric cryptographic algorithm using a public and private key pair.

In NetCollab, RSA-OAEP is used to protect AES encryption keys.

The recipient's public key is used to wrap the AES key, while the corresponding private key is required to unwrap it.

### SHA-256

SHA-256 is a cryptographic hash function that generates a 256-bit digest.

It is used to verify whether downloaded artifact contents match the expected original file.

### Secure Artifact-Sharing Workflow

1. The sender selects an artifact.
2. The artifact is encrypted using AES-256-GCM.
3. The AES key is protected using RSA-based key wrapping.
4. The sender retrieves the recipient's registered public key.
5. The AES key is rewrapped for the recipient.
6. The backend stores the recipient-specific wrapped key and sharing permissions.
7. The authorised recipient downloads the encrypted artifact.
8. The recipient uses their private key to recover the AES key.
9. The artifact is decrypted and its SHA-256 hash is verified.

**Security note:** Private keys should remain under the control of their respective users. Production deployments should additionally use HTTPS/TLS, secure key backup, wallet ownership verification, and appropriate key-management practices.

---

## Blockchain Integration

NetCollab incorporates blockchain technology to provide a verifiable record of selected project activities.

The blockchain layer is designed to complement the centralised application rather than replace the database or file-storage system.

### Purpose

- Maintain tamper-evident records of selected contributions.
- Register artifact hashes for verification.
- Record milestone approvals.
- Track relevant blockchain transactions.
- Provide an additional layer of accountability.

### Smart Contract

The Solidity smart contract, `NetCollabRegistry.sol`, is intended to manage operations such as:

- Project registration.
- Project-level authorisation.
- Artifact hash registration.
- Contribution records.
- Milestone approvals.
- Event emission for important operations.

### Technology Used

- Solidity – Smart contract development.
- Hardhat – Contract compilation and testing.
- Ganache – Local blockchain environment.
- ethers.js – Interaction with smart contracts.
- MetaMask – Wallet connection and transaction signing.

### On-Chain and Off-Chain Storage

NetCollab follows a hybrid storage approach.

| On-Chain | Off-Chain |
|---|---|
| Selected artifact hashes | Actual artifact files |
| Contribution records | User profiles |
| Milestone approval records | Project descriptions |
| Verification events | Tasks and messages |
| Transaction references | Application data |

This approach avoids storing large files and unnecessary personal information directly on the blockchain.

**Note:** Blockchain records provide tamper-evident evidence of recorded actions. They do not independently establish the truth, quality, or authorship of the underlying work.

---

## Project Structure

The repository is organised into three primary modules:

```text
NetCollab/
│
├── backend/
│   ├── manage.py
│   ├── accounts/
│   ├── projects/
│   ├── artifacts/
│   ├── networking/
│   ├── requirements.txt
│   └── ...
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── api.js
│   │   └── ...
│   ├── package.json
│   └── ...
│
├── blockchain/
│   ├── contracts/
│   ├── test/
│   ├── scripts/
│   ├── hardhat.config.ts
│   └── package.json
│
└── README.md
```

*The directory names above illustrate the logical organisation. Adjust them to match the actual repository contents.*

---

## Installation and Setup

Follow these steps to run NetCollab locally.

### Prerequisites

Install the following:

- Python 3.10 or later.
- Node.js and npm.
- MySQL Server.
- Git.
- Ganache Desktop or another compatible local EVM development network.
- MetaMask browser extension (for blockchain interactions).

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd NetCollab
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the database and environment variables as described below.

Run migrations:

```bash
python manage.py makemigrations
python manage.py migrate
```

Create an administrator account if required:

```bash
python manage.py createsuperuser
```

Start the Django development server:

```bash
python manage.py runserver
```

The backend will typically be available at:

```text
http://127.0.0.1:8000/
```

### 3. Frontend Setup

Open a separate terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Open the local URL displayed by the development server, typically:

```text
http://localhost:5173/
```

### 4. Blockchain Setup

Open another terminal:

```bash
cd blockchain
```

Install dependencies:

```bash
npm install
```

Start Ganache and configure the local RPC endpoint.

Compile the smart contracts:

```bash
npx hardhat compile
```

Run the contract tests:

```bash
npx hardhat test
```

Deploy the contract using the deployment script configured in the project:

```bash
npx hardhat run scripts/deploy.ts --network ganache
```

The deployment script name and network configuration must match the actual repository setup.

### 5. Connect MetaMask

1. Install the MetaMask browser extension.
2. Add the local Ganache network using its RPC endpoint and actual chain ID.
3. Import a disposable Ganache development account if required.
4. Connect MetaMask to the NetCollab frontend.
5. Interact with the deployed smart contract.

**Important:** Use development accounts only. Never share private keys, seed phrases, or real wallet credentials.

---

## Environment Configuration

The backend requires appropriate database and application configuration.

Example environment variables:

```env
SECRET_KEY=your_django_secret_key
DEBUG=True

DB_NAME=netcollab
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_HOST=localhost
DB_PORT=3306
```

Frontend configuration may include:

```env
VITE_API_BASE_URL=http://127.0.0.1:8000
```

Blockchain configuration may include:

```env
GANACHE_RPC_URL=http://127.0.0.1:7545
```

Use the actual values configured in your local environment. Do not commit secret keys, passwords, private keys, or sensitive environment files to GitHub.

---

## Running the Application

For local development, start the required services in separate terminals:

| Service | Command |
|---|---|
| MySQL | Start MySQL Server |
| Django Backend | `python manage.py runserver` |
| React Frontend | `npm run dev` |
| Ganache | Start Ganache Desktop |
| Smart Contract Compilation | `npx hardhat compile` |
| Smart Contract Tests | `npx hardhat test` |

Once the services are running:

1. Open the frontend in your browser.
2. Register or log in.
3. Create or join a project.
4. Manage project tasks and milestones.
5. Communicate with team members.
6. Upload and manage artifacts.
7. Share files with authorised teammates.
8. Connect a wallet to access the blockchain verification functionality.

The availability of individual features depends on the modules configured and integrated in the running environment.

---


**NetCollab — Bringing secure communication, collaboration, and verifiable project management together.**
