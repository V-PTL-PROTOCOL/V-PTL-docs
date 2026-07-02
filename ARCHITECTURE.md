# V-PTL Protocol Architecture

## Overview

V-PTL Protocol is a fully open-source prediction market platform built on the Stellar blockchain using Soroban smart contracts.

## System Components

```
┌─────────────────────────────────────────────────────────┐
│                   Stellar Blockchain                     │
│  ┌──────────────────────┐  ┌─────────────────────────┐  │
│  │   V-PTL Smart         │  │   V-PTL Swap (DEX)       │  │
│  │   Contracts           │  │   Contracts              │  │
│  │   - Market            │  │   - Concentrated Liquidity│ │
│  │   - Treasury          │  │   - Router               │  │
│  │   - Outcome Token     │  │   - Position NFT         │  │
│  │   - Resolution        │  │                          │  │
│  └──────────┬────────────┘  └────────────┬─────────────┘  │
└─────────────┼────────────────────────────┼────────────────┘
              │                            │
    ┌─────────▼──────────┐     ┌──────────▼───────────┐
    │  V-PTL Backend      │     │  V-PTL Swap API       │
    │  - Fastify Server    │     │  - NestJS             │
    │  - CLOB Matching     │     │  - WebSocket (WS)     │
    │  - Indexer           │     │  - PostgreSQL + Prisma│
    │  - Oracle Service    │     │  - Redis + BullMQ     │
    │  - Workers (BullMQ)  │     │                       │
    └─────────┬──────────┘     └──────────┬───────────┘
              │                            │
    ┌─────────▼────────────────────────────▼───────────┐
    │              Frontend Layer                       │
    │  - V-PTL Landing Page (React + Tailwind)          │
    │  - V-PTL Swap dApp (Next.js)                      │
    └───────────────────────────────────────────────────┘
```

## Data Flow

### Prediction Markets
1. Users interact with the V-PTL frontend or SDK
2. The backend API handles order matching via CLOB engine
3. On-chain events are indexed by the indexer service
4. Oracle reports feed outcome data for market resolution
5. Workers process settlements and expired markets

### DEX (Swap)
1. Users connect Freighter/xBull wallet to the Swyft dApp
2. @swyft/sdk routes calls to NestJS API and Soroban RPC
3. NestJS indexes on-chain events and caches pool state
4. WebSocket provides real-time price feeds

## Repository Map

| Repository | Purpose |
|------------|---------|
| V-PTL-contract | Soroban smart contracts (Market, Treasury, Outcome Token, Resolution) |
| V-PTL-backend | Fastify API, CLOB engine, indexer, oracle, workers |
| V-PTL-swap | Concentrated liquidity DEX (contracts, API, dApp, SDK) |
| V-PTL-landing | Marketing and pre-launch landing page |
| V-PTL-docs | Protocol documentation and architecture |