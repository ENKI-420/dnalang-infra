# 🧬 DNALang Tokenomics & Network Infrastructure

A complete blockchain-based tokenomics system with P2P networking for the DNALang ecosystem.

## 🚀 Quick Start

Deploy the complete DNALang ecosystem:

```bash
./deploy_dnalang_ecosystem.sh
```

This will start:
- **Local blockchain node** (Hardhat) on port 8545
- **P2P network infrastructure** on port 8765
- **Real-time monitoring dashboard** on port 8501
- **Smart contracts** deployed with full tokenomics

## 📊 System Components

### 1. Smart Contracts

#### DNALang Token (DNA)
- **Supply**: 1 billion max, 100 million initial
- **Features**: ERC-20 with staking, evolution rewards, network fees
- **Tokenomics**: 5% base APY, evolution multipliers up to 5x

#### Staking System
- **Lock periods**: Optional 7-day minimum for bonus rewards
- **Evolution rewards**: Higher levels = higher APY (up to 20%)
- **Dynamic rates**: Rewards adjust based on network participation

#### Governance
- **Proposal system**: Token-weighted voting
- **Quorum**: 4% of circulating supply required
- **Execution**: Automatic on-chain execution of passed proposals

#### Network Registry
- **Node staking**: 10,000 DNA minimum to run network node
- **Evolution tracking**: On-chain evolution level updates
- **Reputation system**: Performance-based node scoring

### 2. Network Infrastructure

#### P2P Protocol
- **WebSocket-based**: Real-time peer communication
- **Cryptographic signing**: RSA-2048 message authentication
- **Message types**: Handshake, evolution updates, consensus votes
- **Auto-discovery**: Bootstrap node connection system

#### Network Features
- **Evolution synchronization**: Cross-node organism state sharing
- **Consensus participation**: Decentralized decision making
- **Security**: Full message signing and verification
- **Resilience**: Automatic peer discovery and reconnection

### 3. Monitoring Dashboard

#### Real-time Metrics
- **Network health**: Node status, consensus health, uptime
- **Token economics**: Supply, staking, evolution rewards
- **Performance**: Transaction volume, network hashrate
- **Evolution tracking**: Species-level progression monitoring

#### WebSocket API
- Live data streams for external integrations
- Real-time alerts for critical events
- Historical data retention and analysis

## 🔧 Configuration

### Environment Variables
```bash
export NETWORK=localhost          # Blockchain network
export PORT=8765                 # P2P network port
export DASHBOARD_PORT=8501       # Streamlit dashboard port
export BLOCKCHAIN_PORT=8545      # Hardhat node port
```

### Custom Deployment
```bash
# Deploy to testnet
NETWORK=sepolia ./deploy_dnalang_ecosystem.sh

# Custom ports
PORT=9000 DASHBOARD_PORT=8502 ./deploy_dnalang_ecosystem.sh
```

## 🌐 Network Commands

### Start Individual Components
```bash
# Blockchain only
npm run start:node

# Network only
npm run start:network

# Deploy contracts only
npm run blockchain:deploy

# Dashboard only
cd dashboard && streamlit run network_monitor.py dashboard
```

### Management
```bash
# Stop ecosystem
./stop_dnalang_ecosystem.sh

# View status and logs
./view_logs.sh

# Health check
./deploy_dnalang_ecosystem.sh --status
```

## 💰 Token Economics

### Supply Distribution
- **Total Supply**: 1,000,000,000 DNA (1 billion)
- **Initial Supply**: 100,000,000 DNA (100 million)
- **Staking Pool**: Dynamic based on participation
- **Network Rewards**: Evolution-based distribution
- **Burn Mechanism**: 0.5% network fee burns

### Staking Rewards
| Evolution Level | Base APY | Max Multiplier | Locked Bonus |
|----------------|----------|----------------|--------------|
| 1-4            | 5%       | 1x             | +20%         |
| 5-9            | 5%       | 1.2x           | +20%         |
| 10-24          | 5%       | 1.5x           | +20%         |
| 25-49          | 5%       | 2x             | +20%         |
| 50-99          | 5%       | 3x             | +20%         |
| 100+           | 5%       | 5x             | +20%         |

### Evolution Incentives
- **Network participation**: Higher activity = faster evolution
- **Staking duration**: Longer stakes boost evolution speed  
- **Consensus voting**: Governance participation rewards
- **Node operation**: Running network nodes accelerates growth

## 🔗 API Integration

### Smart Contract Addresses
After deployment, contract addresses are saved in:
- `deploy/frontend-config.json` - Frontend integration config
- `deploy/deployment-*.json` - Full deployment receipt

### WebSocket Live Data
```javascript
const ws = new WebSocket('ws://localhost:8081');
ws.onmessage = (event) => {
    const data = JSON.parse(event.data);
    if (data.type === 'network_metrics') {
        // Handle network metrics
    } else if (data.type === 'token_metrics') {
        // Handle token economics data
    }
};
```

### Contract Interaction
```javascript
const { ethers } = require('ethers');
const config = require('./deploy/frontend-config.json');

const provider = new ethers.providers.JsonRpcProvider('http://localhost:8545');
const tokenContract = new ethers.Contract(
    config.contracts.token,
    config.abi.token,
    provider
);

// Get token balance
const balance = await tokenContract.balanceOf(address);
```

## 🛡️ Security Features

### Smart Contract Security
- **OpenZeppelin standards**: Audited base contracts
- **Reentrancy protection**: All external calls protected
- **Access controls**: Role-based permissions
- **Pausable operations**: Emergency stop functionality

### Network Security
- **Message signing**: All network messages cryptographically signed
- **Node authentication**: Stake-based node validation
- **Reputation system**: Bad actors automatically filtered
- **Rate limiting**: DDoS protection on all endpoints

## 📈 Monitoring & Analytics

### Key Metrics Tracked
- **Network Health**: Node count, uptime, consensus participation
- **Token Metrics**: Supply, circulation, staking ratios
- **Evolution Progress**: Species advancement, reward distribution
- **Performance**: Transaction throughput, latency, costs

### Dashboard Features
- **Real-time charts**: Live updating visualizations
- **Historical data**: Trend analysis and reporting
- **Alert system**: Automated notifications for issues
- **Export capability**: Data download for analysis

## 🔄 Upgrade Path

### Smart Contract Upgrades
The system supports upgradeable contracts for:
- Tokenomics parameter adjustments
- New evolution reward mechanisms  
- Enhanced governance features
- Network protocol improvements

### Network Evolution
- **Protocol versioning**: Backward-compatible updates
- **Feature flags**: Gradual rollout of new capabilities
- **Node migration**: Seamless transition between versions
- **State preservation**: Evolution progress maintained across upgrades

## 🤝 Contributing

### Development Setup
```bash
git clone <repository>
cd dnalang-tokenomics
npm install
pip3 install -r requirements.txt
```

### Testing
```bash
# Contract tests
npm test

# Network tests  
python3 -m pytest network/tests/

# Integration tests
npm run ci-test
```

## 📄 License

MIT License - See LICENSE file for details

---

**🧬 DNALang Tokenomics** - Evolving the future of decentralized bio-digital economics