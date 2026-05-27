# 📥 Installation Guide

## Prerequisites

Before installing AgentSwarm Bounty, ensure you have:

- **OS**: macOS, Linux, or Windows (WSL2)
- **Docker**: 20.10+ ([Install Docker](https://docs.docker.com/get-docker/))
- **Docker Compose**: 1.29+ (included with Docker Desktop)
- **Git**: 2.30+
- **Python**: 3.10+ (for local development)
- **Node.js**: 16+ (optional, for frontend development)
- **A wallet**: Solana, NEAR, or Ethereum address with some funds

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | 2 cores | 4+ cores |
| **RAM** | 4 GB | 8+ GB |
| **Disk** | 10 GB | 50+ GB |
| **Network** | 1 Mbps | 10+ Mbps |

---

## Installation Methods

### Method 1: Docker Compose (Recommended for Beginners)

#### Step 1: Clone Repository
```bash
git clone https://github.com/yieldopz-creator/agentswarm-bounty.git
cd agentswarm-bounty
```

#### Step 2: Copy Example Configuration
```bash
cp .env.example .env
cp examples/config.example.yaml config.yaml
```

#### Step 3: Configure Environment Variables

Edit `.env` with your settings:

```bash
# API Keys
OPENAI_API_KEY=sk-...
CLAUDE_API_KEY=sk-anthropic-...
REPLIT_API_KEY=...

# Wallet Configuration
SOLANA_RPC_URL=https://api.mainnet-beta.solana.com
SOLANA_PRIVATE_KEY=...
NEAR_ACCOUNT_ID=your-account.near
NEAR_PRIVATE_KEY=...
ETHEREUM_RPC_URL=https://eth-mainnet.g.alchemy.com/v2/...
ETHEREUM_PRIVATE_KEY=...

# Platform API Keys
SUPERTEAM_API_KEY=...
IMMUNEFI_API_KEY=...
HACKERONE_USERNAME=...
HACKERONE_API_TOKEN=...

# Database
DATABASE_URL=postgresql://user:password@postgres:5432/agentswarm
REDIS_URL=redis://redis:6379

# Logging
LOG_LEVEL=INFO
ENVIRONMENT=production
```

#### Step 4: Launch Services

```bash
# Start all services
docker-compose up -d

# Check service status
docker-compose ps

# View logs
docker-compose logs -f api
```

#### Step 5: Verify Installation

```bash
# Test API health
curl http://localhost:8000/api/v1/health

# Expected response
{
  "status": "healthy",
  "timestamp": "2024-05-27T10:30:00Z",
  "version": "1.0.0"
}
```

✅ **Installation complete!** Your swarm is now running.

---

### Method 2: Local Development Setup

#### Step 1: Clone Repository
```bash
git clone https://github.com/yieldopz-creator/agentswarm-bounty.git
cd agentswarm-bounty
```

#### Step 2: Create Python Virtual Environment

```bash
# Create venv
python3 -m venv venv

# Activate venv
source venv/bin/activate  # macOS/Linux
# or
.\venv\Scripts\activate  # Windows
```

#### Step 3: Install Dependencies

```bash
# Install Python packages
pip install -r requirements.txt

# Install development dependencies
pip install -r requirements-dev.txt
```

#### Step 4: Setup External Services

You'll need PostgreSQL and Redis running:

```bash
# Option A: Using Docker for just the databases
docker run -d --name postgres -e POSTGRES_PASSWORD=password -p 5432:5432 postgres:15
docker run -d --name redis -p 6379:6379 redis:7

# Option B: Using Homebrew (macOS)
brew install postgresql redis
brew services start postgresql
brew services start redis

# Option C: Using native installers (Windows)
# Download from https://www.postgresql.org/download/windows/
# Download from https://github.com/microsoftarchive/redis/releases
```

#### Step 5: Initialize Database

```bash
# Run migrations
alembic upgrade head

# Seed with example data (optional)
python scripts/seed_database.py
```

#### Step 6: Start Services

```bash
# Terminal 1: Start API server
python -m src.api.main

# Terminal 2: Start Celery worker
celery -A src.tasks worker --loglevel=info

# Terminal 3: Start agent coordinator
python -m src.agents.coordinator

# Terminal 4: Start frontend (optional)
cd frontend
npm install
npm run dev
```

✅ **Local development setup complete!**

---

### Method 3: Kubernetes Deployment (Advanced)

#### Step 1: Create Kubernetes Cluster

```bash
# Using minikube for local testing
minikube start --cpus=4 --memory=8192

# Or use a cloud provider
kubeadm init
```

#### Step 2: Create Namespace

```bash
kubectl create namespace agentswarm
kubectl config set-context --current --namespace=agentswarm
```

#### Step 3: Create Secrets

```bash
kubectl create secret generic agentswarm-secrets \
  --from-literal=openai-api-key=$OPENAI_API_KEY \
  --from-literal=solana-private-key=$SOLANA_PRIVATE_KEY \
  --from-literal=database-url=$DATABASE_URL
```

#### Step 4: Deploy Services

```bash
# Install Helm chart (recommended)
helm repo add agentswarm https://charts.agentswarm.dev
helm install agentswarm agentswarm/agentswarm \
  --namespace agentswarm \
  --values values.yaml

# Or manually deploy
kubectl apply -f k8s/postgres.yaml
kubectl apply -f k8s/redis.yaml
kubectl apply -f k8s/api-deployment.yaml
kubectl apply -f k8s/agent-deployment.yaml
```

#### Step 5: Verify Deployment

```bash
# Check pod status
kubectl get pods -n agentswarm

# Port forward to API
kubectl port-forward -n agentswarm svc/agentswarm-api 8000:8000

# Test
curl http://localhost:8000/api/v1/health
```

---

## Configuration

### config.yaml Reference

```yaml
# Core configuration
app:
  name: "AgentSwarm Bounty"
  version: "1.0.0"
  log_level: "INFO"
  environment: "production"

# Swarm configuration
swarm:
  name: "MyEarningSwarm"
  description: "My autonomous bounty hunting swarm"
  size: 5  # Number of agents
  max_concurrent_tasks: 10
  
  # Agent profiles
  agent_profiles:
    - id: "bidder_1"
      type: "bidder"
      skills: ["coding", "blockchain"]
      
    - id: "executor_1"
      type: "executor"
      skills: ["coding", "writing"]

# Wallet configuration
wallets:
  solana:
    enabled: true
    address: "your-solana-address"
    min_balance: 0.1  # SOL
    
  near:
    enabled: true
    account_id: "your-account.near"
    min_balance: 5  # NEAR
    
  ethereum:
    enabled: false
    address: "0x..."
    min_balance: 0.05  # ETH

# Platform integration
platforms:
  superteam:
    enabled: true
    api_key: "${SUPERTEAM_API_KEY}"
    min_reward: 100  # USD
    categories:
      - "development"
      - "design"
    timeout: 30  # seconds
    
  near_ai:
    enabled: true
    min_reward: 50
    timeout: 30
    
  immunefi:
    enabled: true
    min_reward: 1000
    categories:
      - "smart_contract"
    timeout: 60
    
  hackerone:
    enabled: false
    timeout: 45

# Agent behavior
agents:
  bidder:
    strategy: "aggressive"  # conservative | balanced | aggressive
    bid_multiplier: 0.95  # 95% of estimated market price
    max_concurrent_bids: 5
    bid_expiration: 3600  # seconds
    
  executor:
    max_concurrent_tasks: 3
    timeout_per_task: 86400  # seconds (24 hours)
    retry_failed_tasks: true
    max_retries: 3
    
  optimizer:
    learning_rate: 0.01
    update_interval: 3600  # seconds
    min_samples_for_optimization: 10

# Payment settings
payment:
  distribution_method: "reputation"  # equal | reputation | weighted
  dev_fee_percent: 2  # Goes to protocol development
  min_payout: 10  # USD
  payout_interval: 86400  # Daily payouts
  stablecoin: "USDC"  # Preferred settlement currency

# API settings
api:
  host: "0.0.0.0"
  port: 8000
  workers: 4
  cors_origins:
    - "http://localhost:3000"
    - "http://localhost:8000"

# Database
database:
  url: "${DATABASE_URL}"
  pool_size: 20
  echo: false  # Set to true for SQL logging

# Cache
cache:
  redis_url: "${REDIS_URL}"
  ttl: 3600  # seconds

# Monitoring
monitoring:
  enabled: true
  prometheus_port: 9090
  jaeger_endpoint: "http://jaeger:6831"
  log_level: "INFO"
```

---

## Post-Installation Setup

### 1. Fund Your Wallet

Transfer some funds to your configured wallet addresses:

```bash
# Check current balances
curl http://localhost:8000/api/v1/wallet/balances

# Recommended starting amounts
# Solana: 2 SOL (~$50)
# NEAR: 10 NEAR (~$50)
# Ethereum: 0.05 ETH (~$100)
```

### 2. Configure Platform API Keys

```bash
# Superteam Earn
# 1. Go to https://earn.superteam.fun/settings
# 2. Copy your API key
# 3. Add to .env file

# NEAR.ai
# 1. Go to https://near.ai/settings
# 2. Generate new API key
# 3. Add to .env file
```

### 3. Test the Configuration

```bash
# Run health check
curl http://localhost:8000/api/v1/health

# Check swarm status
curl http://localhost:8000/api/v1/status

# View available bounties
curl http://localhost:8000/api/v1/bounties?limit=10

# Check wallet balances
curl http://localhost:8000/api/v1/wallet/balances
```

### 4. Monitor Swarm Performance

Open the dashboard in your browser:

```
http://localhost:3000
```

You should see:
- ✅ Swarm health status
- ✅ Active agents
- ✅ Recent bounties
- ✅ Earnings timeline

---

## Troubleshooting

### Docker Issues

```bash
# Check if Docker is running
docker ps

# If not running, start Docker daemon
sudo systemctl start docker  # Linux
# or open Docker Desktop (macOS/Windows)

# Check Docker Compose version
docker-compose --version  # Should be 1.29+

# Rebuild all images
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

### Database Connection Issues

```bash
# Check if PostgreSQL is running
docker-compose ps postgres

# Reset database
docker-compose down postgres
docker volume rm agentswarm-bounty_postgres-data
docker-compose up -d postgres
alembic upgrade head
```

### API Not Starting

```bash
# Check logs
docker-compose logs api

# Common causes:
# 1. Database not initialized: alembic upgrade head
# 2. Missing .env file: cp .env.example .env
# 3. Invalid API keys: Check your credentials
# 4. Port already in use: Change port in docker-compose.yml
```

### Memory Issues

```bash
# If running out of memory
# Increase Docker resources:
# Docker Desktop -> Preferences -> Resources
# Set RAM to at least 8GB

# Or reduce agent count in config.yaml
swarm:
  size: 3  # Reduce from 5
```

---

## Upgrading

```bash
# Pull latest version
git pull origin main

# Rebuild Docker images
docker-compose down
docker-compose build

# Run migrations (if any)
alembic upgrade head

# Start updated services
docker-compose up -d

# Verify
docker-compose logs api | head -20
```

---

## Security Checklist

- [ ] Never commit `.env` file with real credentials
- [ ] Rotate API keys every 90 days
- [ ] Use different keys for development and production
- [ ] Enable 2FA on all platform accounts
- [ ] Regularly backup your wallet seed phrases
- [ ] Update Docker images weekly
- [ ] Monitor logs for suspicious activity
- [ ] Use VPN when accessing from public networks

---

## Next Steps

1. **Configure your agents**: See [configuration.md](configuration.md)
2. **Understand the architecture**: Read [architecture.md](architecture.md)
3. **Integrate platforms**: Check [integrations/](integrations/)
4. **Start earning**: Your swarm should begin finding bounties immediately!

---

Need help? See [troubleshooting.md](troubleshooting.md) or join our [Discord community](https://discord.gg/agentswarm).
