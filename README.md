# MINT ENGINE

A full-stack NFT project.

This project includes:

- 🧠 Smart Contracts (Solidity + Hardhat)
- ⚙️ Backend API (Node.js)
- 🎨 Frontend (React v7)

## 📁 Project Structure

```
root/
│
├── backend/      → Node.js API & blockchain listener
├── frontend/     → React v7 dApp
├── contracts/    → Hardhat smart contracts
└── README.md
```


## 🛠 Tech Stack
Smart Contracts

- Solidity
- Hardhat
- OpenZeppelin
- Polygon Amoy Testnet

Backend

- Node.js (v22+ required)
- Express
- Ethers.js
- IPFS integration (optional)

Frontend

- React v7
- Ethers.js
- MetaMask integration

## 📦 Installation Guide

Clone the repository:

- git clone <your-repo-url>
- cd <project-folder>

### 🧱 Setup Contracts
- cd contracts
- npm install

Compile Contracts
- npx hardhat compile

Deploy to Amoy
- npx hardhat run scripts/deploy.js --network amoy

### ⚙️ Setup Backend
- cd backend
- npm install

Create .env file:

- PORT=3000
- RPC_URL=<amoy_rpc_url>
- PRIVATE_KEY=<deployer_private_key>
- CONTRACT_ADDRESS=<deployed_contract_address>

Start backend:

- node index.js

Backend runs on:

- http://localhost:3000


### 🎨 Setup Frontend
- cd frontend
- npm install


Start frontend:

- npm start


App runs on:

- http://localhost:5173  (or your configured port)
