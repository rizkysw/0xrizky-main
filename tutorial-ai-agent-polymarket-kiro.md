# Tutorial: Membangun AI Agent untuk Trading Polymarket dengan Kiro AI

> **Panduan lengkap** membuat AI Agent yang mampu menganalisis dan melakukan trading di Polymarket (prediction market) menggunakan Kiro AI sebagai development environment.

---

## Daftar Isi

1. [Pendahuluan](#1-pendahuluan)
2. [Apa itu Polymarket?](#2-apa-itu-polymarket)
3. [Arsitektur AI Agent](#3-arsitektur-ai-agent)
4. [Persiapan Environment](#4-persiapan-environment)
5. [Setup Kiro AI Project](#5-setup-kiro-ai-project)
6. [Implementasi: Market Data Fetcher](#6-implementasi-market-data-fetcher)
7. [Implementasi: AI Analysis Engine](#7-implementasi-ai-analysis-engine)
8. [Implementasi: Trading Engine](#8-implementasi-trading-engine)
9. [Implementasi: Risk Management](#9-implementasi-risk-management)
10. [Implementasi: Main Agent Orchestrator](#10-implementasi-main-agent-orchestrator)
11. [Konfigurasi Kiro Steering & Specs](#11-konfigurasi-kiro-steering--specs)
12. [Testing & Deployment](#12-testing--deployment)
13. [Tips & Best Practices](#13-tips--best-practices)
14. [Resources](#14-resources)

---

## 1. Pendahuluan

### Mengapa AI Agent untuk Prediction Market?

Prediction market seperti Polymarket menawarkan peluang unik di mana:
- Harga mencerminkan probabilitas suatu event terjadi
- Mispricing sering terjadi karena bias kognitif manusia
- Volume dan likuiditas terus meningkat (Polymarket adalah prediction market terbesar di dunia)
- Data real-time tersedia melalui API publik

### Mengapa Kiro AI?

Kiro AI adalah IDE agentic dari AWS yang memungkinkan kita:
- Menggunakan **Specs** untuk mendefinisikan fitur secara terstruktur
- Memanfaatkan **Steering files** untuk menjaga konsistensi kode
- Membuat **Custom Agents** untuk task-task spesifik
- Iterasi cepat dengan AI-powered development

### Apa yang Akan Kita Bangun?

Sebuah AI Agent Python yang mampu:
1. Mengambil data market dari Polymarket API
2. Menganalisis probabilitas menggunakan AI/LLM
3. Menemukan peluang trading (mispricing)
4. Mengeksekusi trade secara otomatis
5. Mengelola risiko dan portfolio

---

## 2. Apa itu Polymarket?

### Overview

[Polymarket](https://polymarket.com) adalah platform prediction market terdesentralisasi yang berjalan di blockchain Polygon. User membeli dan menjual "shares" yang merepresentasikan outcome dari suatu event.

### Cara Kerja

```
Contoh Market: "Apakah Indonesia akan menang Piala AFF 2026?"

- Share YES: $0.35 (pasar memprediksi 35% kemungkinan)
- Share NO: $0.65 (pasar memprediksi 65% kemungkinan)

Jika event terjadi (YES):
  - Pemegang share YES mendapat $1.00 per share
  - Pemegang share NO mendapat $0.00

Jika event tidak terjadi (NO):
  - Pemegang share YES mendapat $0.00
  - Pemegang share NO mendapat $1.00
```

### Arsitektur Teknis Polymarket

- **CLOB (Central Limit Order Book)**: Order book tradisional untuk matching orders
- **Polygon Blockchain**: Settlement on-chain, non-custodial
- **EIP-712 Signatures**: Orders ditandatangani secara kriptografis
- **pUSD**: Collateral token untuk semua trading
- **CTF (Conditional Token Framework)**: Smart contract untuk outcome tokens

### API Endpoints Utama

| Endpoint | Fungsi | Auth Required |
|----------|--------|---------------|
| `GET /markets` | List semua markets | No |
| `GET /book` | Order book data | No |
| `GET /midpoint` | Harga midpoint | No |
| `POST /order` | Place order | Yes (L2) |
| `DELETE /order` | Cancel order | Yes (L2) |
| WebSocket | Real-time updates | Optional |

> Dokumentasi lengkap: [docs.polymarket.com](https://docs.polymarket.com)

---

## 3. Arsitektur AI Agent

### High-Level Architecture

```
+------------------------------------------------------------------+
|                        KIRO AI IDE                                 |
|  (Development, Steering, Specs, Custom Agents)                    |
+------------------------------------------------------------------+
         |                    |                    |
         v                    v                    v
+------------------+  +------------------+  +------------------+
|  Market Data     |  |  AI Analysis     |  |  Trading         |
|  Fetcher         |  |  Engine          |  |  Engine          |
|                  |  |                  |  |                  |
| - Polymarket API |  | - LLM Analysis   |  | - Order Creation |
| - WebSocket      |  | - News Sentiment |  | - Order Signing  |
| - Price History  |  | - Probability    |  | - Execution      |
+------------------+  +------------------+  +------------------+
         |                    |                    |
         v                    v                    v
+------------------------------------------------------------------+
|                    AGENT ORCHESTRATOR                              |
|  (Decision Making, Risk Management, Portfolio Tracking)           |
+------------------------------------------------------------------+
         |
         v
+------------------------------------------------------------------+
|                    POLYMARKET CLOB API                             |
|  (REST + WebSocket on Polygon)                                    |
+------------------------------------------------------------------+
```

### Komponen Utama

1. **Market Data Fetcher** - Mengambil dan memproses data market
2. **AI Analysis Engine** - Menganalisis probabilitas dengan LLM
3. **Trading Engine** - Mengeksekusi trades via Polymarket SDK
4. **Risk Manager** - Mengontrol exposure dan position sizing
5. **Agent Orchestrator** - Mengoordinasikan semua komponen

---

## 4. Persiapan Environment

### Prerequisites

- Python 3.10+
- Kiro AI (IDE atau CLI)
- Polygon wallet dengan private key
- Polymarket account dengan API credentials
- OpenAI API key (untuk AI analysis)

### Membuat Polymarket API Credentials

1. Buka [polymarket.com](https://polymarket.com) dan sign in
2. Buat deposit wallet (recommended untuk API users baru)
3. Generate API key dari account settings
4. Simpan credentials: `API_KEY`, `API_SECRET`, `API_PASSPHRASE`

### Project Structure

```
polymarket-ai-agent/
├── .kiro/
│   ├── steering/
│   │   └── trading-agent.md          # Steering rules
│   └── specs/
│       └── polymarket-agent.md       # Feature spec
├── src/
│   ├── __init__.py
│   ├── config.py                     # Configuration
│   ├── market_data.py                # Market data fetcher
│   ├── ai_analyzer.py               # AI analysis engine
│   ├── trading_engine.py            # Trading execution
│   ├── risk_manager.py              # Risk management
│   └── agent.py                     # Main orchestrator
├── tests/
│   ├── test_market_data.py
│   ├── test_analyzer.py
│   └── test_trading.py
├── .env.example
├── requirements.txt
├── pyproject.toml
└── README.md
```



---

## 5. Setup Kiro AI Project

### Step 1: Inisialisasi Project dengan Kiro

Buka Kiro AI dan buat project baru. Kiro akan membantu kita men-scaffold seluruh project.

**Prompt ke Kiro:**
```
Buatkan project Python untuk AI trading agent Polymarket dengan struktur:
- src/ untuk source code
- tests/ untuk testing
- .kiro/steering/ untuk development rules
- Gunakan pyproject.toml untuk package management
```

### Step 2: Buat Steering File

Buat file `.kiro/steering/trading-agent.md` untuk memberikan konteks kepada Kiro:

```markdown
# Polymarket Trading Agent - Development Guidelines

## Project Context
Ini adalah AI agent untuk trading di Polymarket prediction market.
Agent menggunakan Python SDK py-clob-client-v2 untuk berinteraksi dengan Polymarket CLOB API.

## Tech Stack
- Python 3.10+
- py-clob-client-v2 (Polymarket SDK)
- openai (untuk AI analysis)
- web3.py (untuk blockchain interactions)
- python-dotenv (environment variables)
- pydantic (data validation)

## Coding Standards
- Gunakan type hints di semua function
- Semua config dari environment variables
- Error handling yang komprehensif dengan custom exceptions
- Logging yang terstruktur (JSON format)
- Async/await untuk I/O operations
- Pydantic models untuk data validation

## Architecture Rules
- Setiap komponen harus loosely coupled
- Trading logic harus terpisah dari AI analysis
- Risk management harus bisa di-override
- Semua trades harus di-log untuk audit trail

## Safety Rules
- JANGAN pernah hardcode private keys
- Selalu gunakan position size limits
- Implementasi circuit breaker untuk kerugian beruntun
- Default ke paper trading (simulasi) untuk testing
```

### Step 3: Buat Spec File

Buat file `.kiro/specs/polymarket-agent.md`:

```markdown
# Spec: Polymarket AI Trading Agent

## Requirements

### Functional Requirements
1. Agent harus bisa fetch semua active markets dari Polymarket
2. Agent harus bisa menganalisis market menggunakan LLM
3. Agent harus bisa menghitung expected value dari setiap trade
4. Agent harus bisa place limit orders
5. Agent harus bisa cancel orders
6. Agent harus bisa track portfolio dan P&L

### Non-Functional Requirements
1. Latency: < 2 detik untuk market analysis
2. Uptime: Agent harus bisa berjalan 24/7
3. Safety: Maximum loss per trade = 2% portfolio
4. Logging: Semua decisions harus di-log

## Design

### Data Flow
1. Fetch markets -> Filter berdasarkan criteria -> AI Analysis
2. AI menghasilkan probability estimate -> Compare dengan market price
3. Jika edge > threshold -> Calculate position size -> Place order
4. Monitor order -> Track P&L -> Adjust positions

### Key Interfaces
- MarketDataFetcher: fetch_markets(), get_orderbook(), get_price_history()
- AIAnalyzer: analyze_market(), estimate_probability()
- TradingEngine: place_order(), cancel_order(), get_positions()
- RiskManager: calculate_position_size(), check_limits()

## Implementation Tasks
- [ ] Setup project structure dan dependencies
- [ ] Implement MarketDataFetcher
- [ ] Implement AIAnalyzer
- [ ] Implement TradingEngine
- [ ] Implement RiskManager
- [ ] Implement Agent Orchestrator
- [ ] Add comprehensive error handling
- [ ] Add logging dan monitoring
- [ ] Write tests
- [ ] Documentation
```

### Step 4: Setup Dependencies

**requirements.txt:**
```
py-clob-client-v2>=0.1.0
openai>=1.30.0
python-dotenv>=1.0.0
pydantic>=2.0.0
httpx>=0.27.0
websockets>=12.0
structlog>=24.0.0
```

**Prompt ke Kiro:**
```
Install dependencies dan setup virtual environment untuk project ini
```

### Step 5: Configuration File

Buat `.env.example`:
```env
# Polymarket API
POLYMARKET_API_KEY=your_api_key_here
POLYMARKET_API_SECRET=your_api_secret_here
POLYMARKET_API_PASSPHRASE=your_passphrase_here
POLYMARKET_PRIVATE_KEY=your_wallet_private_key_here

# OpenAI
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_MODEL=gpt-4o

# Trading Config
PAPER_TRADING=true
MAX_POSITION_SIZE_USD=100
MAX_PORTFOLIO_RISK_PCT=0.10
MIN_EDGE_THRESHOLD=0.05
MAX_MARKETS_TRACKED=20

# Chain Config  
CHAIN_ID=137
POLYGON_RPC_URL=https://polygon-rpc.com
```

---

## 6. Implementasi: Market Data Fetcher

### `src/config.py`

```python
"""Configuration management for the trading agent."""

from pydantic_settings import BaseSettings
from pydantic import Field


class Settings(BaseSettings):
    """Application settings loaded from environment variables."""

    # Polymarket
    polymarket_api_key: str = Field(..., env="POLYMARKET_API_KEY")
    polymarket_api_secret: str = Field(..., env="POLYMARKET_API_SECRET")
    polymarket_api_passphrase: str = Field(..., env="POLYMARKET_API_PASSPHRASE")
    polymarket_private_key: str = Field(..., env="POLYMARKET_PRIVATE_KEY")

    # OpenAI
    openai_api_key: str = Field(..., env="OPENAI_API_KEY")
    openai_model: str = Field(default="gpt-4o", env="OPENAI_MODEL")

    # Trading
    paper_trading: bool = Field(default=True, env="PAPER_TRADING")
    max_position_size_usd: float = Field(default=100.0, env="MAX_POSITION_SIZE_USD")
    max_portfolio_risk_pct: float = Field(default=0.10, env="MAX_PORTFOLIO_RISK_PCT")
    min_edge_threshold: float = Field(default=0.05, env="MIN_EDGE_THRESHOLD")
    max_markets_tracked: int = Field(default=20, env="MAX_MARKETS_TRACKED")

    # Chain
    chain_id: int = Field(default=137, env="CHAIN_ID")

    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"


settings = Settings()
```

### `src/market_data.py`

```python
"""Market data fetcher for Polymarket CLOB API."""

import httpx
import structlog
from dataclasses import dataclass
from typing import Optional

logger = structlog.get_logger()

# Polymarket API base URLs
GAMMA_API_URL = "https://gamma-api.polymarket.com"
CLOB_API_URL = "https://clob.polymarket.com"


@dataclass
class Market:
    """Represents a Polymarket market."""
    condition_id: str
    question: str
    description: str
    category: str
    end_date: str
    tokens: list[dict]
    active: bool
    volume: float
    liquidity: float
    outcomes: list[str]
    outcome_prices: list[float]


@dataclass
class OrderBook:
    """Represents an order book for a token."""
    token_id: str
    bids: list[dict]  # [{price, size}]
    asks: list[dict]  # [{price, size}]
    best_bid: float
    best_ask: float
    spread: float
    midpoint: float


class MarketDataFetcher:
    """Fetches and processes market data from Polymarket."""

    def __init__(self):
        self.client = httpx.AsyncClient(timeout=30.0)
        self.gamma_url = GAMMA_API_URL
        self.clob_url = CLOB_API_URL

    async def fetch_active_markets(
        self,
        limit: int = 100,
        category: Optional[str] = None,
        min_volume: float = 1000.0,
    ) -> list[Market]:
        """Fetch active markets from Polymarket Gamma API."""
        params = {
            "limit": limit,
            "active": True,
            "closed": False,
            "order": "volume",
            "ascending": False,
        }

        if category:
            params["tag_slug"] = category

        try:
            response = await self.client.get(
                f"{self.gamma_url}/markets", params=params
            )
            response.raise_for_status()
            raw_markets = response.json()

            markets = []
            for m in raw_markets:
                volume = float(m.get("volume", 0) or 0)
                if volume < min_volume:
                    continue

                # Parse outcome prices
                outcome_prices_str = m.get("outcomePrices", "[]")
                if isinstance(outcome_prices_str, str):
                    import json
                    outcome_prices = json.loads(outcome_prices_str)
                else:
                    outcome_prices = outcome_prices_str

                market = Market(
                    condition_id=m["conditionId"],
                    question=m.get("question", ""),
                    description=m.get("description", ""),
                    category=m.get("groupItemTitle", ""),
                    end_date=m.get("endDate", ""),
                    tokens=m.get("clobTokenIds", []),
                    active=m.get("active", False),
                    volume=volume,
                    liquidity=float(m.get("liquidity", 0) or 0),
                    outcomes=m.get("outcomes", []),
                    outcome_prices=[float(p) for p in outcome_prices],
                )
                markets.append(market)

            logger.info("fetched_markets", count=len(markets))
            return markets

        except httpx.HTTPError as e:
            logger.error("fetch_markets_failed", error=str(e))
            raise

    async def get_orderbook(self, token_id: str) -> OrderBook:
        """Get the order book for a specific token."""
        try:
            response = await self.client.get(
                f"{self.clob_url}/book", params={"token_id": token_id}
            )
            response.raise_for_status()
            data = response.json()

            bids = data.get("bids", [])
            asks = data.get("asks", [])

            best_bid = float(bids[0]["price"]) if bids else 0.0
            best_ask = float(asks[0]["price"]) if asks else 1.0
            spread = best_ask - best_bid
            midpoint = (best_bid + best_ask) / 2

            return OrderBook(
                token_id=token_id,
                bids=bids,
                asks=asks,
                best_bid=best_bid,
                best_ask=best_ask,
                spread=spread,
                midpoint=midpoint,
            )

        except httpx.HTTPError as e:
            logger.error("fetch_orderbook_failed", token_id=token_id, error=str(e))
            raise

    async def get_midpoint_price(self, token_id: str) -> float:
        """Get the midpoint price for a token."""
        try:
            response = await self.client.get(
                f"{self.clob_url}/midpoint", params={"token_id": token_id}
            )
            response.raise_for_status()
            data = response.json()
            return float(data.get("mid", 0.5))
        except httpx.HTTPError as e:
            logger.error("fetch_midpoint_failed", token_id=token_id, error=str(e))
            return 0.5

    async def get_price_history(
        self, token_id: str, interval: str = "1d", fidelity: int = 60
    ) -> list[dict]:
        """Get historical prices for a token."""
        try:
            response = await self.client.get(
                f"{self.clob_url}/prices-history",
                params={
                    "market": token_id,
                    "interval": interval,
                    "fidelity": fidelity,
                },
            )
            response.raise_for_status()
            return response.json().get("history", [])
        except httpx.HTTPError as e:
            logger.error("fetch_price_history_failed", error=str(e))
            return []

    async def close(self):
        """Close the HTTP client."""
        await self.client.aclose()
```



---

## 7. Implementasi: AI Analysis Engine

### `src/ai_analyzer.py`

```python
"""AI-powered market analysis engine using LLM."""

import json
import structlog
from openai import AsyncOpenAI
from pydantic import BaseModel
from typing import Optional

from .config import settings
from .market_data import Market, OrderBook

logger = structlog.get_logger()


class MarketAnalysis(BaseModel):
    """Result of AI market analysis."""
    market_id: str
    question: str
    ai_probability_yes: float  # AI's estimated probability (0-1)
    confidence: float  # How confident the AI is (0-1)
    reasoning: str
    key_factors: list[str]
    sentiment: str  # bullish, bearish, neutral
    recommended_action: str  # buy_yes, buy_no, hold, skip
    edge: float  # Difference between AI probability and market price


class AIAnalyzer:
    """Analyzes markets using LLM to estimate probabilities."""

    def __init__(self):
        self.client = AsyncOpenAI(api_key=settings.openai_api_key)
        self.model = settings.openai_model

    async def analyze_market(
        self,
        market: Market,
        orderbook: Optional[OrderBook] = None,
        additional_context: str = "",
    ) -> MarketAnalysis:
        """
        Analyze a market and estimate the true probability.
        
        The AI will consider:
        - The market question and description
        - Current market prices (crowd estimate)
        - Order book depth and liquidity
        - Any additional context provided
        """
        # Build the analysis prompt
        market_price_yes = market.outcome_prices[0] if market.outcome_prices else 0.5
        market_price_no = market.outcome_prices[1] if len(market.outcome_prices) > 1 else 1 - market_price_yes

        orderbook_info = ""
        if orderbook:
            orderbook_info = f"""
Order Book Info:
- Best Bid: ${orderbook.best_bid:.4f}
- Best Ask: ${orderbook.best_ask:.4f}
- Spread: ${orderbook.spread:.4f}
- Midpoint: ${orderbook.midpoint:.4f}
"""

        system_prompt = """You are an expert prediction market analyst. Your job is to 
estimate the TRUE probability of events occurring, independent of what the market 
currently prices.

You must be:
1. Calibrated - your 70% predictions should come true 70% of the time
2. Unbiased - don't anchor too heavily on current market price
3. Evidence-based - cite specific factors that inform your estimate
4. Honest about uncertainty - use confidence scores appropriately

Return your analysis as a JSON object with these fields:
- probability_yes: float (0.0 to 1.0) - your estimated probability
- confidence: float (0.0 to 1.0) - how confident you are in your estimate
- reasoning: string - brief explanation of your reasoning
- key_factors: list of strings - main factors influencing your estimate
- sentiment: string - "bullish", "bearish", or "neutral"
"""

        user_prompt = f"""Analyze this prediction market:

**Question:** {market.question}

**Description:** {market.description}

**Current Market Prices:**
- YES: ${market_price_yes:.4f} (market thinks {market_price_yes*100:.1f}% likely)
- NO: ${market_price_no:.4f}

**Market Stats:**
- Volume: ${market.volume:,.0f}
- Liquidity: ${market.liquidity:,.0f}
- End Date: {market.end_date}
- Category: {market.category}
{orderbook_info}
{f"Additional Context: {additional_context}" if additional_context else ""}

Provide your probability estimate and analysis as JSON.
"""

        try:
            response = await self.client.chat.completions.create(
                model=self.model,
                messages=[
                    {"role": "system", "content": system_prompt},
                    {"role": "user", "content": user_prompt},
                ],
                response_format={"type": "json_object"},
                temperature=0.3,
                max_tokens=1000,
            )

            result = json.loads(response.choices[0].message.content)

            ai_prob = float(result.get("probability_yes", 0.5))
            edge = ai_prob - market_price_yes

            # Determine recommended action
            if abs(edge) < settings.min_edge_threshold:
                action = "skip"
            elif edge > 0:
                action = "buy_yes"
            else:
                action = "buy_no"

            analysis = MarketAnalysis(
                market_id=market.condition_id,
                question=market.question,
                ai_probability_yes=ai_prob,
                confidence=float(result.get("confidence", 0.5)),
                reasoning=result.get("reasoning", ""),
                key_factors=result.get("key_factors", []),
                sentiment=result.get("sentiment", "neutral"),
                recommended_action=action,
                edge=edge,
            )

            logger.info(
                "market_analyzed",
                market_id=market.condition_id,
                question=market.question[:50],
                ai_prob=ai_prob,
                market_price=market_price_yes,
                edge=edge,
                action=action,
            )

            return analysis

        except Exception as e:
            logger.error(
                "analysis_failed",
                market_id=market.condition_id,
                error=str(e),
            )
            # Return neutral analysis on failure
            return MarketAnalysis(
                market_id=market.condition_id,
                question=market.question,
                ai_probability_yes=market_price_yes,
                confidence=0.0,
                reasoning=f"Analysis failed: {str(e)}",
                key_factors=[],
                sentiment="neutral",
                recommended_action="skip",
                edge=0.0,
            )

    async def batch_analyze(
        self, markets: list[Market], max_concurrent: int = 5
    ) -> list[MarketAnalysis]:
        """Analyze multiple markets concurrently."""
        import asyncio

        semaphore = asyncio.Semaphore(max_concurrent)

        async def analyze_with_limit(market: Market) -> MarketAnalysis:
            async with semaphore:
                return await self.analyze_market(market)

        tasks = [analyze_with_limit(m) for m in markets]
        results = await asyncio.gather(*tasks, return_exceptions=True)

        analyses = []
        for result in results:
            if isinstance(result, MarketAnalysis):
                analyses.append(result)
            else:
                logger.error("batch_analysis_error", error=str(result))

        return analyses
```

---

## 8. Implementasi: Trading Engine

### `src/trading_engine.py`

```python
"""Trading engine for executing trades on Polymarket."""

import structlog
from dataclasses import dataclass
from enum import Enum
from typing import Optional

from .config import settings

logger = structlog.get_logger()


class OrderSide(str, Enum):
    BUY = "BUY"
    SELL = "SELL"


class OrderType(str, Enum):
    LIMIT = "LMT"
    MARKET = "MKT"


@dataclass
class OrderRequest:
    """Request to place an order."""
    token_id: str
    side: OrderSide
    price: float
    size: float
    order_type: OrderType = OrderType.LIMIT


@dataclass
class OrderResult:
    """Result of an order placement."""
    order_id: str
    success: bool
    status: str
    message: str
    token_id: str
    side: str
    price: float
    size: float


@dataclass
class Position:
    """Current position in a market."""
    token_id: str
    market_question: str
    side: str
    size: float
    avg_price: float
    current_price: float
    unrealized_pnl: float


class TradingEngine:
    """Executes trades on Polymarket via the CLOB SDK."""

    def __init__(self):
        self.paper_trading = settings.paper_trading
        self._client = None
        self._paper_orders: list[OrderResult] = []
        self._paper_positions: dict[str, Position] = {}

        if not self.paper_trading:
            self._init_live_client()

    def _init_live_client(self):
        """Initialize the live Polymarket CLOB client."""
        try:
            from py_clob_client.client import ClobClient
            from py_clob_client.clob_types import ApiCreds

            api_creds = ApiCreds(
                api_key=settings.polymarket_api_key,
                api_secret=settings.polymarket_api_secret,
                api_passphrase=settings.polymarket_api_passphrase,
            )

            self._client = ClobClient(
                host="https://clob.polymarket.com",
                chain_id=settings.chain_id,
                key=settings.polymarket_private_key,
                creds=api_creds,
            )
            logger.info("live_client_initialized")

        except ImportError:
            logger.error(
                "py_clob_client_not_installed",
                message="Install with: pip install py-clob-client-v2",
            )
            raise
        except Exception as e:
            logger.error("client_init_failed", error=str(e))
            raise

    async def place_order(self, order: OrderRequest) -> OrderResult:
        """Place an order (paper or live)."""
        logger.info(
            "placing_order",
            token_id=order.token_id,
            side=order.side.value,
            price=order.price,
            size=order.size,
            paper=self.paper_trading,
        )

        if self.paper_trading:
            return await self._paper_place_order(order)
        else:
            return await self._live_place_order(order)

    async def _paper_place_order(self, order: OrderRequest) -> OrderResult:
        """Simulate order placement for paper trading."""
        import uuid

        order_id = str(uuid.uuid4())[:8]

        result = OrderResult(
            order_id=order_id,
            success=True,
            status="FILLED",  # Paper orders fill immediately
            message="Paper trade executed",
            token_id=order.token_id,
            side=order.side.value,
            price=order.price,
            size=order.size,
        )

        self._paper_orders.append(result)

        # Update paper position
        if order.token_id in self._paper_positions:
            pos = self._paper_positions[order.token_id]
            if order.side == OrderSide.BUY:
                total_cost = (pos.avg_price * pos.size) + (order.price * order.size)
                pos.size += order.size
                pos.avg_price = total_cost / pos.size if pos.size > 0 else 0
            else:
                pos.size -= order.size
        else:
            self._paper_positions[order.token_id] = Position(
                token_id=order.token_id,
                market_question="",
                side=order.side.value,
                size=order.size,
                avg_price=order.price,
                current_price=order.price,
                unrealized_pnl=0.0,
            )

        logger.info("paper_order_filled", order_id=order_id)
        return result

    async def _live_place_order(self, order: OrderRequest) -> OrderResult:
        """Place a live order on Polymarket."""
        try:
            from py_clob_client.order_builder.constants import BUY, SELL

            side = BUY if order.side == OrderSide.BUY else SELL

            # Build the order using SDK
            signed_order = self._client.create_and_sign_order(
                {
                    "tokenID": order.token_id,
                    "price": order.price,
                    "size": order.size,
                    "side": side,
                }
            )

            # Post the order
            response = self._client.post_order(signed_order)

            order_id = response.get("orderID", "unknown")
            success = response.get("success", False)
            status = response.get("status", "UNKNOWN")

            result = OrderResult(
                order_id=order_id,
                success=success,
                status=status,
                message=response.get("errorMsg", "Order placed"),
                token_id=order.token_id,
                side=order.side.value,
                price=order.price,
                size=order.size,
            )

            logger.info(
                "live_order_placed",
                order_id=order_id,
                success=success,
                status=status,
            )
            return result

        except Exception as e:
            logger.error("live_order_failed", error=str(e))
            return OrderResult(
                order_id="",
                success=False,
                status="ERROR",
                message=str(e),
                token_id=order.token_id,
                side=order.side.value,
                price=order.price,
                size=order.size,
            )

    async def cancel_order(self, order_id: str) -> bool:
        """Cancel an open order."""
        if self.paper_trading:
            logger.info("paper_order_cancelled", order_id=order_id)
            return True

        try:
            response = self._client.cancel(order_id)
            success = response.get("canceled", []) != []
            logger.info("order_cancelled", order_id=order_id, success=success)
            return success
        except Exception as e:
            logger.error("cancel_failed", order_id=order_id, error=str(e))
            return False

    async def get_positions(self) -> list[Position]:
        """Get current positions."""
        if self.paper_trading:
            return list(self._paper_positions.values())

        # For live trading, query the API
        # This would use the Gamma API to fetch positions
        return []

    async def get_balance(self) -> float:
        """Get available pUSD balance."""
        if self.paper_trading:
            # Start with simulated $1000
            spent = sum(
                o.price * o.size
                for o in self._paper_orders
                if o.side == "BUY" and o.success
            )
            earned = sum(
                o.price * o.size
                for o in self._paper_orders
                if o.side == "SELL" and o.success
            )
            return 1000.0 - spent + earned

        # For live, query balance from chain
        return 0.0
```



---

## 9. Implementasi: Risk Management

### `src/risk_manager.py`

```python
"""Risk management module for the trading agent."""

import structlog
from dataclasses import dataclass, field
from datetime import datetime, timedelta
from typing import Optional

from .config import settings
from .ai_analyzer import MarketAnalysis
from .trading_engine import Position

logger = structlog.get_logger()


@dataclass
class RiskMetrics:
    """Current risk metrics for the portfolio."""
    total_portfolio_value: float
    total_positions: int
    total_exposure: float
    max_single_position_pct: float
    win_rate: float
    total_pnl: float
    sharpe_ratio: Optional[float] = None
    max_drawdown: float = 0.0


@dataclass
class TradeDecision:
    """Decision from risk manager about whether to trade."""
    approved: bool
    position_size_usd: float
    reason: str
    risk_score: float  # 0 = no risk, 1 = max risk


@dataclass
class TradeRecord:
    """Record of a completed trade for tracking."""
    timestamp: datetime
    market_id: str
    side: str
    price: float
    size: float
    pnl: Optional[float] = None


class RiskManager:
    """Manages trading risk and position sizing."""

    def __init__(self):
        self.max_position_size = settings.max_position_size_usd
        self.max_portfolio_risk = settings.max_portfolio_risk_pct
        self.min_edge = settings.min_edge_threshold
        self.trade_history: list[TradeRecord] = []
        self.consecutive_losses: int = 0
        self.circuit_breaker_active: bool = False
        self.daily_loss: float = 0.0
        self.daily_loss_limit: float = 50.0  # Max $50 loss per day
        self._last_reset: datetime = datetime.now()

    def evaluate_trade(
        self,
        analysis: MarketAnalysis,
        current_positions: list[Position],
        available_balance: float,
    ) -> TradeDecision:
        """
        Evaluate whether a trade should be taken based on risk parameters.
        
        Checks:
        1. Circuit breaker status
        2. Daily loss limit
        3. Position concentration
        4. Edge threshold
        5. Confidence threshold
        6. Available balance
        """
        # Reset daily counters if new day
        self._check_daily_reset()

        # Check circuit breaker
        if self.circuit_breaker_active:
            return TradeDecision(
                approved=False,
                position_size_usd=0.0,
                reason="Circuit breaker active - too many consecutive losses",
                risk_score=1.0,
            )

        # Check daily loss limit
        if self.daily_loss >= self.daily_loss_limit:
            return TradeDecision(
                approved=False,
                position_size_usd=0.0,
                reason=f"Daily loss limit reached (${self.daily_loss:.2f}/${self.daily_loss_limit:.2f})",
                risk_score=0.9,
            )

        # Check edge threshold
        if abs(analysis.edge) < self.min_edge:
            return TradeDecision(
                approved=False,
                position_size_usd=0.0,
                reason=f"Edge too small ({analysis.edge:.3f} < {self.min_edge})",
                risk_score=0.2,
            )

        # Check confidence
        if analysis.confidence < 0.3:
            return TradeDecision(
                approved=False,
                position_size_usd=0.0,
                reason=f"Confidence too low ({analysis.confidence:.2f})",
                risk_score=0.3,
            )

        # Check position concentration
        total_exposure = sum(p.size * p.current_price for p in current_positions)
        portfolio_value = available_balance + total_exposure

        if portfolio_value <= 0:
            return TradeDecision(
                approved=False,
                position_size_usd=0.0,
                reason="No available portfolio value",
                risk_score=1.0,
            )

        # Calculate position size using Kelly Criterion (fractional)
        position_size = self._kelly_position_size(
            probability=analysis.ai_probability_yes,
            market_price=analysis.ai_probability_yes - analysis.edge,
            confidence=analysis.confidence,
            portfolio_value=portfolio_value,
        )

        # Apply maximum limits
        position_size = min(position_size, self.max_position_size)
        position_size = min(position_size, available_balance * 0.25)  # Max 25% of balance per trade
        position_size = min(position_size, portfolio_value * self.max_portfolio_risk)

        if position_size < 1.0:  # Minimum $1 trade
            return TradeDecision(
                approved=False,
                position_size_usd=0.0,
                reason="Calculated position size too small",
                risk_score=0.4,
            )

        # Calculate risk score
        risk_score = self._calculate_risk_score(
            position_size=position_size,
            portfolio_value=portfolio_value,
            confidence=analysis.confidence,
            edge=analysis.edge,
        )

        return TradeDecision(
            approved=True,
            position_size_usd=round(position_size, 2),
            reason=f"Trade approved: edge={analysis.edge:.3f}, confidence={analysis.confidence:.2f}",
            risk_score=risk_score,
        )

    def _kelly_position_size(
        self,
        probability: float,
        market_price: float,
        confidence: float,
        portfolio_value: float,
    ) -> float:
        """
        Calculate position size using fractional Kelly Criterion.
        
        Kelly fraction = (p * b - q) / b
        Where:
        - p = probability of winning
        - q = probability of losing (1 - p)
        - b = odds (payout ratio)
        
        We use 1/4 Kelly for safety.
        """
        if market_price <= 0 or market_price >= 1:
            return 0.0

        # Calculate implied odds
        b = (1.0 / market_price) - 1.0  # Odds
        p = probability
        q = 1.0 - p

        # Kelly fraction
        kelly = (p * b - q) / b if b > 0 else 0.0

        # Use fractional Kelly (1/4) adjusted by confidence
        fraction = 0.25 * confidence
        position_pct = max(0.0, kelly * fraction)

        return portfolio_value * position_pct

    def _calculate_risk_score(
        self,
        position_size: float,
        portfolio_value: float,
        confidence: float,
        edge: float,
    ) -> float:
        """Calculate a risk score from 0 (safe) to 1 (risky)."""
        # Size risk: larger positions = more risk
        size_risk = position_size / portfolio_value

        # Confidence risk: lower confidence = more risk
        confidence_risk = 1.0 - confidence

        # Edge risk: smaller edge = more risk
        edge_risk = 1.0 - min(abs(edge) / 0.20, 1.0)

        # Weighted combination
        risk_score = (size_risk * 0.4) + (confidence_risk * 0.3) + (edge_risk * 0.3)
        return min(1.0, max(0.0, risk_score))

    def record_trade_result(self, record: TradeRecord):
        """Record a trade result and update risk metrics."""
        self.trade_history.append(record)

        if record.pnl is not None and record.pnl < 0:
            self.consecutive_losses += 1
            self.daily_loss += abs(record.pnl)

            # Activate circuit breaker after 5 consecutive losses
            if self.consecutive_losses >= 5:
                self.circuit_breaker_active = True
                logger.warning(
                    "circuit_breaker_activated",
                    consecutive_losses=self.consecutive_losses,
                )
        else:
            self.consecutive_losses = 0

    def get_metrics(self, positions: list[Position], balance: float) -> RiskMetrics:
        """Calculate current risk metrics."""
        total_exposure = sum(p.size * p.current_price for p in positions)
        portfolio_value = balance + total_exposure

        # Win rate
        completed_trades = [t for t in self.trade_history if t.pnl is not None]
        wins = sum(1 for t in completed_trades if t.pnl > 0)
        win_rate = wins / len(completed_trades) if completed_trades else 0.0

        # Total PnL
        total_pnl = sum(t.pnl for t in completed_trades if t.pnl is not None)

        # Max single position
        max_pos_pct = 0.0
        if portfolio_value > 0:
            for p in positions:
                pos_pct = (p.size * p.current_price) / portfolio_value
                max_pos_pct = max(max_pos_pct, pos_pct)

        return RiskMetrics(
            total_portfolio_value=portfolio_value,
            total_positions=len(positions),
            total_exposure=total_exposure,
            max_single_position_pct=max_pos_pct,
            win_rate=win_rate,
            total_pnl=total_pnl,
        )

    def _check_daily_reset(self):
        """Reset daily counters if a new day has started."""
        now = datetime.now()
        if now.date() > self._last_reset.date():
            self.daily_loss = 0.0
            self.circuit_breaker_active = False
            self.consecutive_losses = 0
            self._last_reset = now
            logger.info("daily_risk_counters_reset")

    def reset_circuit_breaker(self):
        """Manually reset the circuit breaker."""
        self.circuit_breaker_active = False
        self.consecutive_losses = 0
        logger.info("circuit_breaker_manually_reset")
```



---

## 10. Implementasi: Main Agent Orchestrator

### `src/agent.py`

```python
"""Main AI Agent orchestrator that coordinates all components."""

import asyncio
import structlog
from datetime import datetime
from typing import Optional

from .config import settings
from .market_data import MarketDataFetcher, Market
from .ai_analyzer import AIAnalyzer, MarketAnalysis
from .trading_engine import TradingEngine, OrderRequest, OrderSide
from .risk_manager import RiskManager, TradeDecision, TradeRecord

logger = structlog.get_logger()


class PolymarketAgent:
    """
    Main AI Agent for Polymarket trading.
    
    This agent:
    1. Fetches active markets
    2. Filters markets based on criteria
    3. Analyzes each market using AI
    4. Makes trading decisions based on risk management
    5. Executes trades
    6. Monitors positions
    """

    def __init__(self):
        self.market_data = MarketDataFetcher()
        self.analyzer = AIAnalyzer()
        self.trading = TradingEngine()
        self.risk_manager = RiskManager()
        self.running = False
        self._cycle_count = 0

    async def run(self, interval_seconds: int = 300):
        """
        Run the agent in a continuous loop.
        
        Args:
            interval_seconds: Time between analysis cycles (default 5 minutes)
        """
        self.running = True
        logger.info(
            "agent_started",
            paper_trading=settings.paper_trading,
            interval=interval_seconds,
        )

        print(f"""
{'='*60}
  POLYMARKET AI TRADING AGENT
{'='*60}
  Mode: {'PAPER TRADING (Simulasi)' if settings.paper_trading else 'LIVE TRADING'}
  Min Edge: {settings.min_edge_threshold*100:.1f}%
  Max Position: ${settings.max_position_size_usd}
  Analysis Interval: {interval_seconds}s
{'='*60}
        """)

        try:
            while self.running:
                await self._run_cycle()
                self._cycle_count += 1

                logger.info(
                    "cycle_complete",
                    cycle=self._cycle_count,
                    next_run=f"{interval_seconds}s",
                )

                await asyncio.sleep(interval_seconds)

        except KeyboardInterrupt:
            logger.info("agent_stopped_by_user")
        except Exception as e:
            logger.error("agent_error", error=str(e))
            raise
        finally:
            await self.shutdown()

    async def run_once(self):
        """Run a single analysis cycle (useful for testing)."""
        logger.info("running_single_cycle")
        await self._run_cycle()

    async def _run_cycle(self):
        """Execute one complete analysis and trading cycle."""
        cycle_start = datetime.now()
        logger.info("cycle_started", cycle=self._cycle_count + 1)

        # Step 1: Fetch markets
        markets = await self._fetch_and_filter_markets()
        if not markets:
            logger.info("no_markets_found")
            return

        print(f"\n[Cycle {self._cycle_count + 1}] Found {len(markets)} markets to analyze")

        # Step 2: Analyze markets
        analyses = await self._analyze_markets(markets)
        if not analyses:
            logger.info("no_analyses_completed")
            return

        # Step 3: Find opportunities
        opportunities = self._find_opportunities(analyses)
        print(f"  Found {len(opportunities)} potential opportunities")

        # Step 4: Execute trades
        for analysis in opportunities:
            await self._execute_trade(analysis)

        # Step 5: Report status
        await self._report_status()

        elapsed = (datetime.now() - cycle_start).total_seconds()
        logger.info("cycle_finished", elapsed_seconds=elapsed)

    async def _fetch_and_filter_markets(self) -> list[Market]:
        """Fetch and filter markets based on criteria."""
        markets = await self.market_data.fetch_active_markets(
            limit=settings.max_markets_tracked,
            min_volume=5000.0,  # Minimum $5k volume
        )

        # Filter: only markets with reasonable liquidity and not too close to expiry
        filtered = []
        for market in markets:
            # Skip markets with no price data
            if not market.outcome_prices:
                continue

            # Skip markets priced very close to 0 or 1 (already decided)
            yes_price = market.outcome_prices[0]
            if yes_price < 0.05 or yes_price > 0.95:
                continue

            # Skip very low liquidity
            if market.liquidity < 1000:
                continue

            filtered.append(market)

        return filtered[:settings.max_markets_tracked]

    async def _analyze_markets(self, markets: list[Market]) -> list[MarketAnalysis]:
        """Analyze all markets using AI."""
        analyses = await self.analyzer.batch_analyze(
            markets, max_concurrent=3
        )
        return analyses

    def _find_opportunities(self, analyses: list[MarketAnalysis]) -> list[MarketAnalysis]:
        """Find markets with significant edge."""
        opportunities = []

        for analysis in analyses:
            if analysis.recommended_action in ("buy_yes", "buy_no"):
                if abs(analysis.edge) >= settings.min_edge_threshold:
                    if analysis.confidence >= 0.4:
                        opportunities.append(analysis)

        # Sort by edge * confidence (expected alpha)
        opportunities.sort(
            key=lambda a: abs(a.edge) * a.confidence, reverse=True
        )

        return opportunities[:5]  # Max 5 trades per cycle

    async def _execute_trade(self, analysis: MarketAnalysis):
        """Evaluate risk and execute a trade if approved."""
        # Get current state
        positions = await self.trading.get_positions()
        balance = await self.trading.get_balance()

        # Risk check
        decision: TradeDecision = self.risk_manager.evaluate_trade(
            analysis=analysis,
            current_positions=positions,
            available_balance=balance,
        )

        if not decision.approved:
            logger.info(
                "trade_rejected",
                market_id=analysis.market_id,
                reason=decision.reason,
            )
            print(f"  SKIP: {analysis.question[:50]}... ({decision.reason})")
            return

        # Determine trade parameters
        # For buy_yes: buy the YES token
        # For buy_no: buy the NO token (or sell YES if we have a position)
        market_price = analysis.ai_probability_yes - analysis.edge
        
        if analysis.recommended_action == "buy_yes":
            price = min(market_price + 0.01, 0.99)  # Bid slightly above market
            side = OrderSide.BUY
            token_index = 0  # YES token
        else:
            price = min((1 - market_price) + 0.01, 0.99)
            side = OrderSide.BUY
            token_index = 1  # NO token

        # Calculate shares from USD amount
        shares = decision.position_size_usd / price

        order = OrderRequest(
            token_id=analysis.market_id,  # In practice, use the actual token_id
            side=side,
            price=round(price, 4),
            size=round(shares, 2),
        )

        # Execute
        result = await self.trading.place_order(order)

        if result.success:
            print(
                f"  TRADE: {analysis.recommended_action.upper()} "
                f"'{analysis.question[:40]}...' "
                f"@ ${price:.3f} x {shares:.1f} shares "
                f"(${decision.position_size_usd:.2f})"
            )
            print(
                f"         Edge: {analysis.edge:+.1%} | "
                f"Confidence: {analysis.confidence:.0%} | "
                f"Risk: {decision.risk_score:.2f}"
            )

            # Record trade
            self.risk_manager.record_trade_result(
                TradeRecord(
                    timestamp=datetime.now(),
                    market_id=analysis.market_id,
                    side=side.value,
                    price=price,
                    size=shares,
                )
            )
        else:
            logger.error(
                "trade_execution_failed",
                market_id=analysis.market_id,
                error=result.message,
            )

    async def _report_status(self):
        """Print current portfolio status."""
        positions = await self.trading.get_positions()
        balance = await self.trading.get_balance()
        metrics = self.risk_manager.get_metrics(positions, balance)

        print(f"\n  --- Portfolio Status ---")
        print(f"  Balance: ${balance:.2f}")
        print(f"  Positions: {metrics.total_positions}")
        print(f"  Total Value: ${metrics.total_portfolio_value:.2f}")
        print(f"  Win Rate: {metrics.win_rate:.0%}")
        print(f"  Total PnL: ${metrics.total_pnl:+.2f}")
        print(f"  -----------------------\n")

    async def shutdown(self):
        """Gracefully shut down the agent."""
        logger.info("agent_shutting_down")
        await self.market_data.close()
        self.running = False

    def stop(self):
        """Signal the agent to stop."""
        self.running = False


# Entry point
async def main():
    """Main entry point for the agent."""
    agent = PolymarketAgent()

    try:
        # Run single cycle for testing, or continuous for production
        import sys
        if "--once" in sys.argv:
            await agent.run_once()
        else:
            await agent.run(interval_seconds=300)
    except KeyboardInterrupt:
        print("\nShutting down gracefully...")
    finally:
        await agent.shutdown()


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 11. Konfigurasi Kiro Steering & Specs

### Cara Menggunakan Kiro untuk Development

Kiro AI memiliki beberapa fitur powerful yang membantu development agent ini:

### 1. Steering Files (Development Rules)

Steering files memberikan konteks kepada Kiro tentang bagaimana code harus ditulis. Buat file di `.kiro/steering/`:

**`.kiro/steering/polymarket-trading.md`:**

```markdown
# Polymarket Trading Agent Rules

## API Integration
- Selalu gunakan async/await untuk HTTP calls ke Polymarket API
- Handle rate limiting (max 10 req/sec untuk public, 5 req/sec untuk authenticated)
- Implement exponential backoff untuk retries
- Cache market data selama 30 detik

## Trading Safety
- SELALU cek `PAPER_TRADING` flag sebelum execute real trades
- JANGAN pernah place order tanpa risk manager approval
- Log SEMUA trade decisions (termasuk yang ditolak)
- Implement heartbeat untuk maintain active session

## Code Standards
- Type hints wajib di semua functions
- Gunakan structlog untuk structured logging
- Pydantic models untuk semua data structures
- Docstrings untuk semua public methods

## Error Handling
- Custom exceptions untuk setiap error type
- Never crash silently - always log errors
- Graceful degradation: jika analysis gagal, skip market (don't crash agent)

## Reference Files
#[[file:src/config.py]]
#[[file:requirements.txt]]
```

### 2. Specs (Feature Specifications)

Specs membantu kita iterate pada fitur secara terstruktur:

**Contoh prompt ke Kiro untuk membuat spec:**
```
Buatkan spec untuk fitur "WebSocket Real-Time Price Monitor" 
yang bisa subscribe ke market channel Polymarket dan 
update harga secara real-time tanpa polling.
```

### 3. Custom Agents di Kiro

Kiro mendukung custom agents untuk task spesifik. Contoh penggunaan:

**Prompt:**
```
Buatkan custom agent yang fokus pada:
1. Review trading logic untuk bugs
2. Validasi risk management calculations  
3. Check security issues (leaked keys, etc)
```

### 4. Iterasi dengan Kiro

Cara efektif menggunakan Kiro untuk develop agent ini:

```
# Langkah 1: Setup awal
"Scaffold project polymarket AI agent dengan structure yang sudah saya definisikan"

# Langkah 2: Implementasi per-komponen
"Implement MarketDataFetcher sesuai spec, gunakan httpx async client"

# Langkah 3: Testing
"Buatkan test untuk MarketDataFetcher menggunakan pytest dan mock responses"

# Langkah 4: Integration
"Connect semua komponen di agent.py dan pastikan error handling correct"

# Langkah 5: Optimization
"Review trading logic, cari potential race conditions dan edge cases"
```

---

## 12. Testing & Deployment

### Testing Strategy

```python
# tests/test_market_data.py
"""Tests for market data fetcher."""

import pytest
import httpx
from unittest.mock import AsyncMock, patch

from src.market_data import MarketDataFetcher, Market


@pytest.fixture
def fetcher():
    return MarketDataFetcher()


@pytest.fixture
def mock_market_response():
    return [
        {
            "conditionId": "0x123abc",
            "question": "Will Bitcoin reach $100k by end of 2026?",
            "description": "This market resolves YES if...",
            "groupItemTitle": "Crypto",
            "endDate": "2026-12-31",
            "clobTokenIds": ["token_yes_123", "token_no_123"],
            "active": True,
            "volume": "50000",
            "liquidity": "25000",
            "outcomes": ["Yes", "No"],
            "outcomePrices": "[0.65, 0.35]",
        }
    ]


@pytest.mark.asyncio
async def test_fetch_active_markets(fetcher, mock_market_response):
    """Test fetching and parsing active markets."""
    with patch.object(
        fetcher.client, "get", new_callable=AsyncMock
    ) as mock_get:
        mock_response = AsyncMock()
        mock_response.json.return_value = mock_market_response
        mock_response.raise_for_status = lambda: None
        mock_get.return_value = mock_response

        markets = await fetcher.fetch_active_markets(limit=10, min_volume=100)

        assert len(markets) == 1
        assert markets[0].question == "Will Bitcoin reach $100k by end of 2026?"
        assert markets[0].outcome_prices[0] == 0.65
        assert markets[0].volume == 50000.0


@pytest.mark.asyncio
async def test_fetch_markets_filters_low_volume(fetcher, mock_market_response):
    """Test that low volume markets are filtered out."""
    mock_market_response[0]["volume"] = "100"

    with patch.object(
        fetcher.client, "get", new_callable=AsyncMock
    ) as mock_get:
        mock_response = AsyncMock()
        mock_response.json.return_value = mock_market_response
        mock_response.raise_for_status = lambda: None
        mock_get.return_value = mock_response

        markets = await fetcher.fetch_active_markets(min_volume=5000)
        assert len(markets) == 0
```

### Running Tests dengan Kiro

```bash
# Install test dependencies
pip install pytest pytest-asyncio pytest-mock

# Run tests
pytest tests/ -v

# Run with coverage
pytest tests/ --cov=src --cov-report=html
```

### Deployment Options

#### Option 1: Local Execution
```bash
# Paper trading (simulasi)
PAPER_TRADING=true python -m src.agent

# Single cycle (untuk testing)
python -m src.agent --once
```

#### Option 2: Docker Container
```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY src/ ./src/
COPY .env .

CMD ["python", "-m", "src.agent"]
```

#### Option 3: AWS Lambda (Scheduled)
```yaml
# serverless.yml
service: polymarket-agent

provider:
  name: aws
  runtime: python3.11
  region: ap-southeast-1

functions:
  tradingAgent:
    handler: src.lambda_handler.handler
    timeout: 120
    events:
      - schedule: rate(5 minutes)
    environment:
      PAPER_TRADING: "true"
```

#### Option 4: VPS/Cloud VM (24/7)
```bash
# Gunakan systemd service
sudo cat > /etc/systemd/system/polymarket-agent.service << EOF
[Unit]
Description=Polymarket AI Trading Agent
After=network.target

[Service]
Type=simple
User=trader
WorkingDirectory=/home/trader/polymarket-agent
ExecStart=/home/trader/polymarket-agent/.venv/bin/python -m src.agent
Restart=always
RestartSec=30
EnvironmentFile=/home/trader/polymarket-agent/.env

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable polymarket-agent
sudo systemctl start polymarket-agent
```

---

## 13. Tips & Best Practices

### Trading Tips

1. **Mulai dengan Paper Trading** - SELALU test strategi di paper mode dulu
2. **Start Small** - Mulai dengan position size kecil ($5-$10)
3. **Focus on High-Volume Markets** - Lebih likuid = lebih mudah exit
4. **Monitor Win Rate** - Target minimal 55% win rate sebelum increase size
5. **Diversifikasi** - Jangan taruh semua di satu market

### AI Analysis Tips

1. **Temperature Rendah** - Gunakan temperature 0.2-0.3 untuk consistency
2. **Provide Context** - Semakin banyak konteks = analisis lebih baik
3. **Calibration Testing** - Track apakah AI probability predictions akurat
4. **Multiple Models** - Pertimbangkan ensemble (rata-rata dari beberapa model)
5. **News Integration** - Tambahkan berita terkini sebagai context

### Development Tips dengan Kiro

1. **Gunakan Steering Files** - Jaga konsistensi development
2. **Iterasi dengan Specs** - Break down fitur jadi tasks kecil
3. **Review Code dengan Kiro** - Minta Kiro review logic trading Anda
4. **Automate Testing** - Buat Kiro generate test cases
5. **Documentation** - Minta Kiro maintain docs saat code berubah

### Safety & Security

1. **NEVER hardcode private keys** - Selalu gunakan environment variables
2. **Use separate wallets** - Wallet khusus untuk trading bot
3. **Set strict limits** - Daily loss limit, max position size
4. **Monitor continuously** - Set up alerts untuk unusual activity
5. **Audit trail** - Log semua decisions dan trades
6. **Circuit breaker** - Auto-stop saat terlalu banyak loss

### Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Rate limiting | Implement exponential backoff |
| Stale prices | Use WebSocket untuk real-time data |
| Slippage | Use limit orders, bukan market orders |
| Over-trading | Set minimum edge threshold (5%+) |
| Over-fitting | Test di berbagai market conditions |
| Single point of failure | Graceful degradation per component |

---

## 14. Resources

### Official Documentation
- [Polymarket Docs](https://docs.polymarket.com) - Complete API documentation
- [Polymarket Quickstart](https://docs.polymarket.com/trading/quickstart) - Place your first order
- [py-clob-client-v2 (GitHub)](https://github.com/Polymarket/py-clob-client-v2) - Official Python SDK
- [Kiro AI Docs](https://kiro.dev/docs) - Kiro development documentation

### Python Packages
- `py-clob-client-v2` - Polymarket Python CLOB client
- `openai` - OpenAI API client
- `httpx` - Async HTTP client
- `structlog` - Structured logging
- `pydantic` - Data validation

### Community & Learning
- [Polymarket Discord](https://discord.gg/polymarket) - Community support
- [Prediction Market Theory](https://en.wikipedia.org/wiki/Prediction_market) - Background reading
- [Kelly Criterion](https://en.wikipedia.org/wiki/Kelly_criterion) - Position sizing theory

### Disclaimer

> **PERINGATAN**: Trading di prediction market melibatkan risiko finansial. Tutorial ini hanya untuk tujuan edukasi. Selalu lakukan riset sendiri (DYOR) dan jangan investasikan lebih dari yang Anda mampu untuk kehilangan. Mulai dengan paper trading dan pahami risikonya sebelum menggunakan uang sungguhan.

---

## Quick Start Checklist

- [ ] Install Python 3.10+
- [ ] Setup Kiro AI IDE
- [ ] Clone project dan install dependencies
- [ ] Buat Polymarket account & generate API keys
- [ ] Dapatkan OpenAI API key
- [ ] Setup `.env` file dengan credentials
- [ ] Run dalam paper trading mode: `python -m src.agent --once`
- [ ] Review hasil analisis dan trades
- [ ] Iterate dan improve strategy
- [ ] (Optional) Deploy ke server untuk 24/7 operation

---

*Tutorial ini dibuat dengan bantuan Kiro AI - agentic IDE dari AWS yang membantu developer membangun software lebih cepat dan terstruktur.*

*Terakhir diupdate: Mei 2026*
