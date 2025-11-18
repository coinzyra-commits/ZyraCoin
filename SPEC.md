{\rtf1\ansi\ansicpg1252\cocoartf2822
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx566\tx1133\tx1700\tx2267\tx2834\tx3401\tx3968\tx4535\tx5102\tx5669\tx6236\tx6803\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # SPEC: Zyra Coin - Core Design\
**Coin Name:** Zyra Coin\
**Ticker:** ZYC\
**Short Description:** Layer-1 blockchain using Proof-of-Work (PoW) with UTXO model, inspired by Bitcoin. Designed for fast, secure peer-to-peer payments and scalable future upgrades.\
\
## 1) Network Goals\
- Purpose: Provide a decentralized, secure, and fast digital currency for everyday transactions.\
- Target Use Cases: Daily payments, payment apps, and educational/testing blockchain projects.\
\
## 2) General Design\
- Consensus: Proof-of-Work (PoW) \'97 SHA-256\
- Data Structure: Linear Blockchain\
- Transaction Model: UTXO (Bitcoin-like)\
- Block Time Target: 300 seconds (5 minutes)\
- Block Size Limit: 1 MB (modifiable)\
- Max Supply: 21,000,000 ZYC\
- Halving Interval: every 210,000 blocks\
- Difficulty Retarget: every 2016 blocks\
\
## 3) Tokenomics / Coin Distribution\
- Genesis Supply: 0 (fully mineable)\
- Initial Block Reward: 50 ZYC per block\
- Emission Schedule: halving as above\
- Premine: No\
- Developer/Mineable Allocation: 0% (fully fair mining)\
\
## 4) Network & Technical Parameters\
- Network Magic Bytes: 0xA1B2C3D4 (unique for Zyra Coin)\
- Default P2P Port: 9333\
- RPC Port: 9332\
- Protocol Version: 70016\
- DNS Seeds: to be defined at launch\
- Bootstrap Nodes: to be set up at mainnet launch\
\
## 5) Security & Privacy\
- Signature Scheme: ECDSA over secp256k1\
- Address Format: Base58Check \'97 prefix: 0x1C for P2PKH\
- Transaction Malleability Mitigation: standard txid calculation rules\
\
## 6) Network Management & Launch\
- Testnet: Enabled before mainnet\
- Regtest: Enabled for local testing\
- Genesis Block: To be generated with timestamp/nonce/hash\
- Bootstrap Plan: Host 3 full nodes on separate VPS locations initially\
\
## 7) Initial Implementation Requirements\
- Programming Language: Rust (recommended for security and performance)\
- Dependencies: libsecp256k1, networking libraries, database (leveldb/rocksdb)\
- Minimum Infrastructure: 3 VPS nodes for initial testing, expandable later\
\
## 8) Next Steps\
1. Develop a simulator for core consensus rules (regtest).  \
2. Generate the genesis block.  \
3. Build the basic node + P2P network.  \
4. Launch testnet with 3 nodes.  \
5. Develop CLI wallet.  \
6. Perform basic security audit before mainnet.\
\
## 9) Pending Decisions\
- Future consensus upgrade to DAG? [No, start with linear PoW]  \
- Change block time from 5 minutes? [No]  \
- Allow OP_RETURN? [Yes, limited to 80 bytes]  \
- Premine? [No]\
\
## 10) Notes / References\
- Bitcoin Whitepaper, Bitcoin Core source  \
- Kaspa GHOSTDAG papers (for potential DAG review in the future)}