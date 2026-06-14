# 🕐 TimescaleDB Guide — OptionArchive / ChartHistory

**Version:** 5.1  
**Last Updated:** 2026-06-07  
**PostgreSQL Version:** 18.2  
**TimescaleDB Version:** 2.26.3  
**Applied To:** `marketdata_prod_free`  
**Pending:** `marketdata_prod_paid` (code ready, DB conversion not yet done)

---

## Table of Contents

1. [What is TimescaleDB?](#-what-is-timescaledb)
2. [Key Definitions](#-key-definitions)
3. [How to Connect to Your Database](#%EF%B8%8F-how-to-connect-to-your-database-run-sql-commands)
4. [Architecture — How CAGGs Work Internally](#-architecture--how-caggs-work-internally)
5. [Current State of `marketdata_prod_free`](#-current-state-of-marketdata_prod_free)
6. [Setup History (Free Database)](#-setup-history-free-database)
7. [API Integration (Dual-Mode)](#-api-integration-dual-mode)
8. [Daily Operations](#-daily-operations)
9. [Performance & Caching](#-performance--caching)
10. [Compression](#-compression)
11. [Disk Defragmentation & Clustering](#-disk-defragmentation--clustering)
12. [Setting Up the Paid Database](#-setting-up-the-paid-database-when-ready)
13. [Installing TimescaleDB on a New Machine](#-installing-timescaledb-on-a-new-machine)
14. [Future Considerations](#-future-considerations)
15. [Files Reference](#-files-reference--root-sql-files)
16. [FAQ](#-faq)

---

## 📖 What is TimescaleDB?

TimescaleDB is a **free add-on** (called an "extension") for PostgreSQL. It does NOT replace your database — it adds superpowers to it.

Think of it like this: PostgreSQL is your car. TimescaleDB is a turbo kit you bolt on. Same car, same steering wheel, same fuel — just faster when you need it.

It's specifically designed for **time-series data** — data where every row has a timestamp and new rows keep getting added over time. That's exactly what our `candles` table is: OHLCV data with timestamps, growing every day.

---

## 📖 Key Definitions

### Hypertable

A hypertable is a regular PostgreSQL table that TimescaleDB has taken over behind the scenes. From the outside, it looks and behaves exactly like a normal table — you `INSERT`, `SELECT`, `UPDATE`, `DELETE` the same way. But internally, TimescaleDB has split it into smaller pieces called **chunks**.

**Our hypertable:** `candles`  
**Our regular table (untouched):** `markets`

### Chunk

A chunk is a small slice of your data, organized by time. Imagine your `candles` table is a bookshelf with 3 years of newspapers. Instead of one massive pile, TimescaleDB organizes them into folders — one folder per day.

When you ask "show me data from March 5", PostgreSQL only opens the March 5 folder instead of digging through the entire pile.

**Our chunk interval:** `1 day` — each chunk holds one day's worth of candles for all instruments.

### Space Partition (Previously Used — Removed)

On top of time-based chunks, we previously split data by `instrument_id` into 4 sub-partitions. So each daily folder had sub-sections for different instruments. This was removed on June 4, 2026, because it adds unnecessary overhead unless you have multiple physical hard drives. Each day was multiplied into 4 chunks, ballooning the total chunk count and causing heavy query planner overhead.

**Current setup:** Removed. We rely purely on time-chunks and a standard `(instrument_id, timestamp DESC)` B-Tree index for fast instrument-specific lookups.

### Continuous Aggregate (CAGG)

A continuous aggregate is a **pre-computed summary** that TimescaleDB keeps up to date automatically.

Example: Our raw data is 1-minute candles, but the chart usually shows 5-minute candles. Without a continuous aggregate, every time someone opens the chart, the database has to crunch through all 1-min rows and group them into 5-min buckets on the fly. With a continuous aggregate, the 5-min candles are already computed and sitting ready — the database just reads them instantly.

**Our continuous aggregates:** `candles_3min`, `candles_5min`, `candles_15min`, `candles_30min`, `candles_60min`, `candles_120min`, `candles_240min`, `candles_1440min` — pre-computed OHLCV candles at every frontend-requested timeframe, auto-refreshed every 24 hours.

### Hyperfunctions

These are special functions that come with TimescaleDB. The main ones we use:

| Function | What it does | Plain English |
|---|---|---|
| `time_bucket('5 minutes', timestamp)` | Groups timestamps into 5-min buckets | "Round every timestamp down to the nearest 5-min mark" |
| `first(open, timestamp)` | Gets the `open` value of the earliest row in each bucket | "What was the opening price at the start of this 5-min window?" |
| `last(close, timestamp)` | Gets the `close` value of the latest row in each bucket | "What was the closing price at the end of this 5-min window?" |

These replace the old 40-line SQL query that used `ROW_NUMBER()`, `EXTRACT()`, and `date_trunc()` gymnastics.

---

## 🖥️ How to Connect to Your Database (Run SQL Commands)

Throughout this guide, you'll see SQL commands that need to be run against your database. Here's exactly how to do that on Windows and on a VPS (Linux server).

### Option A: pgAdmin (Windows — Graphical, Recommended for Beginners)

pgAdmin is the graphical tool that was installed alongside PostgreSQL. It lets you click through your databases and run SQL visually.

1. **Open pgAdmin:**
   - Press `Win + S` (Windows search), type `pgAdmin`, and click **pgAdmin 4** to open it
   - It opens in your web browser (usually `http://127.0.0.1:xxxx`)
   - If it asks for a master password, this is the password you set when you first installed pgAdmin (NOT your PostgreSQL password)

2. **Connect to your server:**
   - In the left sidebar, expand **Servers**
   - If it asks for a password, enter your PostgreSQL `postgres` user password
   - Expand your server → expand **Databases**
   - Click on **`marketdata_prod_free`** (or whichever database you want to work with)

3. **Open the Query Tool:**
   - With your database selected (highlighted in the left sidebar), click **Tools → Query Tool** in the top menu bar
   - A blank editor panel opens — this is where you paste and run SQL commands

4. **Run a SQL command:**
   - Paste (or type) your SQL into the editor
   - Click the **▶ Execute** button (or press `F5`)
   - Results appear in the bottom panel

> [!IMPORTANT]
> **Always make sure the correct database is selected** (shown in the dropdown at the top of the Query Tool, or highlighted in the left sidebar). If you run SQL against the wrong database, it won't find your tables.

### Option B: psql (Windows — Command Line)

`psql` is PostgreSQL's built-in command-line tool. It's faster than pgAdmin for quick commands but has no graphical interface.

1. **Open Command Prompt or PowerShell:**
   - Press `Win + R`, type `cmd`, press Enter
   - Or press `Win + S`, type `PowerShell`, and open it

2. **Connect to your database:**
   ```cmd
   psql -U postgres -d marketdata_prod_free
   ```
   - `-U postgres` = connect as the `postgres` user
   - `-d marketdata_prod_free` = connect to this specific database
   - It will ask for your password — type your PostgreSQL `postgres` user password and press Enter (the cursor won't move while you type the password — that's normal)

3. **You're now inside psql:**
   - You'll see a prompt like `marketdata_prod_free=#`
   - Paste or type your SQL command and press Enter
   - **Important:** SQL commands must end with a semicolon (`;`). If you press Enter and see `marketdata_prod_free-#` (note the `-` instead of `=`), it means PostgreSQL is waiting for more input. Type `;` and press Enter to execute.

4. **To exit psql:**
   ```
   \q
   ```

> [!TIP]
> If `psql` is not recognized as a command, it means PostgreSQL's `bin` folder is not in your system PATH. You can either:
> - Navigate to it directly: `cd "C:\Program Files\PostgreSQL\18\bin"` then run `psql` from there
> - Or add `C:\Program Files\PostgreSQL\18\bin` to your system PATH (search "Edit environment variables" in Windows)

### Option C: psql on a VPS (Linux Server)

If your database is running on a Linux VPS (e.g., Ubuntu on DigitalOcean, AWS, etc.):

1. **SSH into your server:**
   ```bash
   ssh your_username@your_server_ip
   ```

2. **Connect to your database:**
   ```bash
   sudo -u postgres psql -d marketdata_prod_free
   ```
   - `sudo -u postgres` = run the command as the `postgres` Linux user
   - `psql -d marketdata_prod_free` = open psql connected to this database
   - On most Linux setups, this won't ask for a password because it uses "peer" authentication (the Linux user `postgres` is trusted automatically)

3. **Run your SQL, then exit:**
   - Same as Windows psql — paste SQL, press Enter, type `\q` to exit

### Running a `.sql` File (Script)

Some steps in this guide reference `.sql` files (like `manual_compression.sql`). Instead of copy-pasting SQL line by line, you can run the entire file at once:

**Windows (Command Prompt or PowerShell):**
```cmd
psql -U postgres -d marketdata_prod_free -f "E:\historical_chart\master_charthistory\manual_compression.sql"
```

**Linux VPS:**
```bash
sudo -u postgres psql -d marketdata_prod_free -f /path/to/manual_compression.sql
```

The `-f` flag tells psql to read and execute every SQL command in that file, one by one.

---

## 🏗️ Architecture — How CAGGs Work Internally

When you browse the database, CAGGs appear under **Views** (not Tables). This is correct — they have a 3-layer architecture:

```
Layer 1: PUBLIC VIEW (what you see & query)
┌────────────────────────────────┐
│  candles_5min                  │  ← relkind = 'v' (regular view)
│  candles_15min                 │  ← SELECT * FROM candles_5min works
└──────────────┬─────────────────┘
               │ points to ↓
Layer 2: HIDDEN MATERIALIZATION HYPERTABLE
┌────────────────────────────────────────────────────────┐
│  _timescaledb_internal._materialized_hypertable_17     │  ← pre-computed data
└──────────────┬─────────────────────────────────────────┘
               │ split into ↓
Layer 3: INTERNAL CHUNKS (actual disk files)
┌───────────────────────────────┐
│  _hyper_17_XXXXX_chunk        │  ← compressed columnar storage
└───────────────────────────────┘
```

**Real-time aggregation:** When you query `candles_5min`, TimescaleDB reads pre-computed results from the materialization hypertable for old data and merges it with a live partial computation from raw `candles` for very recent data (within the `end_offset` window). This is transparent — you always see complete, up-to-date results.

**Detection:** CAGGs do NOT appear in `pg_matviews` (`\dm` returns empty). They are registered as **regular views** (`relkind = 'v'`). To detect them programmatically, query `pg_class WHERE relkind = 'v'` or `timescaledb_information.continuous_aggregates`.

---

## 📊 Current State of `marketdata_prod_free`

This section summarizes the final, current configuration after all setup and optimization work.

### Database Structure

| Property | Value |
|---|---|
| **Raw hypertable** | `candles` (time-partitioned only, 1-day chunks) |
| **Total chunks** | ~2,468 (one per day of historical data) |
| **Space partitioning** | None (removed — was 4 partitions on `instrument_id`) |
| **Primary index** | `candles_instrument_id_timestamp_idx` on `(instrument_id, timestamp DESC)` |
| **Row count** | 1,813,180 rows (all intact) |
| **Compression** | Enabled — columnar compression on all raw chunks |
| **Total hypertable footprint** | ~208 MB (compressed data + indexes + metadata) |

### Continuous Aggregates

| Aggregate | Timeframe | Compression | Refresh |
|---|---|---|---|
| `candles_3min` | 3 minutes | Enabled (2-day policy) | Every 24 hours |
| `candles_5min` | 5 minutes | Enabled (2-day policy) | Every 24 hours |
| `candles_15min` | 15 minutes | Enabled (2-day policy) | Every 24 hours |
| `candles_30min` | 30 minutes | Enabled (2-day policy) | Every 24 hours |
| `candles_60min` | 60 minutes | Enabled (2-day policy) | Every 24 hours |
| `candles_120min` | 120 minutes | Enabled (2-day policy) | Every 24 hours |
| `candles_240min` | 240 minutes | Enabled (2-day policy) | Every 24 hours |
| `candles_1440min` | 1440 minutes | Enabled (2-day policy) | Every 24 hours |

### API Configuration

| Setting | `marketdata_prod_free` | `marketdata_prod_paid` |
|---|---|---|
| `USE_TIMESCALEDB` | `true` | `false` (flip when ready) |
| `DB_ECHO` | `false` | — |

### Before vs After

| Aspect | Before | After |
|---|---|---|
| **Any Timeframe Query** | Heavy CTE with 2× ROW_NUMBER window functions, computed on every request | Built instantly: `crud.py` directly queries `candles_{timeframe}min` natively with NO grouping |
| **Table scan** | Scans entire `candles` table filtered by instrument_id | Single direct index seek against the specific CAGG |
| **Query SQL complexity** | ~40 lines | ~10 lines |
| **Insert behavior** | Same | Same (TimescaleDB auto-routes to correct chunk) |
| **Data integrity** | All 1,813,180 rows | All 1,813,180 rows + 8 perfectly mirrored view structures |

---

## 🔨 Setup History (Free Database)

This section documents the full sequence of steps taken to set up and optimize TimescaleDB on `marketdata_prod_free`. It serves as a historical reference and a template for setting up new databases.

### Step 1: Installed TimescaleDB Extension

1. Downloaded `timescaledb-postgresql-18-windows-amd64.zip` from [TimescaleDB GitHub Releases](https://github.com/timescale/timescaledb/releases)
2. Extracted the zip to a temporary folder (e.g., Desktop) and ran `setup.exe` as Administrator:
   - Right-click `setup.exe` → **Run as administrator**
3. The setup automatically:
   - Copied DLL files into the PostgreSQL installation folder
   - Added `shared_preload_libraries = 'timescaledb'` to `postgresql.conf`
4. Restarted the PostgreSQL Windows service:
   - Press `Win + R`, type `services.msc`, press Enter
   - Scroll down and find `postgresql-x64-18`
   - Right-click it → **Restart** (or Stop, then Start)
5. Connected to `marketdata_prod_free` and ran the following SQL (see [How to Connect](#️-how-to-connect-to-your-database-run-sql-commands) if you don't know how):
   ```sql
   CREATE EXTENSION IF NOT EXISTS timescaledb;
   ```

### Step 2: Converted `candles` Table to Hypertable

Run this SQL in pgAdmin or psql while connected to `marketdata_prod_free`:

```sql
SELECT create_hypertable(
    'candles',
    'timestamp',
    chunk_time_interval => INTERVAL '1 day',
    migrate_data => true
);
```

- `chunk_time_interval => INTERVAL '1 day'` — each chunk holds one day of data
- `migrate_data => true` — moved existing 1,813,180 rows into day-based chunks
- Result: **2,468 chunks** created
- This may take a few minutes depending on how much data you have — don't close the window while it's running

### Step 3: Space Partitioning (Added Then Removed)

> **Space partitioning was added initially but removed on June 4, 2026.** It caused unnecessary overhead (4× chunk count, heavier planner) on a single-drive setup. Documented here for historical context only — **do NOT re-apply this**.

```sql
-- DO NOT RUN — kept for historical reference only
SELECT add_dimension('candles', 'instrument_id', number_partitions => 4);
```

After removal, the table is purely time-partitioned. A standard `(instrument_id, timestamp DESC)` B-Tree index handles instrument-specific queries efficiently.

### Step 4: Created Composite Index

Run this SQL in pgAdmin or psql while connected to `marketdata_prod_free`:

```sql
CREATE INDEX candles_instrument_id_timestamp_idx
ON candles (instrument_id, timestamp DESC);
```

This creates a "lookup shortcut" so the database can find candles for a specific instrument quickly without scanning the whole table. Think of it like an index in the back of a textbook — instead of reading every page, you look up the topic and jump straight to the right page.

> **Note:** This index was found to be missing during a June 6, 2026 audit. Initially only a `(timestamp DESC)` index existed. The composite index is critical for fast lookups by instrument within uncompressed chunks.

### Step 5: Created 8 Continuous Aggregates

Instead of calculating higher timeframes on the fly from a 1-minute base, 8 separate continuous aggregates were created for every timeframe the frontend requests (3m, 5m, 15m, 30m, 60m, 120m, 240m, 1440m).

Run this SQL in pgAdmin or psql while connected to `marketdata_prod_free`. Below is just the 5-min example — the full SQL for all 8 is in the file `create_all_caggs_explicit.sql` in the project root (you can run that file directly instead of doing them one by one — see [Running a .sql File](#running-a-sql-file-script)).

```sql
-- Example: Creating the 5-min aggregate
CREATE MATERIALIZED VIEW candles_5min
WITH (timescaledb.continuous) AS
SELECT
    instrument_id,
    time_bucket('5 minutes', timestamp, origin => '2000-01-01 09:15:00'::timestamp) AS bucket,
    first(open, timestamp)  AS open,
    max(high)               AS high,
    min(low)                AS low,
    last(close, timestamp)  AS close,
    sum(volume)             AS volume
FROM candles
GROUP BY instrument_id, bucket;
```

- Each aggregate is completely pre-computed. `crud.py` does NO math, it just reads rows.
- Auto-refresh policy checks each view once every 24 hours:

```sql
SELECT add_continuous_aggregate_policy('candles_5min',
    start_offset  => NULL,
    end_offset    => INTERVAL '5 minutes',
    schedule_interval => INTERVAL '24 hours'
);
```

#### How to Force Refresh the Aggregates

If you ever bulk-import historical data and want to force a specific table to update immediately without waiting for the 24-hour schedule, open pgAdmin or psql, connect to your database, and run:

```sql
-- Force refresh 5-min data from January 1, 2020 up to today
CALL refresh_continuous_aggregate(
    'candles_5min', 
    '2020-01-01', 
    now()::timestamp
);
```

Replace `'candles_5min'` with whichever aggregate you want to refresh (e.g., `'candles_15min'`, `'candles_60min'`, etc.). You can run this for each one, or run them all if you imported a lot of data.

### Step 6: Enabled Compression

Native TimescaleDB columnar compression was activated on both the raw hypertable and all 8 continuous aggregates. Run these in pgAdmin or psql while connected to your database:

```sql
-- Raw table compression
ALTER TABLE candles SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'instrument_id',
    timescaledb.compress_orderby = 'timestamp DESC'
);
SELECT add_compression_policy('candles', INTERVAL '2 days');

-- CAGG compression (repeat for each of the 8 CAGGs)
ALTER MATERIALIZED VIEW candles_3min SET (timescaledb.compress);
SELECT add_compression_policy('candles_3min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_5min SET (timescaledb.compress);
SELECT add_compression_policy('candles_5min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_15min SET (timescaledb.compress);
SELECT add_compression_policy('candles_15min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_30min SET (timescaledb.compress);
SELECT add_compression_policy('candles_30min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_60min SET (timescaledb.compress);
SELECT add_compression_policy('candles_60min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_120min SET (timescaledb.compress);
SELECT add_compression_policy('candles_120min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_240min SET (timescaledb.compress);
SELECT add_compression_policy('candles_240min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_1440min SET (timescaledb.compress);
SELECT add_compression_policy('candles_1440min', INTERVAL '2 days');
```

You can paste all of the above into pgAdmin's Query Tool at once and hit Execute (F5) — it will run them sequentially.

**Result:** Total hypertable footprint went from ~490 MB to ~208 MB (compressed data + indexes + metadata).

### Step 7: Cleanup (June 6, 2026)

- **Dropped backup hypertable & CAGGs:** The `candles_backup` hypertable (396 MB, 2-dimensional with old space partitioning) and all 8 `*_backup` continuous aggregates were dropped. These were leftovers from the June 4 optimization and were consuming storage and CPU (refresh policies were still running every 24 hours on dead data).

> **Revert Plan:** The `candles_backup` table and backup CAGGs were dropped on June 6, 2026. The table-swap revert approach documented in [timescaledb_revert_plan.md](file:///e:/historical_chart/master_charthistory/timescaledb_revert_plan.md) is **no longer available**. To revert, you would need to re-create the hypertable from a pg_dump backup.

---

## 🔌 API Integration (Dual-Mode)

### How Dual-Mode Works

```
USE_TIMESCALEDB=true  →  Queries the exact view matching the timeframe.
                         E.g., 15-min requests `SELECT * FROM candles_15min`.
                         1-min requests `SELECT * FROM candles`.
                         Zero mathematical grouping happens on the fly. 

USE_TIMESCALEDB=false →  Uses the original 40-line CTE query
                         Works on plain PostgreSQL without TimescaleDB
                         Zero difference from before
```

**No other files were changed.** The models, schemas, routes, insert logic, delete logic — all untouched.

### Files Changed

| File | Change |
|---|---|
| `app/crud.py` (both free and paid) | Rewritten cleanly to route to exact `candles_{N}min` CAGG for each timeframe |
| `.env` (free) | Added `USE_TIMESCALEDB=true` and `DB_ECHO=false` |
| `.env` (paid) | Added `USE_TIMESCALEDB=false` (DB not yet converted) |
| `.env.example` | Added `USE_TIMESCALEDB=false` as default |

### Robust CAGG Fallback System

Both free and paid `crud.py` include graceful degradation:

- **`_check_caggs_exist()`**: Lazy-cached helper that detects available `candles_%min` views at runtime by querying `pg_class WHERE relkind = 'v'`. Cached per process — runs once, then free.
- **Important:** TimescaleDB v2 CAGGs are registered as **regular views** (`relkind = 'v'`), NOT as PostgreSQL materialized views. They do NOT appear in `pg_matviews` or `\dm`. Use `pg_class` or `timescaledb_information.continuous_aggregates` to detect them.
- All CAGG-dependent code paths now gracefully degrade: if `USE_TIMESCALEDB=true` but CAGGs don't exist (new DB, dropped, or plain PG), the API falls back to `time_bucket()` on-the-fly from raw `candles` or the plain PG CTE path.
- `get_oldest_candle_timestamp()` and `get_newest_candle_timestamp()` auto-switch between `candles_5min` (if available) and raw `candles` table.

### Code Fixes Applied (June 6, 2026)

Applied to both free and paid `crud.py`:

- Removed dead `_build_where_clause()` function (defined but never called)
- Fixed `_build_plain_pg_query()` to correctly respect the `oldest_first` flag (was previously ignored)
- Changed `exchange_code LIKE :exchange` to `exchange_code = :exchange` in `get_symbol_id()` (enables index use)
- Removed unused `from sqlalchemy import func` import

---

## 🔄 Daily Operations

When new data is appended to specific instruments, TimescaleDB manages the entire pipeline — from chunk creation to compression — behind the scenes.

### Inserting New Candles (Daily CSV Import)

Just insert data the same way you always have using your Python Pandas `to_sql()` or bulk `insert_candles()` function:

1. **Automatic Chunk Creation:** You simply `INSERT` today's 1-min candles. If a chunk (partition) for "today" doesn't exist yet, TimescaleDB dynamically creates it on the fly. 
2. **Auto-Routing:** Rows automatically land in the correct daily chunk based on their timestamp. No manual intervention is needed for new instruments either; they are seamlessly written into the day's chunk alongside existing instruments.
3. **Continuous Aggregate Refresh (Background Task):** The continuous aggregates (e.g., `candles_3min`, `candles_5min`) have policies that auto-refresh every 24 hours. However, if a user loads a chart, TimescaleDB merges the pre-computed older aggregates with the raw live-inserted rows *instantly* via real-time aggregation.
4. **Automatic Compression (Background Policy):** Both your raw `candles` table and your continuous aggregates have an active background policy: `compress_after => INTERVAL '2 days'`. TimescaleDB's background workers wake up automatically to compress any chunks that cross the 48-hour threshold, permanently shrinking them into columnar format.

### Adding New Instruments

1. Insert new instrument into `markets` table — normal insert, no TimescaleDB involvement
2. Insert candles for the new instrument — auto-routed to correct daily chunks.
3. Continuous Aggregates pick up the new instrument automatically on the next background refresh.

**No registration, no partition creation, nothing extra.**

### Manual Compression (Optional 4 PM Scheduler)

**No, you do not have to manually run compression.** The TimescaleDB background workers run continuously on the PostgreSQL server and will automatically handle compressing chunks older than 2 days. 

However, if you **prefer full control** over exactly when heavy CPU tasks happen (e.g., you want to compress chunks exactly at 4:00 PM every day when market load is low, rather than relying on TimescaleDB's internal scheduler), you can!

A script called `manual_compression.sql` exists in your root folder.

**To handle compression manually at 4 PM:**
1. You can turn off the TimescaleDB automatic compression policies.
2. Set up a scheduled task to run the script automatically:

**Windows (Task Scheduler):**
   1. Press `Win + S`, search for **Task Scheduler**, open it
   2. Click **Create Basic Task** in the right panel
   3. Name it something like `TimescaleDB Compression`
   4. Set the trigger to **Daily** at **4:00 PM**
   5. Set the action to **Start a program**
   6. Program/script: `"C:\Program Files\PostgreSQL\18\bin\psql.exe"`
   7. Arguments: `-U postgres -d marketdata_prod_free -f "E:\historical_chart\master_charthistory\manual_compression.sql"`
   8. Click Finish

   Or you can just run it manually whenever you want from Command Prompt:
   ```cmd
   psql -U postgres -d marketdata_prod_free -f "E:\historical_chart\master_charthistory\manual_compression.sql"
   ```

**Linux VPS (Cron Job):**
   ```bash
   # Open the crontab editor for the postgres user
   sudo crontab -u postgres -e

   # Add this line to run compression at 4:00 PM (16:00) every day
   0 16 * * * psql -d marketdata_prod_free -f /path/to/manual_compression.sql
   ```

This script will instantly seek out any uncompressed chunks older than 2 days (across both your raw table and all aggregates) and compress them forcefully.

---

## ⚡ Performance & Caching

### Query Planner Overhead (The 700ms Problem)

When finding the absolute oldest or newest timestamps (or calculating lookback windows) for a specific instrument, using standard `MIN(timestamp)` or `MAX(timestamp)` on the raw `candles` hypertable can be extremely slow (~1.5s to 2.5s). 

This happens because without a specific date range filter, PostgreSQL's query planner is forced to open and scan every single daily chunk (e.g., all 2,468 chunks) to find the absolute minimum or maximum value for that specific instrument.

The CAGG query `SELECT bucket FROM candles_5min WHERE instrument_id = X ORDER BY bucket DESC LIMIT 1` has only 5ms execution time, but **700ms planning time**. The planner must build a sub-plan for every internal CAGG chunk (2,000+) even though it only executes the first one. Adding indexes doesn't help — it's planner enumeration overhead, not scan overhead.

### Solution (Multi-Layer)

1. **CAGG routing:** The API queries the **`candles_5min` continuous aggregate** when available (falls back to raw `candles` if not). **Why 5-minute instead of raw 1-minute?** Using the 5-minute CAGG is exponentially faster to query because it contains 5x fewer rows for the planner to evaluate. For the specific purpose of finding the oldest and newest timestamp boundaries to position the chart, a 5-minute approximation is almost identically accurate to the raw 1-minute data (especially since users look at multi-day charts), but it completely bypasses the 700ms planner overhead penalty of scanning the raw table.
2. **Process-level `_max_ts_cache`:** A dict that caches the result per `instrument_id`. The expensive 700ms planner-overhead query runs at most once per instrument per API process restart. Cache is automatically invalidated when new candles are inserted for that instrument. This cache is **shared across all users** in the same API process — not per-user.
3. **Frontend lazy-loading:** `fetchOldestTimestamp()` and `fetchNewestTimestamp()` were previously called on every market switch (~400ms each, blocking chart render). They are only needed for the "Jump to date" date picker boundary clamping. Now lazy-loaded: only fetched the first time a user confirms a date picker jump for a given symbol. Runs in `Promise.all` (parallel), cached per session. First chart load is no longer blocked by these queries.

### Frontend: Timeframe Switch Race Condition Fix

Fixed a race between `fetchCandlesticks(centerTime)` (async, scrolls to center) and `forcePriceAutoScale()` (sync, calls `scrollToRealTime()` which snaps to the end).

`forcePriceAutoScale()` now only fires on fresh loads (no position to restore). When switching timeframes on historical data, position restoration via `scrollChartToTime()` runs without interference.

> [!TIP]
> **A Note on Query Latency & Planning Time:** When you enable compression, you might notice your API queries take slightly longer (e.g., 3s instead of 2s). This is **not** because the data is slow to read — execution actually takes ~5 milliseconds! 
> The delay is caused by the **PostgreSQL Query Planner**. When data is compressed, the planner evaluates `ColumnarScan` execution paths for *every single historical chunk* (over 2,500 chunks in your database) before it even runs the query. 
> **How to fix it:** Always ensure your API (`crud.py`) or frontend passes an explicit `start_date` (e.g., a 14-day window). This forces the planner to use "Chunk Exclusion" and only evaluate 14 chunks instead of 2,500, dropping your latency back down to milliseconds.

---

## 🗜️ Compression

### How It Works

TimescaleDB native columnar compression converts row-based chunks into a highly compressed columnar format. This dramatically reduces disk usage and accelerates historical disk reads.

```sql
-- Raw table compression configuration
ALTER TABLE candles SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'instrument_id',
    timescaledb.compress_orderby = 'timestamp DESC'
);
```

- **`compress_segmentby = 'instrument_id'`** — each instrument's data is compressed independently, so querying one instrument doesn't decompress others
- **`compress_orderby = 'timestamp DESC'`** — data is stored sorted by time, making range scans efficient

### Current Compression Status

| Target | Policy | Result |
|---|---|---|
| Raw `candles` hypertable | `compress_after => 2 days` | ~490 MB → ~208 MB total footprint |
| All 8 CAGGs | `compress_after => 2 days` | Historical aggregated data fully compressed |

### Background Compression Policy

Both the raw `candles` table and all 8 continuous aggregates have a `compress_after => INTERVAL '2 days'` policy. TimescaleDB background workers automatically compress any chunks that cross the 48-hour threshold. No manual action needed.

---

## 🗄️ Disk Defragmentation & Clustering

Over time, heavy `INSERT` operations can scatter data randomly across the hard drive. 
When data is fragmented, querying the native `candles` table can feel "slower" compared to a freshly built Materialized View because the DB has to jump the disk reader to 5,000 different spots.

To completely defragment the physical hard drive blocks and perfectly align the data sequentially by time, open pgAdmin or psql, connect to your database, and run:

```sql
CLUSTER candles USING candles_instrument_id_timestamp_idx;
```

> [!WARNING]
> **Clustering locks the table.** While this command is running (could be several minutes for large tables), nobody can read from or write to the `candles` table. Only run it during weekend maintenance or when nobody is using the system.

### "Can I use the cluster code in writing-time (during append) rather than later?"

**No, you cannot and should not run CLUSTER during an INSERT.**
Running `CLUSTER` places an `ACCESS EXCLUSIVE` lock on the database — all reads and writes completely freeze until the disk is finished reorganizing (which can take minutes or hours for large tables). 

**The real solution during appends:**
PostgreSQL writes data to disk in the *exact order it arrives*. 
If your Python scraper/appender is writing historical data randomly (e.g., Apple 2026, then Tesla 2021, then Apple 2021), it gets fragmented on disk.
If you simply sort your dataframe by `timestamp ASC` *before* pushing it into the DB with `to_sql()` or your bulk insert script, PostgreSQL will naturally write it perfectly clustered on the physical SSD, totally eliminating the need to ever run the `CLUSTER` command manually!

---

## 🔧 Setting Up the Paid Database (When Ready)

The API code is already updated for paid. When you want to enable TimescaleDB on `marketdata_prod_paid`:

1. Open pgAdmin or psql and **connect to `marketdata_prod_paid`** (NOT `marketdata_prod_free` — make sure you select the right database!)
2. Run the following SQL commands one by one (or paste them all at once in pgAdmin and hit Execute):

```sql
-- 1. Enable the extension (one-time, TimescaleDB must already be installed on the PG instance)
CREATE EXTENSION IF NOT EXISTS timescaledb;

-- 2. Convert candles to hypertable (one-time, migrates existing data)
--    NOTE: Do NOT add space partitioning — it was tried and reverted on the free DB.
SELECT create_hypertable(
    'candles',
    'timestamp',
    chunk_time_interval => INTERVAL '1 day',
    migrate_data => true
);

-- 3. Create composite index (critical for instrument-specific queries)
CREATE INDEX candles_instrument_id_timestamp_idx
ON candles (instrument_id, timestamp DESC);

-- 4. Create all 8 continuous aggregates
--    Repeat this pattern for each timeframe: 3, 5, 15, 30, 60, 120, 240, 1440
CREATE MATERIALIZED VIEW candles_3min
WITH (timescaledb.continuous) AS
SELECT
    instrument_id,
    time_bucket('3 minutes', timestamp, origin => '2000-01-01 09:15:00'::timestamp) AS bucket,
    first(open, timestamp)  AS open,
    max(high)               AS high,
    min(low)                AS low,
    last(close, timestamp)  AS close,
    sum(volume)             AS volume
FROM candles
GROUP BY instrument_id, bucket;

SELECT add_continuous_aggregate_policy('candles_3min',
    start_offset    => NULL,
    end_offset      => INTERVAL '3 minutes',
    schedule_interval => INTERVAL '24 hours'
);

-- IMPORTANT: Instead of repeating the above 8 times manually, you can run
-- the file create_all_caggs_explicit.sql which has all 8 written out.
-- See "Running a .sql File" section in this guide, or in pgAdmin:
--   Tools → Query Tool → Open File → select create_all_caggs_explicit.sql → Execute
--
-- The timeframes are: 3, 5, 15, 30, 60, 120, 240, 1440 minutes.
-- Each one follows the exact same pattern as candles_3min above,
-- just with the interval and view name changed.

-- 5. Enable compression on raw table
ALTER TABLE candles SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'instrument_id',
    timescaledb.compress_orderby = 'timestamp DESC'
);
SELECT add_compression_policy('candles', INTERVAL '2 days');

-- 6. Enable compression on all continuous aggregates
ALTER MATERIALIZED VIEW candles_3min SET (timescaledb.compress);
SELECT add_compression_policy('candles_3min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_5min SET (timescaledb.compress);
SELECT add_compression_policy('candles_5min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_15min SET (timescaledb.compress);
SELECT add_compression_policy('candles_15min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_30min SET (timescaledb.compress);
SELECT add_compression_policy('candles_30min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_60min SET (timescaledb.compress);
SELECT add_compression_policy('candles_60min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_120min SET (timescaledb.compress);
SELECT add_compression_policy('candles_120min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_240min SET (timescaledb.compress);
SELECT add_compression_policy('candles_240min', INTERVAL '2 days');

ALTER MATERIALIZED VIEW candles_1440min SET (timescaledb.compress);
SELECT add_compression_policy('candles_1440min', INTERVAL '2 days');
```

> [!TIP]
> You can paste the entire SQL block above into pgAdmin's Query Tool and press F5 — it will run every statement top to bottom. If any step fails, pgAdmin will highlight the failing line so you can fix it and re-run just that part.

3. Then flip the switch in the paid `.env` file:
   - Open the file `algotrader_v5.1_paid/database-accessor-api/.env` in any text editor
   - Find the line `USE_TIMESCALEDB=false`
   - Change it to:
   ```env
   USE_TIMESCALEDB=true
   ```
   - Save the file

4. Restart the paid API:
   - If you're running it via `uvicorn` or `python main.py` in a terminal, stop it (Ctrl+C) and start it again
   - If it's running as a Windows Service, go to `services.msc`, find the service, and restart it

That's it — the paid database now has full TimescaleDB support.

---

## 🛠️ Installing TimescaleDB on a New Machine

If you set up a new machine and want TimescaleDB, follow the instructions for your operating system below.

### Prerequisites
- PostgreSQL 18 installed and running
- Admin/superuser access to PostgreSQL (user `postgres`)

---

### Windows Installation (Local PC / Windows Server)

1. **Download** the `timescaledb-postgresql-18-windows-amd64.zip` from:  
   https://github.com/timescale/timescaledb/releases  
   Look for the latest release and find the file that matches your PostgreSQL version (18) and your OS (windows-amd64).

2. **Extract** the zip file anywhere (e.g., right-click → **Extract All** to your Desktop)

3. **Stop** the PostgreSQL service:
   - Press `Win + R`, type `services.msc`, press Enter
   - Scroll down and find **`postgresql-x64-18`**
   - Right-click it → **Stop**
   - Wait until the Status column goes blank (no longer says "Running")

4. **Run** `setup.exe` as Administrator:
   - Go to the extracted folder
   - Right-click `setup.exe` → **Run as administrator**
   - If Windows asks "Do you want to allow this app to make changes?" → click **Yes**
   - It will ask for your PostgreSQL installation path
   - Default is `C:\Program Files\PostgreSQL\18` — just press Enter if that's correct
   - Follow any remaining prompts

5. **Start** the PostgreSQL service back up:
   - Go back to Windows Services (`services.msc`)
   - Find **`postgresql-x64-18`**
   - Right-click it → **Start**
   - Wait until the Status column says "Running"

6. **Verify** the installation:
   - Open pgAdmin or psql and connect to your database (see [How to Connect](#️-how-to-connect-to-your-database-run-sql-commands))
   - Run these SQL commands one at a time:
   ```sql
   -- Check the extension is available (should return a row with 'timescaledb')
   SELECT * FROM pg_available_extensions WHERE name = 'timescaledb';

   -- Enable it on this database
   CREATE EXTENSION IF NOT EXISTS timescaledb;

   -- Verify it's enabled (should return a row showing the version number)
   SELECT extname, extversion FROM pg_extension WHERE extname = 'timescaledb';
   ```
   - If the last query returns a row like `timescaledb | 2.26.3`, you're good!

7. **Set up the database** — follow the SQL steps in the [Setting Up the Paid Database](#-setting-up-the-paid-database-when-ready) section above (they work for any database, not just "paid")

8. **Enable TimescaleDB in your API:**
   - Open the `.env` file for your API (e.g., `algotrader_v5.1_free/database-accessor-api/.env`)
   - Add or change: `USE_TIMESCALEDB=true`
   - Save and restart your API

---

### Linux VPS Installation (Ubuntu/Debian)

If your database is on a Linux server (e.g., Ubuntu on DigitalOcean, AWS EC2, etc.):

1. **Add the TimescaleDB package repository:**
   ```bash
   # Add TimescaleDB's official apt repository
   sudo sh -c "echo 'deb https://packagecloud.io/timescale/timescaledb/ubuntu/ $(lsb_release -cs) main' > /etc/apt/sources.list.d/timescaledb.list"
   
   # Import the repository signing key
   wget --quiet -O - https://packagecloud.io/timescale/timescaledb/gpgkey | sudo apt-key add -
   
   # Update package lists
   sudo apt update
   ```

2. **Install TimescaleDB for your PostgreSQL version:**
   ```bash
   sudo apt install timescaledb-2-postgresql-18
   ```

3. **Run the TimescaleDB setup tool:**
   ```bash
   sudo timescaledb-tune --pg-config=/usr/lib/postgresql/18/bin/pg_config
   ```
   - This will suggest optimized settings for your server's RAM and CPU
   - Type `y` and press Enter to accept each suggestion (or `n` to skip)
   - It automatically adds `shared_preload_libraries = 'timescaledb'` to `postgresql.conf`

4. **Restart PostgreSQL:**
   ```bash
   sudo systemctl restart postgresql
   ```

5. **Verify** the installation:
   ```bash
   # Connect to your database
   sudo -u postgres psql -d marketdata_prod_free
   ```
   Then run:
   ```sql
   -- Check the extension is available
   SELECT * FROM pg_available_extensions WHERE name = 'timescaledb';

   -- Enable it
   CREATE EXTENSION IF NOT EXISTS timescaledb;

   -- Verify
   SELECT extname, extversion FROM pg_extension WHERE extname = 'timescaledb';
   ```
   Type `\q` to exit psql when done.

6. **Set up the database** — follow the SQL steps in the [Setting Up the Paid Database](#-setting-up-the-paid-database-when-ready) section above

7. **Enable TimescaleDB in your API:**
   - Edit your `.env` file: `nano /path/to/your/api/.env`
   - Add or change: `USE_TIMESCALEDB=true`
   - Save (Ctrl+O, Enter) and exit (Ctrl+X)
   - Restart your API service

---

### If You DON'T Want TimescaleDB on a Machine

That's perfectly fine. The app works without it. Just:
- Don't install it
- Set `USE_TIMESCALEDB=false` in your `.env` (or just don't add the line — it defaults to `false`)
- The API works exactly as it did before, using the original SQL queries
- No features are lost — TimescaleDB only makes things faster, not different

---

## 🔮 Future Considerations

### 1. Retention Policy — Auto-Delete Old Data

If you don't need data older than X years (especially for expired options), TimescaleDB can auto-delete old chunks. This means the database will automatically drop (permanently delete) any chunks whose data is older than the specified interval.

To enable this, open pgAdmin or psql, connect to your database, and run:

```sql
-- Auto-delete candle data older than 3 years
SELECT add_retention_policy('candles', INTERVAL '3 years');
```

> [!CAUTION]
> **This permanently deletes data.** Once a chunk is dropped by the retention policy, those rows are gone forever. Make sure you have a backup (`pg_dump`) before enabling this, and only do it when you're certain you no longer need old data.

**When to do this:** When the database grows too large and you're sure old data isn't needed. You can change `'3 years'` to any interval (e.g., `'5 years'`, `'18 months'`).

### 2. 1-Second Data Support

When you move to 1-second candles:

- The current `1 day` chunk interval is already suitable (each day-chunk will hold ~22,500 rows per instrument at 1-sec resolution)
- Your existing `INSERT` logic doesn't need to change
- Your existing continuous aggregate `candles_1min` can just be redefined to pull from the 1-second view instead! Everything above 1-min stays exactly the same.

---

## 📁 Files Reference & Root `.sql` Files

Over the course of the TimescaleDB optimization, several `.sql` files were created in the master root directory. Most of these were one-off scripts and are no longer needed for daily operations, but some are useful for setting up the Paid Database.

| File | Purpose |
|---|---|
| `algotrader_v5.1_free/database-accessor-api/app/crud.py` | Dual-mode query logic (TimescaleDB + plain PG). |
| `algotrader_v5.1_free/database-accessor-api/.env` | `USE_TIMESCALEDB=true` |
| `algotrader_v5.1_paid/database-accessor-api/app/crud.py` | Same dual-mode code |
| `algotrader_v5.1_paid/database-accessor-api/.env` | `USE_TIMESCALEDB=false` (flip when ready) |
| `create_all_caggs_explicit.sql` | Creates all 8 timeframes of continuous aggregates perfectly aligned to 09:15:00. You will need this to instantly create the CAGGs when you set up the `marketdata_prod_paid` database. |
| `manual_compression.sql` | Script that forcefully compresses all old data across the raw table and continuous aggregates. Useful for a 4 PM Windows Task Scheduler / Cron job. |

---

## ❓ FAQ

**Q: Does TimescaleDB cost money?**  
A: No. The version we're using (community edition) is 100% free and open source.

**Q: Can I uninstall TimescaleDB?**  
A: Yes. Connect to your database via pgAdmin or psql (see [How to Connect](#%EF%B8%8F-how-to-connect-to-your-database-run-sql-commands)) and run:
```sql
-- First drop all continuous aggregates
DROP MATERIALIZED VIEW IF EXISTS candles_3min, candles_5min, candles_15min, candles_30min, candles_60min, candles_120min, candles_240min, candles_1440min;

-- Then drop the extension
DROP EXTENSION timescaledb CASCADE;
```
This converts hypertables back to regular tables. **Your data is preserved** — it just goes back to being a normal PostgreSQL table without chunks. But there's rarely a reason to do this — TimescaleDB only helps, never hurts.

**Q: Will my data be lost during conversion?**  
A: No. `migrate_data => true` moves all existing rows into chunks. We verified all 1,813,180 rows are intact.

**Q: What if PostgreSQL gets updated?**  
A: You may need to download a new TimescaleDB build matching the new PG version. Go to the [TimescaleDB releases page](https://github.com/timescale/timescaledb/releases), find the build that matches your new PG version (e.g., `timescaledb-postgresql-19-windows-amd64.zip` if you upgraded to PG 19), and re-run the installer. Your data and settings are preserved — you're just updating the DLL/library files.

**Q: Can I have different chunk sizes for different instruments?**  
A: No. All data in one hypertable shares the same chunk interval. But `1 day` works well for everything from options (30-day lifespan) to NIFTY cash (3-year continuous data).

**Q: How do I check if TimescaleDB is currently installed and working?**  
A: Connect to your database and run:
```sql
SELECT extname, extversion FROM pg_extension WHERE extname = 'timescaledb';
```
If it returns a row (e.g., `timescaledb | 2.26.3`), it's installed and active. If it returns zero rows, the extension is not enabled on that database.

**Q: I ran a SQL command and got an error. What do I do?**  
A: Read the error message carefully — PostgreSQL error messages are usually very descriptive. Common issues:
- `relation "candles" does not exist` → You're connected to the wrong database. Switch to `marketdata_prod_free`.
- `permission denied` → You're not connected as the `postgres` user. Reconnect with `-U postgres`.
- `extension "timescaledb" is not available` → TimescaleDB is not installed on this PostgreSQL instance. Follow the installation steps first.
