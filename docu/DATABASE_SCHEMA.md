# Database Architecture Reference

This document serves as the ground truth for the current PostgreSQL schemas running in the project. It outlines the exact table structures, data types, defaults, and constraints for the primary databases.

---

## 1. User Database (`users`)

This database manages user identities, primarily syncing from Clerk Webhooks. It is a standard PostgreSQL database.

### Table: `users`

| Column Name | Data Type | Nullable | Default | Description & Constraints |
| :--- | :--- | :--- | :--- | :--- |
| `clerk_id` | `text` | NO | - | **Primary Key**. The unique identifier from Clerk. |
| `email` | `text` | NO | - | **Unique**. User's primary email address. |
| `first_name` | `text` | YES | - | |
| `last_name` | `text` | YES | - | |
| `image_url` | `text` | YES | - | Profile picture URL. |
| `created_at` | `timestamp without time zone` | YES | - | |
| `updated_at` | `timestamp without time zone` | YES | - | |
| `last_sign_in_at` | `timestamp without time zone` | YES | - | |
| `user_type` | `character varying(10)` | NO | `'free'` | Subscription tier identifier (e.g., free, pro). |
| `supabase_id` | `character varying(255)` | YES | - | Link to Supabase Auth UUID if applicable. |

---

## 2. Market Data Free (`marketdata_prod_free`)

This database stores financial market data and uses **TimescaleDB** for efficient time-series data storage and querying. 

> [!IMPORTANT]

### Table: `markets`
Stores the metadata for all tradable instruments.

| Column Name | Data Type | Nullable | Default | Description & Constraints |
| :--- | :--- | :--- | :--- | :--- |
| `instrument_id` | `bigint` | NO | `IDENTITY` | **Primary Key**. Auto-incrementing identifier. |
| `instrument_code` | `character varying` | NO | - | E.g., NIFTY, RELIANCE, BANKNIFTY. |
| `exchange_code` | `character varying` | NO | - | E.g., NSE, BSE, NFO. |
| `product_type` | `character varying` | NO | - | FUTURES, OPTIONS, EQUITY, or INDEX. |
| `strike_price` | `bigint` | YES | - | Strike price for Options. Null for Equity/Futures/Index. |
| `expiry_date` | `date` | YES | - | Expiration date for derivatives. Null for Equity/Index. |
| `call_put` | `character varying` | NO | `'none'` | 'call', 'put', or 'none'. |
| `strikes_interval` | `integer` | YES | - | Interval between strikes for options. |
| `min_move_tick_size`| `numeric(10,2)` | NO | `0.05` | Minimum price movement (tick size). |
| `lot_size` | `integer` | YES | - | Trading lot size. |
| `currency` | `character varying` | YES | `'INR'` | Base currency. |
| `is_active` | `boolean` | YES | `true` | Indicates if the instrument is currently active. |
| `session_origin`| `time without time zone` | NO | `'09:15:00'`| Used by TimescaleDB to perfectly align intraday candles (e.g. 30min) to the market open. |
| `created_at_ts` | `timestamp without tz` | YES | `now()` | |
| `updated_at_ts` | `timestamp without tz` | YES | `now()` | |

**Constraints:** 
- A composite `UNIQUE` constraint exists on `(instrument_code, exchange_code, product_type, strike_price, expiry_date, call_put)`. This prevents duplicate instrument entries.

### Table: `candles`
A TimescaleDB Hypertable storing the actual historical OHLCV data.

| Column Name | Data Type | Nullable | Default | Description & Constraints |
| :--- | :--- | :--- | :--- | :--- |
| `instrument_id` | `bigint` | NO | - | **Foreign Key** referencing `markets(instrument_id)`. |
| `timestamp` | `timestamp without tz`| NO | - | Hypertable partitioning key / Time index. |
| `open` | `numeric(18,2)` | NO | - | Open price. |
| `high` | `numeric(18,2)` | NO | - | High price. |
| `low` | `numeric(18,2)` | NO | - | Low price. |
| `close` | `numeric(18,2)` | NO | - | Close price. |
| `volume` | `bigint` | YES | `0` | Traded volume for the period. |
| `open_interest` | `bigint` | YES | `0` | Total outstanding derivative contracts. |

**Key Architectural Features:**
- **Exact Numeric Precision:** The `candles` table uses `numeric(18,2)` for price columns instead of floating-point numbers (`FLOAT` / `DOUBLE PRECISION`). This eliminates precision loss and floating-point math errors during calculations.
- **Composite Primary Key:** The primary key is implicitly defined across `(instrument_id, timestamp)` due to TimescaleDB's hypertable structure.

### 2.1 Continuous Aggregates (CAGGs)

The `marketdata_prod_free` database contains 8 TimescaleDB Continuous Aggregates built on the `candles` hypertable. 

**List of CAGGs:**
`candles_3min`, `candles_5min`, `candles_15min`, `candles_30min`, `candles_60min`, `candles_120min`, `candles_240min`, `candles_1440min`.

**Session Alignment (The Origin Problem):**
Because Continuous Aggregates must be defined with a static `origin`, all the above CAGGs are permanently aligned to **09:15:00** (`origin => '2000-01-01 09:15:00'::timestamp`). This perfectly supports NSE/BSE and Muhurat trading.

**Dynamic Querying:**
The FastAPI backend (`database-accessor-api`) dynamically reads the `session_origin` column from the `markets` table. If it queries a standard NSE instrument (origin `09:15`), it routes the query directly to the fast pre-computed CAGGs. If the instrument's origin differs from `09:15`, the API gracefully falls back to computing `time_bucket` on-the-fly from the raw `candles` table using the exact custom origin.
