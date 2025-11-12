# HLF University Consortium - Student Record Management System

A blockchain-based system for managing student records across multiple universities using Hyperledger Fabric.

## What is This Project?

This is a **decentralized student record management system** that allows multiple universities to share and manage student information securely on a blockchain. Think of it as a shared, tamper-proof database where universities can add, update, and view student records without relying on a central authority.

### The Problem It Solves

- **Manual Record Transfers**: Currently, when students transfer between universities, their records must be manually verified and transferred
- **Trust Issues**: Universities need to trust each other's record-keeping systems
- **No Audit Trail**: It's difficult to track who made changes to student records and when
- **Data Integrity**: Paper records or centralized databases can be altered or lost

### The Solution

Using blockchain technology, this system provides:
- **Immutable Records**: Once written, student data cannot be secretly altered
- **Transparency**: All participating universities can see the same information
- **Audit Trail**: Every change is recorded with timestamps and creator information
- **Decentralized Trust**: No single university controls the data

## Technology Stack

- **Blockchain Platform**: Hyperledger Fabric 2.x
- **Smart Contract Language**: Go (using Fabric Contract API)
- **Backend**: Node.js with Express.js and Fabric SDK
- **Frontend**: HTML, Bootstrap, jQuery
- **Database**: CouchDB (state database for each peer)
- **Deployment**: Docker and Docker Compose
- **Monitoring**: Hyperledger Explorer

## Network Architecture

### Organizations (Universities)

The network consists of 3 universities:

1. **Natuni (natuni.edu)** - Founder organization with 2 peers
   - `cit.natuni.edu:7051` - Computer Science department
   - `cst.natuni.edu:8051` - Engineering department

2. **Privateuni (privateuni.edu)** - 1 peer
   - `bus.privateuni.edu:9051` - Business school

3. **Interuni (interuni.edu)** - 1 peer
   - `arts.interuni.edu:10051` - Arts department

### Blockchain Components

- **Orderer**: `orderer.natuni.edu:7050` (Solo consensus for development)
- **Channel**: `natunichannel` - Shared ledger between all organizations
- **Total Peers**: 4 peers across 3 organizations
- **Chaincode**: Student Management smart contract written in Go

### How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Application                        │
│                   (Web Browser/Frontend)                     │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                   REST API (Express.js)                      │
│              Handles HTTP requests and responses             │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                Fabric Network SDK (Node.js)                  │
│        Manages connections, wallets, and transactions        │
└──────────────────────────┬──────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        ▼                  ▼                  ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│  Natuni Peers │  │Privateuni Peer│  │ Interuni Peer │
│   (cit, cst)  │  │     (bus)     │  │    (arts)     │
└───────┬───────┘  └───────┬───────┘  └───────┬───────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           ▼
              ┌────────────────────────┐
              │   Orderer (Solo Mode)  │
              │  Orders Transactions   │
              └────────────────────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │   Blockchain Ledger    │
              │  (Immutable Storage)   │
              └────────────────────────┘
```

## Key Features

### Smart Contract Operations

The Student Management chaincode (located in `/chaincodes/studentmgt/studentmanagement.go`) provides these functions:

1. **CreateStudent** - Add a new student record
   - Checks for duplicate student IDs
   - Stores: ID, Name, Department, University, CGPA
   - Emits creation event for audit trail

2. **ReadStudent** - Retrieve student information by ID
   - Returns complete student record

3. **UpdateStudent** - Modify existing student data
   - Updates specified fields
   - Maintains data integrity

4. **DeleteStudent** - Remove a student record
   - Marks record for deletion
   - Maintains blockchain history

5. **GetRecordCount** - Get total number of student records
   - Utility function for statistics

### REST API Endpoints

The backend API (located in `/backend/app.js`) provides:

- `POST /students` - Create a new student
- `GET /students/:id` - Get student by ID
- `PUT /students/:id` - Update student information
- `DELETE /students/:id` - Delete a student record

### Web Interface

The frontend (`/backend/public/index.js`) provides a user-friendly dashboard where you can:
- View all student records in a table
- Add new students via a form
- Edit existing student information
- Delete student records
- Search and filter students

## Project Structure

```
HLF-University_Consortium/
│
├── chaincodes/
│   └── studentmgt/
│       └── studentmanagement.go          # Smart contract (Go)
│
├── backend/
│   ├── app.js                            # Express.js REST API
│   ├── connection.json                   # Network connection profile
│   ├── public/
│   │   ├── index.html                    # Frontend UI
│   │   └── index.js                      # Frontend JavaScript
│   └── wallet/                           # Identity credentials
│
├── wallet-project/
│   ├── wallet.js                         # Wallet management utilities
│   └── connection.json                   # Connection profile
│
├── config/
│   ├── configtx.yaml                     # Channel configuration
│   ├── orderer/orderer.yaml              # Orderer settings
│   ├── cit/core.yaml                     # CIT peer config
│   ├── cst/core.yaml                     # CST peer config
│   ├── bus/core.yaml                     # Business peer config
│   └── arts/core.yaml                    # Arts peer config
│
├── crypto-config/                        # Cryptographic materials
│   ├── ordererOrganizations/             # Orderer certificates
│   └── peerOrganizations/                # Peer certificates
│
├── explorer/
│   └── docker-compose.yaml               # Blockchain explorer
│
└── .devcontainer/
    └── docker-compose.yml                # Docker setup
```

## Security Features

### Authentication & Authorization

- **X.509 Certificates**: Each organization and user has digital certificates
- **MSP (Membership Service Provider)**: Manages identities and roles
- **Wallet System**: Secure storage of user credentials

### Data Integrity

- **Digital Signatures**: All transactions are cryptographically signed
- **Immutable Ledger**: Historical records cannot be altered
- **Consensus**: Multiple peers must agree before data is written

### Access Control

- **Organization-based**: Each university controls its own peers
- **Channel-based**: Only authorized organizations can join the channel
- **Identity Management**: Admin and user roles with different permissions

## How to Use

### Prerequisites

- Docker and Docker Compose
- Node.js and npm
- Go programming language

### Quick Start

1. **Start the Network**
   ```bash
   # Start all Docker containers
   docker-compose -f .devcontainer/docker-compose.yml up -d
   ```

2. **Deploy the Chaincode**
   ```bash
   # The chaincode should be packaged and installed on all peers
   # Then approved by each organization and committed to the channel
   ```

3. **Enroll Admin Users**
   ```bash
   cd wallet-project
   node wallet.js
   # Follow prompts to register admin users for each organization
   ```

4. **Start the Backend API**
   ```bash
   cd backend
   npm install
   node app.js
   ```

5. **Access the Web Interface**
   Open your browser to `http://localhost:3000`

### Using the Web Interface

1. **Add a Student**: Fill out the form with student details and click "Add Student"
2. **View Students**: All records are displayed in the table
3. **Edit a Student**: Click the "Edit" button next to any student record
4. **Delete a Student**: Click the "Delete" button (with confirmation)
5. **Search**: Use the search functionality to filter records

## Data Flow Example

Here's what happens when you add a new student:

1. **User Action**: You fill out the form and click "Add Student"
2. **Frontend**: JavaScript sends a POST request to the backend API
3. **Backend**: Express.js receives the request and validates the data
4. **SDK**: Fabric SDK creates a transaction proposal
5. **Endorsement**: The transaction is sent to endorsing peers
6. **Smart Contract**: The `CreateStudent` function executes on each peer
7. **Validation**: Peers check if the student ID already exists
8. **Consensus**: If valid, peers sign the transaction (endorsement)
9. **Ordering**: Endorsed transaction is sent to the orderer
10. **Block Creation**: Orderer packages transactions into a block
11. **Distribution**: Block is distributed to all peers
12. **Commitment**: Each peer validates and commits the block to its ledger
13. **Response**: Success message is sent back through the chain to the frontend
14. **Update**: The web interface refreshes to show the new student

## Monitoring

The project includes Hyperledger Explorer (`/explorer/docker-compose.yaml`) which provides:
- Real-time blockchain visualization
- Block and transaction browsing
- Network status monitoring
- Peer and orderer health checks

Access Explorer at `http://localhost:8080` (when running)

## Key Concepts Explained

### What is Hyperledger Fabric?

Hyperledger Fabric is a **permissioned blockchain** framework (unlike Bitcoin or Ethereum which are public). This means:
- Only authorized organizations can participate
- Better suited for business applications
- Higher transaction throughput
- More privacy control

### What is a Smart Contract (Chaincode)?

A smart contract is a program that runs on the blockchain. In this project, the Student Management chaincode:
- Defines the rules for managing student records
- Automatically executes when called
- Runs the same way on every peer (consistency)
- Cannot be changed once deployed (unless upgraded)

### What is a Peer?

A peer is a server that:
- Maintains a copy of the blockchain ledger
- Executes smart contracts
- Validates transactions
- Participates in consensus

### What is an Orderer?

The orderer:
- Receives endorsed transactions from peers
- Orders them chronologically
- Packages them into blocks
- Distributes blocks to all peers
- Does NOT execute smart contracts or maintain the ledger

### What is a Channel?

A channel is a private communication subnet between specific organizations. In this project:
- All 3 universities share the `natunichannel`
- Only members of this channel can see the student records
- Different channels could be created for different purposes

## Development Notes

### Current Configuration

- **Consensus**: Solo (single orderer, for development only)
- **State Database**: CouchDB (supports rich queries)
- **TLS**: Disabled (should be enabled for production)
- **Logging Level**: INFO

### Production Considerations

For a production deployment, you should:
1. Use **Raft** consensus instead of Solo (multiple orderers)
2. Enable **TLS** for all communications
3. Implement proper **backup and disaster recovery**
4. Add **input validation and sanitization**
5. Implement **proper authentication** (beyond basic admin users)
6. Add **rate limiting** to the API
7. Use **environment variables** for configuration
8. Implement **comprehensive logging and monitoring**
9. Add **automated testing** (unit, integration, and load tests)
10. Consider **data privacy regulations** (GDPR, FERPA for student records)

## Contributing Organizations

This consortium demonstrates collaboration between:
- **Natuni** (National University) - Founder organization
- **Privateuni** (Private University) - Partner institution
- **Interuni** (International University) - Partner institution

Each organization maintains its own peers and participates equally in the network governance.

## License

[Specify your license here]

## Contact

[Add contact information for project maintainers]

---

Built with Hyperledger Fabric - Enterprise-grade blockchain for business networks
