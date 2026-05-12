# Cryptofolio — Crypto Portfolio Tracker

> Multi-exchange portfolio tracker with Binance & BingX integration. Web-first, PWA-ready, self-hostable.

---

## MVP Scope

### Features incluidas en el MVP

| Feature | Descripción | Prioridad |
|---|---|---|
| **Auth** | Login con Google OAuth + email magic link | P0 |
| **Connect Binance** | Balances spot via API Key read-only | P0 |
| **Connect BingX** | Balances spot + perpetuos (USDT-M) via API Key | P0 |
| **Portfolio Overview** | Valor total en EUR/USD, agregado de todos los exchanges | P0 |
| **Asset List** | Tabla de activos con precio actual, cantidad, valor, % del portfolio | P0 |
| **Allocation Pie** | Gráfico de distribución por activo | P0 |
| **Price enrichment** | Precios en tiempo real via CoinGecko (cacheados en Redis) | P0 |
| **Portfolio History** | Gráfica de evolución del valor total (snapshots cada 15 min) | P1 |
| **DCA Calculator** | Precio medio de compra por activo calculado del historial de trades | P1 |
| **PnL por activo** | PnL no realizado (precio actual vs DCA) | P1 |
| **PWA** | Instalable en móvil, offline fallback, icono en home screen | P1 |
| **Multi-currency** | Toggle EUR / USD / BTC como moneda base | P1 |
| **Secure key storage** | AES-256-GCM en Postgres, keys nunca en cliente | P0 |

### Fuera de MVP (backlog)
- Alertas de precio (push notifications)
- Wallets on-chain (Ethereum/Solana address tracking)
- Export CSV/PDF
- Más exchanges (Kraken, KuCoin, Bybit)
- Tax report (FIFO/LIFO PnL realizado)

---

## Stack

```
Frontend    Next.js 15 (App Router) + TypeScript + TailwindCSS + shadcn/ui
Backend     FastAPI (Python 3.12) + SQLAlchemy 2.0 (async)
Database    PostgreSQL 16
Cache       Redis 7
Auth        NextAuth.js v5 (Auth.js) — Google OAuth + magic link
Prices      CoinGecko API (free tier)
Exchanges   CCXT (Binance) + custom client (BingX)
Infra       Docker Compose — deployable en cualquier VPS
```

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────┐
│                     Browser / PWA                        │
│                                                         │
│   Next.js App Router                                    │
│   ├── /login                                            │
│   ├── /dashboard          ← portfolio overview          │
│   ├── /assets/[symbol]    ← detalle por activo          │
│   └── /exchanges          ← gestión de conexiones       │
└───────────────────────┬─────────────────────────────────┘
                        │ HTTPS (fetch / React Query)
┌───────────────────────▼─────────────────────────────────┐
│                    FastAPI Backend                        │
│                                                         │
│   /api/auth/**            ← NextAuth callbacks          │
│   /api/exchanges/**       ← connect, list, delete       │
│   /api/portfolio/**       ← balances, trades, snapshots │
│   /api/prices/**          ← current prices (cached)     │
│                                                         │
│   Services:                                             │
│   ├── BinanceService      ← CCXT                        │
│   ├── BingXService        ← custom HMAC client          │
│   ├── PriceService        ← CoinGecko + Redis           │
│   └── CryptoService       ← AES-256-GCM key encrypt     │
└──────┬────────────────────────────┬─────────────────────┘
       │                            │
┌──────▼──────┐            ┌───────▼──────┐
│  PostgreSQL │            │    Redis     │
│             │            │              │
│  users      │            │  prices:{s}  │ TTL=30s
│  exchange_  │            │  balances:   │ TTL=60s
│  connections│            │  {uid}:{exc} │
│  portfolio_ │            └─────────────┘
│  snapshots  │
│  trades_    │
│  cache      │
└─────────────┘
```

### Flujo de datos crítico — API Keys

```
Usuario introduce API Key + Secret
           │
           ▼ HTTPS POST /api/exchanges/connect
    FastAPI recibe en body (nunca en URL)
           │
           ▼
    AES-256-GCM encrypt (clave en env var)
           │
           ▼
    Postgres: exchange_connections
    { api_key_enc: BYTEA, secret_enc: BYTEA }
           │
           ▼ Cuando se necesita fetchear
    Backend descifra en memoria
    CCXT / BingX client hace la llamada
    Resultado → Redis cache → cliente
    
    ⚠️  Las keys NUNCA salen del backend
    ⚠️  El cliente NUNCA ve las keys en claro
```

---

## Estructura de directorios

```
cryptofolio/
│
├── frontend/
│   ├── app/
│   │   ├── (auth)/
│   │   │   └── login/
│   │   │       └── page.tsx
│   │   ├── (dashboard)/
│   │   │   ├── layout.tsx          # AppShell con nav responsive
│   │   │   ├── page.tsx            # redirect → /dashboard
│   │   │   ├── dashboard/
│   │   │   │   └── page.tsx        # Portfolio overview
│   │   │   ├── assets/
│   │   │   │   ├── page.tsx        # Lista de activos
│   │   │   │   └── [symbol]/
│   │   │   │       └── page.tsx    # Detalle activo
│   │   │   └── exchanges/
│   │   │       └── page.tsx        # Gestión de exchanges
│   │   ├── api/
│   │   │   └── auth/
│   │   │       └── [...nextauth]/
│   │   │           └── route.ts
│   │   ├── layout.tsx
│   │   └── manifest.ts             # PWA manifest
│   │
│   ├── components/
│   │   ├── ui/                     # shadcn/ui components
│   │   ├── layout/
│   │   │   ├── AppNav.tsx          # Bottom nav mobile / sidebar desktop
│   │   │   └── AppShell.tsx
│   │   ├── portfolio/
│   │   │   ├── TotalValueCard.tsx
│   │   │   ├── AssetTable.tsx
│   │   │   ├── AllocationPie.tsx
│   │   │   └── PortfolioChart.tsx  # Histórico valor
│   │   ├── exchange/
│   │   │   ├── ExchangeCard.tsx
│   │   │   └── ConnectSheet.tsx    # Bottom sheet para añadir exchange
│   │   └── shared/
│   │       ├── CurrencyToggle.tsx
│   │       └── PriceDisplay.tsx
│   │
│   ├── lib/
│   │   ├── api.ts                  # fetch wrapper tipado hacia FastAPI
│   │   ├── auth.ts                 # NextAuth config
│   │   ├── queries.ts              # React Query hooks
│   │   └── utils.ts
│   │
│   ├── types/
│   │   └── index.ts                # tipos compartidos frontend
│   │
│   ├── public/
│   │   └── icons/                  # 192, 512, 512-maskable PNG
│   │
│   ├── next.config.ts
│   ├── tailwind.config.ts
│   └── package.json
│
├── backend/
│   ├── app/
│   │   ├── main.py                 # FastAPI app, CORS, routers
│   │   ├── core/
│   │   │   ├── config.py           # Settings via pydantic-settings
│   │   │   ├── security.py         # AES-256-GCM encrypt/decrypt
│   │   │   └── dependencies.py     # get_db, get_current_user
│   │   ├── db/
│   │   │   ├── base.py             # SQLAlchemy async engine
│   │   │   ├── models.py           # ORM models
│   │   │   └── migrations/         # Alembic
│   │   ├── routers/
│   │   │   ├── auth.py             # /api/auth/** (NextAuth callbacks)
│   │   │   ├── exchanges.py        # CRUD connections
│   │   │   ├── portfolio.py        # balances + snapshots
│   │   │   └── prices.py           # current prices
│   │   ├── services/
│   │   │   ├── binance.py          # CCXT wrapper
│   │   │   ├── bingx.py            # custom HMAC-SHA256 client
│   │   │   ├── prices.py           # CoinGecko + Redis
│   │   │   └── portfolio.py        # aggregation logic
│   │   └── schemas/
│   │       ├── exchange.py         # Pydantic request/response
│   │       ├── portfolio.py
│   │       └── price.py
│   │
│   ├── requirements.txt
│   └── Dockerfile
│
├── docker-compose.yml
├── docker-compose.prod.yml
├── .env.example
└── README.md                       # este archivo
```

---

## Modelos de base de datos

```sql
-- Users (creado via NextAuth callback)
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email       TEXT UNIQUE NOT NULL,
    name        TEXT,
    image       TEXT,
    created_at  TIMESTAMPTZ DEFAULT now()
);

-- Exchange connections
-- Las keys van cifradas AES-256-GCM, NUNCA en texto plano
CREATE TABLE exchange_connections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
    exchange        TEXT NOT NULL,              -- 'binance' | 'bingx'
    label           TEXT NOT NULL,              -- nombre del usuario
    api_key_enc     BYTEA NOT NULL,
    secret_enc      BYTEA NOT NULL,
    is_active       BOOLEAN DEFAULT true,
    last_synced_at  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT now()
);

-- Snapshots del portfolio (cron cada 15 min)
CREATE TABLE portfolio_snapshots (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID REFERENCES users(id) ON DELETE CASCADE,
    total_usd   NUMERIC(20, 8) NOT NULL,
    total_eur   NUMERIC(20, 8) NOT NULL,
    assets      JSONB NOT NULL,                 -- [{asset, amount, value_usd}]
    taken_at    TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX ON portfolio_snapshots (user_id, taken_at DESC);

-- Cache de trades (para DCA)
CREATE TABLE trades_cache (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID REFERENCES users(id) ON DELETE CASCADE,
    exchange        TEXT NOT NULL,
    symbol          TEXT NOT NULL,              -- 'BTC/USDT'
    side            TEXT NOT NULL,              -- 'buy' | 'sell'
    price           NUMERIC(30, 10) NOT NULL,
    quantity        NUMERIC(30, 10) NOT NULL,
    fee             NUMERIC(20, 10),
    fee_currency    TEXT,
    traded_at       TIMESTAMPTZ NOT NULL,
    raw             JSONB                       -- raw exchange response
);
CREATE INDEX ON trades_cache (user_id, symbol, traded_at DESC);
```

---

## API Reference (Backend)

### Exchanges

```
POST   /api/exchanges/connect          Añadir exchange con API key
GET    /api/exchanges                   Listar exchanges conectados (sin keys)
DELETE /api/exchanges/{id}             Desconectar exchange
POST   /api/exchanges/{id}/test        Verificar que la key sigue válida
```

### Portfolio

```
GET    /api/portfolio/balances         Balances agregados de todos los exchanges
GET    /api/portfolio/balances/{exc}   Balances de un exchange concreto
GET    /api/portfolio/history          Snapshots históricos (query: from, to)
GET    /api/portfolio/trades/{symbol}  Historial de trades por activo
GET    /api/portfolio/dca/{symbol}     Precio medio de compra calculado
```

### Prices

```
GET    /api/prices/current?symbols=BTC,ETH,SOL   Precios actuales (cachés Redis)
```

---

## Variables de entorno

Crea `.env` en la raíz (nunca commitear):

```bash
# .env.example — copia a .env y rellena

# Backend
DATABASE_URL=postgresql+asyncpg://cryptofolio:password@postgres:5432/cryptofolio
REDIS_URL=redis://redis:6379/0

# Clave AES para cifrar las API keys de los usuarios
# Genera con: python -c "import secrets; print(secrets.token_hex(32))"
ENCRYPTION_KEY=tu_clave_hex_de_64_chars_aqui

# CoinGecko (free tier no necesita key, pero con key tienes más límite)
COINGECKO_API_KEY=opcional

# Frontend
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=genera_con_openssl_rand_-hex_32

# Google OAuth — crea en console.cloud.google.com
GOOGLE_CLIENT_ID=xxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=xxx

# URL del backend (dentro de Docker es el nombre del servicio)
NEXT_PUBLIC_API_URL=http://localhost:8000
```

---

## Docker Compose

```yaml
# docker-compose.yml
services:
  frontend:
    build: ./frontend
    ports: ["3000:3000"]
    env_file: .env
    depends_on: [backend]

  backend:
    build: ./backend
    ports: ["8000:8000"]
    env_file: .env
    depends_on: [postgres, redis]

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: cryptofolio
      POSTGRES_USER: cryptofolio
      POSTGRES_PASSWORD: password
    volumes: [pgdata:/var/lib/postgresql/data]
    ports: ["5432:5432"]

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

volumes:
  pgdata:
```

---

## Implementación — orden de trabajo

Sigue este orden estrictamente. Cada fase debe funcionar antes de pasar a la siguiente.

### Fase 0 — Bootstrap (día 1)
- [ ] Scaffold Next.js 15: `npx create-next-app@latest frontend --typescript --tailwind --app`
- [ ] Instalar shadcn/ui: `npx shadcn@latest init`
- [ ] Scaffold FastAPI: estructura de directorios + `requirements.txt`
- [ ] `docker-compose.yml` funcional — levantar Postgres + Redis
- [ ] Alembic setup + primera migration (tabla `users`)
- [ ] Health check: `GET /health` retorna `{ status: "ok" }`

### Fase 1 — Auth (día 1-2)
- [ ] NextAuth v5 con Google OAuth
- [ ] Callback en FastAPI que crea/actualiza el user en Postgres
- [ ] Middleware Next.js para proteger rutas `/dashboard/**`
- [ ] Página de login funcional
- [ ] Layout con AppNav (bottom mobile, sidebar desktop)

### Fase 2 — Exchange connections (día 2-3)
- [ ] `POST /api/exchanges/connect` — recibe key, cifra, guarda
- [ ] `GET /api/exchanges` — lista (sin exponer keys)
- [ ] `DELETE /api/exchanges/{id}`
- [ ] `POST /api/exchanges/{id}/test` — hace fetch de balance para validar
- [ ] UI: página `/exchanges` con ConnectSheet (bottom sheet mobile)
- [ ] UI: ExchangeCard con estado activo/error

### Fase 3 — Binance integration (día 3)
- [ ] `BinanceService.fetch_balances()` via CCXT
- [ ] `BinanceService.fetch_trades(symbol)` via CCXT
- [ ] `GET /api/portfolio/balances/binance` funcional
- [ ] Test manual con keys reales (read-only)

### Fase 4 — BingX integration (día 3-4)
- [ ] `BingXService` — cliente HMAC-SHA256 custom
- [ ] `BingXService.fetch_spot_balances()`
- [ ] `BingXService.fetch_perpetual_balances()` (USDT-M)
- [ ] `BingXService.fetch_spot_trades(symbol)`
- [ ] `GET /api/portfolio/balances/bingx` funcional
- [ ] Test manual con keys reales

### Fase 5 — Portfolio aggregation + prices (día 4)
- [ ] `PriceService` — CoinGecko API con Redis cache (TTL 30s)
- [ ] `PortfolioService.aggregate()` — suma balances de todos los exchanges, enriquece con precios
- [ ] `GET /api/portfolio/balances` — respuesta final tipada:
  ```json
  {
    "total_usd": 12450.32,
    "total_eur": 11480.20,
    "assets": [
      {
        "symbol": "BTC",
        "total_amount": 0.25,
        "price_usd": 95000.00,
        "value_usd": 23750.00,
        "allocation_pct": 44.2,
        "exchanges": [
          { "name": "binance", "amount": 0.15 },
          { "name": "bingx", "amount": 0.10 }
        ]
      }
    ]
  }
  ```
- [ ] Snapshot cron: cada 15 min guarda el estado en `portfolio_snapshots`

### Fase 6 — Dashboard UI (día 5)
- [ ] `TotalValueCard` — valor total con toggle EUR/USD
- [ ] `AssetTable` — lista assets con precio, cantidad, valor, % allocation, PnL
- [ ] `AllocationPie` — pie chart con recharts
- [ ] `PortfolioChart` — gráfica de línea con histórico (recharts)
- [ ] React Query para fetching + revalidación cada 60s
- [ ] Loading skeletons en todos los componentes

### Fase 7 — PWA (día 5-6)
- [ ] `app/manifest.ts` con todos los campos
- [ ] Generar iconos: 192x192, 512x512, 512-maskable
- [ ] Instalar serwist: `npm i serwist @serwist/next`
- [ ] Service worker: cache shell de la app + offline fallback
- [ ] Testar "Add to Home Screen" en iOS y Android
- [ ] Metadata `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`

### Fase 8 — DCA + PnL (día 6)
- [ ] `GET /api/portfolio/trades/{symbol}` — historial paginado
- [ ] `GET /api/portfolio/dca/{symbol}` — precio medio ponderado
- [ ] PnL no realizado: `(precio_actual - dca) * cantidad`
- [ ] Columna PnL en AssetTable con color verde/rojo

---

## Convenciones de código

### Backend (Python)
- Async everywhere: `async def` en todos los endpoints y servicios
- Pydantic v2 para todos los schemas (request y response)
- Nunca `print()` — usar `logging` con nivel apropiado
- Las keys cifradas se descifran **solo en el servicio**, nunca en el router
- Tests: pytest + httpx para integration tests

### Frontend (TypeScript)
- `'use client'` solo cuando sea estrictamente necesario (interactividad)
- Server Components por defecto en App Router
- React Query (`@tanstack/react-query`) para todo el fetching del cliente
- Tipos explícitos — no `any`
- Formateo de números siempre con `Intl.NumberFormat`

---

## Instrucciones para Claude Code

Al empezar cada sesión de trabajo, da este contexto:

```
Estoy construyendo Cryptofolio, un portfolio tracker de criptomonedas.
Stack: Next.js 15 (App Router) + TypeScript frontend, FastAPI Python backend,
PostgreSQL + Redis, Docker Compose.
Exchanges del MVP: Binance (via CCXT) y BingX (cliente HMAC custom).
Seguridad crítica: las API keys de los usuarios se cifran con AES-256-GCM
en el backend y NUNCA se exponen al frontend.
Consulta el README para arquitectura completa y convenciones.
Estoy en la Fase X — [describe qué estás implementando].
```

### Comandos útiles

```bash
# Levantar todo
docker compose up -d

# Solo base de datos y redis (para dev local)
docker compose up -d postgres redis

# Backend en local
cd backend && pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# Frontend en local
cd frontend && npm install
npm run dev

# Migrations
cd backend
alembic revision --autogenerate -m "descripcion"
alembic upgrade head

# Logs
docker compose logs -f backend
docker compose logs -f frontend
```

---

## Checklist de seguridad (revisar antes de deploy)

- [ ] `ENCRYPTION_KEY` en variable de entorno, nunca en código ni en el repo
- [ ] `NEXTAUTH_SECRET` generado con `openssl rand -hex 32`
- [ ] API keys de exchange solo con permisos de **lectura** — nunca trading ni retiro
- [ ] CORS en FastAPI restringido a la URL del frontend
- [ ] Rate limiting en endpoints de portfolio (evitar hammering a exchanges)
- [ ] `.env` en `.gitignore`
- [ ] Postgres con usuario dedicado sin privilegios de superuser en producción
- [ ] HTTPS obligatorio en producción (Cloudflare Tunnel o nginx + certbot)

---

*MVP target: Binance + BingX conectados, portfolio agregado en tiempo real, instalable como PWA.*
