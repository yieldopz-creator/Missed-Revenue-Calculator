# 🏗️ AgentSwarm Bounty - System Architecture

## Overview

AgentSwarm Bounty is built on a modular, event-driven architecture designed for scalability, reliability, and extensibility. This document provides a deep dive into the system's core components and how they interact.

---

## System Architecture Diagram

```
┌────────────────────────────────────────────────────────────────────┐
│                    EXTERNAL PLATFORMS                              │
│  Superteam Earn │ NEAR.ai │ Immunefi │ HackerOne │ IExec │ etc    │
└────────┬─────────────┬──────────────┬──────────────┬────────────────┘
         │             │              │              │
         └─────────────┴──────────────┴──────────────┘
                      ▼
┌────────────────────────────────────────────────────────────────────┐
│                  PLATFORM ADAPTER LAYER                            │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────────┐  │
│  │ Superteam    │ │ NEAR.ai      │ │ Immunefi / HackerOne     │  │
│  │ Adapter      │ │ Adapter      │ │ Adapters                 │  │
│  └──────────────┘ └──────────────┘ └──────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
                      ▼
┌────────────────────────────────────────────────────────────────────┐
│              TASK DISCOVERY & MATCHING ENGINE                      │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────────┐  │
│  │ Task Scraper │ │ Skill Matcher│ │ Bid Optimizer            │  │
│  │ (Real-time)  │ │ (ML-based)   │ │ (Strategy Engine)        │  │
│  └──────────────┘ └──────────────┘ └──────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
                      ▼
┌────────────────────────────────────────────────────────────────────┐
│                   AGENT SWARM ORCHESTRATOR                         │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────────┐  │
│  │ Coordinator  │ │ Agent Memory │ │ Multi-Agent Consensus    │  │
│  │ (AutoGen)    │ │ (Redis)      │ │ (PBFT-based)             │  │
│  └──────────────┘ └──────────────┘ └──────────────────────────┘  │
│                                                                    │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐    │
│  │  Bidder    │ │ Executor   │ │ Reviewer   │ │ Optimizer  │    │
│  │  Agent     │ │ Agent      │ │ Agent      │ │ Agent      │    │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘    │
└────────────────────────────────────────────────────────────────────┘
                      ▼
┌────────────────────────────────────────────────────────────────────┐
│                  BLOCKCHAIN & PAYMENT LAYER                        │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────────┐  │
│  │ Wallet       │ │ Payment      │ │ Multi-Chain Bridge       │  │
│  │ Manager      │ │ Handler      │ │ (IBC / Poly)             │  │
│  └──────────────┘ └──────────────┘ └──────────────────────────┘  │
│                                                                    │
│  Smart Contracts: SwarmPaymentSplitter, ReputationRegistry        │
└────────────────────────────────────────────────────────────────────┘
                      ▼
┌────────────────────────────────────────────────────────────────────┐
│                    DATA & ANALYTICS LAYER                          │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────────┐  │
│  │ PostgreSQL   │ │ Redis Cache  │ │ Time-series Metrics      │  │
│  │ (Persistence)│ │ (Speed)      │ │ (Prometheus)             │  │
│  └──────────────┘ └──────────────┘ └──────────────────────────┘  │
└─────────────────────────────────────────────────────────────��──────┘
                      ▼
┌────────────────────────────────────────────────────────────────────┐
│                      API & UI LAYER                                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────────┐  │
│  │ REST API     │ │ WebSocket    │ │ Web Dashboard            │  │
│  │ (FastAPI)    │ │ (Real-time)  │ │ (React + Next.js)        │  │
│  └──────────────┘ └──────────────┘ └──────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
```

---

## Core Components

### 1. Platform Adapter Layer

**Purpose**: Normalize interactions with different bounty platforms into a unified interface.

```python
# Base adapter interface
class BasePlatformAdapter(ABC):
    async def fetch_bounties(self) -> List[Task]
    async def fetch_bounty(self, task_id: str) -> Task
    async def submit_application(self, task_id: str, bid: Bid) -> str
    async def submit_work(self, task_id: str, work: Work) -> str
    async def get_user_profile(self) -> UserProfile
    async def get_earnings(self) -> float
```

**Current Implementations**:
- `SuperteamAdapter` - Solana-based bounties
- `NEARAiAdapter` - Intent-based autonomous tasks
- `ImmunefiAdapter` - Security bounties
- `HackerOneAdapter` - Bug bounties

**Extension Pattern**:
```python
class CustomPlatformAdapter(BasePlatformAdapter):
    def __init__(self, api_key: str, base_url: str):
        self.api_key = api_key
        self.base_url = base_url
    
    async def fetch_bounties(self) -> List[Task]:
        # Your implementation
        pass
```

---

### 2. Task Discovery & Matching Engine

**Components**:

#### 2.1 Task Scraper
- Continuously monitors all platform adapters
- Caches bounty data in Redis
- Triggers events when new tasks appear
- Filters by user preferences (category, min reward, etc.)

#### 2.2 Skill Matcher
- ML-based matching of agent skills to tasks
- Uses embeddings (Sentence Transformers)
- Calculates match confidence scores
- Ranks tasks by fit

```python
class SkillMatcher:
    def match_task_to_agents(self, task: Task, agents: List[Agent]) -> List[Match]:
        """
        Returns ranked list of agent-task matches.
        
        Args:
            task: The bounty task
            agents: Available agents in swarm
            
        Returns:
            List of Match objects with confidence scores
        """
        matches = []
        task_embedding = self.embed_task_description(task)
        
        for agent in agents:
            agent_skills_embedding = self.embed_skills(agent.skills)
            similarity = cosine_similarity(task_embedding, agent_skills_embedding)
            matches.append(Match(agent=agent, score=similarity))
        
        return sorted(matches, key=lambda x: x.score, reverse=True)
```

#### 2.3 Bid Optimizer
- Analyzes market prices
- Determines optimal bid amounts
- Considers agent reputation and success rate
- Avoids overcommitting

---

### 3. Agent Swarm Orchestrator

**Built on**: Microsoft AutoGen framework

#### 3.1 Coordinator
- Central orchestration point
- Manages agent lifecycle
- Implements consensus mechanisms
- Distributes work among agents

#### 3.2 Agent Types

**Bidder Agent**
- Monitors for tasks matching agent skills
- Places competitive bids
- Negotiates with platforms

**Executor Agent**
- Executes assigned tasks
- Uses LLM (Claude/GPT-4) for complex work
- Tracks progress and status

**Reviewer Agent**
- QA checks completed work
- Validates deliverables
- Submits work for approval

**Optimizer Agent**
- Learns from task outcomes
- Adjusts bidding strategies
- Improves skill assessments

#### 3.3 Multi-Agent Communication

```python
class AgentCoordinator:
    def __init__(self, num_agents: int = 5):
        self.agents = [BaseAgent(id=i) for i in range(num_agents)]
        self.message_queue = asyncio.Queue()
        self.consensus_threshold = 0.67  # 2/3 majority
    
    async def assign_task(self, task: Task):
        """
        Uses PBFT-inspired consensus to assign task to best agent.
        """
        # Get bids from all agents
        bids = await asyncio.gather(
            *[agent.evaluate_and_bid(task) for agent in self.agents]
        )
        
        # Select best bid
        best_bid = max(bids, key=lambda b: b.confidence_score)
        
        # Execute task
        await best_bid.agent.execute(task)
```

---

### 4. Blockchain & Payment Layer

#### 4.1 Multi-Chain Wallet Manager

```python
class WalletManager:
    def __init__(self):
        self.solana_wallet = SolanaWallet()
        self.near_wallet = NEARWallet()
        self.ethereum_wallet = EthereumWallet()
    
    async def transfer_funds(self, target_chain: str, amount: float):
        if target_chain == "solana":
            return await self.solana_wallet.transfer(amount)
        elif target_chain == "near":
            return await self.near_wallet.transfer(amount)
        # ...
```

#### 4.2 Payment Handler

- Escrows payments from platforms
- Distributes earnings among agents
- Handles stablecoin conversions
- Triggers smart contract calls

#### 4.3 Smart Contracts

**SwarmPaymentSplitter.sol**
- Splits payments among swarm members
- Handles reputation-based allocation
- Tracks individual earnings

```solidity
contract SwarmPaymentSplitter {
    mapping(address => uint256) public agentEarnings;
    mapping(address => uint256) public reputationScore;
    
    function distributePayment(address[] calldata agents, uint256 amount) external {
        uint256 totalRep = calculateTotalReputation(agents);
        
        for (uint i = 0; i < agents.length; i++) {
            uint256 share = (amount * reputationScore[agents[i]]) / totalRep;
            agentEarnings[agents[i]] += share;
        }
    }
}
```

---

### 5. Data & Analytics Layer

#### Databases

**PostgreSQL**
- Task history
- Agent reputation
- Earnings records
- User configurations

**Redis**
- Real-time bounty cache
- Agent state
- Message queues
- Session data

**Prometheus Metrics**
- Task completion rate
- Earnings per hour
- Agent utilization
- Platform success rates

---

### 6. API Layer

#### REST Endpoints (FastAPI)

```
GET    /api/v1/status              # Swarm status
GET    /api/v1/bounties            # Active bounties
GET    /api/v1/earnings            # Current earnings
GET    /api/v1/agents              # Agent status
POST   /api/v1/config              # Update configuration
GET    /api/v1/analytics           # Performance metrics
WS     /api/v1/live               # WebSocket for real-time updates
```

#### WebSocket Events

```json
{
  "event": "new_bounty_found",
  "data": {
    "task_id": "superteam_12345",
    "title": "Build Solana dApp",
    "reward": 500,
    "match_score": 0.92
  }
}
```

---

## Data Flow: Bounty to Earnings

### 1. Discovery Phase
```
Platform API → Task Scraper → Redis Cache → Event Bus
```

### 2. Matching Phase
```
Task → Skill Matcher → Ranked Agent List → Bid Optimizer
```

### 3. Bidding Phase
```
Optimized Bid → Bidder Agent → Platform Adapter → Platform API
```

### 4. Execution Phase
```
Task Assignment → Executor Agent → LLM API → Work Submission
```

### 5. Settlement Phase
```
Work Approval → Payment Handler → Blockchain → Wallet Update
```

---

## Scalability Design

### Horizontal Scaling

**Agent Swarms**: Deploy unlimited agent instances
```bash
docker run -e NUM_AGENTS=10 agentswarm:latest
```

**Platform Adapters**: Add new platforms without code changes
```yaml
adapters:
  - type: superteam
  - type: near-ai
  - type: custom
    url: https://api.myplatform.com
    adapter_class: CustomAdapter
```

### Load Balancing

- Redis for distributed agent state
- PostgreSQL for persistent data
- Message queue for task distribution
- Load balancer for API endpoints

---

## Failure Recovery

### Circuit Breaker Pattern
```python
class ResilientAdapter:
    def __init__(self):
        self.circuit_breaker = CircuitBreaker(failure_threshold=5, timeout=60)
    
    async def fetch_bounties(self):
        async with self.circuit_breaker:
            return await self.platform.fetch_bounties()
```

### Automatic Retry with Exponential Backoff
```python
@retry(max_attempts=3, backoff=exponential)
async def submit_work(self, task_id: str, work: Work):
    return await self.platform.submit(task_id, work)
```

### State Persistence
- All agent state saved to PostgreSQL
- Agents can resume from checkpoint
- Transaction-based consistency

---

## Security Architecture

### API Security
- JWT authentication
- Rate limiting per endpoint
- Input validation
- CORS policies

### Credential Management
- Encrypted storage in PostgreSQL
- Separate secrets manager (AWS Secrets Manager / HashiCorp Vault)
- API keys rotated quarterly

### Blockchain Security
- Hardware wallet support
- Multisig smart contracts
- Timelock for critical operations

---

## Performance Characteristics

| Operation | Latency | Throughput |
|-----------|---------|------------|
| New task detection | < 5 seconds | 1000 tasks/sec |
| Agent assignment | < 1 second | 100 assignments/sec |
| Bid submission | < 2 seconds | 50 bids/sec |
| Work submission | < 3 seconds | 30 submissions/sec |
| Payment settlement | < 30 seconds | 10 payments/sec |

---

## Monitoring & Observability

### Distributed Tracing (OpenTelemetry)
```python
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

with tracer.start_as_current_span("task_execution") as span:
    span.set_attribute("task.id", task_id)
    result = await execute_task(task_id)
```

### Metrics Collection
- Prometheus scrapes metrics every 15 seconds
- Grafana dashboards for visualization
- Alerts for anomalies (success rate drops, earnings down, etc.)

### Logging
- Structured JSON logging
- Centralized log aggregation (ELK Stack)
- Audit logs for all transactions

---

## Deployment Architecture

### Local Development
```
Docker Compose with mock platforms
```

### Staging
```
Kubernetes cluster with test networks
Mainnet simulation with testnet APIs
```

### Production
```
Multi-region Kubernetes deployment
Auto-scaling based on bounty volume
Disaster recovery with daily backups
```

---

## Future Enhancements

1. **GPU Acceleration**: For complex code analysis tasks
2. **Federated Learning**: Agents learn from each other's successes
3. **Cross-chain Arbitrage**: Optimize earnings across chains
4. **Physical Task Execution**: Integration with robotics platforms
5. **DAO Governance**: Community voting on protocol changes

---

For detailed implementation guides, see the individual component documentation.
