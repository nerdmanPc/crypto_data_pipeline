# Crypto Data Pipeline

This is a data ingestor for Kraken market data. It connects to Kraken WebSocket API and gathers trade and book events. Those events are then stored on a Timescaledb database, which is an extension of Postgres.

## Installation

### Clone this repository

### Install Docker

Instructions are on this [link](https://docs.docker.com/engine/install/).

### Configure environment variables

Create a .env file like this:
```dotenv
KRAKEN_API_KEY='<YOUR MAIN KEY HERE'
KRAKEN_API_SECRET='<YOUR SECRET KEY HERE>'
POSTGRES_PASSWORD='<YOUR DATABASE PASSWORD HERE>'

TRADE_SYMBOL_PAIRS='BTC/USD,ETH/USD,XRP/USD'
ORDER_SYMBOL_PAIRS='BTC/USD,ETH/USD,XRP/USD'
```

Be careful not to share this file by accident!

### Initialize the Database

Run the following commands:
```bash
docker compose up timescaledb
docker compose run -rm mix mix ecto.migrate
```
### Run the ingestor

Execute this on the terminal:
```bash
docker compose up app
```

## Accessing data

You should be able to run queries with any method compatible with PostgreSQL. Just make sure to connect from the same machine as the container or use an SSH tunnel. These are the connection parameters:

- Host: _localhost_ or 127.0.0.1
- Port: 5432
- Database: _crypto_data_repository_
- Password: _POSTGRES_PASSWORD_ environment variable

### Enum types

- event_type
  - 'snapshot'
  - 'add'
  - 'modify'
  - 'delete'
- order_side
  - 'buy'
  - 'sell'
- order_type
  - 'market'
  - 'limit'

### Table - _kraken_trades_

| Name             | Type        |
|------------------|-------------|
| timestamp        | TIMESTAMPTZ |
| symbol_pair      | TEXT        |
| trade_id         | BIGINT      |
| taker_side       | order_side  |
| quantity         | NUMERIC     |
| price            | NUMERIC     |
| taker_order_type | order_type  |
| msg_timestamp    | TIMESTAMPTZ |

### Table - _kraken_order_updates_

| Name             | Type        |
|------------------|-------------|
| event_timestamp  | TIMESTAMPTZ |
| symbol_pair      | TEXT        |
| order_id         | TEXT        |
| order_timestamp  | TIMESTAMPTZ |
| event_type       | event_type  |
| maker_side       | order_side  |
| quantity         | NUMERIC     |
| price            | NUMERIC     |
| msg_timestamp    | TIMESTAMPTZ |