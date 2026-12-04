# Hackathon Killers: DEX ↔ CEX arbitrage dashboard

**Finds price gaps between Uniswap and Binance and shows which trades would be profitable.**

Built by team Hackathon Killers at the [9th All-Ukrainian Blockchain Hackathon](https://dou.ua/calendar/36908/), March 26–28, 2021, on the Peanut.trade sponsor track.

This is the **web client**. The server and price watcher are in [hackathon-killers-server](https://github.com/foundervoskres/hackathon-killers-server).

## What it does

- **Token prices**: live Uniswap token prices from the Uniswap subgraph (GraphQL)
- **Deals**: a list of arbitrage opportunities between Uniswap and Binance, with the expected profit for each
- **Settings**: the trade budget used to size each deal

## Stack

Next.js · React · Redux · Apollo GraphQL · Material-UI

## Run

```sh
npm install
npm run dev
```
