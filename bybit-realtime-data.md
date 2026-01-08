# Collecting Live Bybit Market Data Without API Keys

This guide documents practical ways to collect live Bybit market data from public web sources without using authenticated REST API keys.

## 1. Understand the data sources
- **Public WebSocket endpoints**: Bybit exposes public channels for trades, order books, tickers, and funding without authentication. These are the same feeds the web UI uses.
- **Public web pages**: Pages such as the Bybit Markets and instrument detail pages stream data over WebSockets; the endpoints can be inspected with browser developer tools.

> Always review Bybit's Terms of Service and robots.txt before scraping, and respect any usage limitations.

## 2. Discover the WebSocket endpoints
1. Open the Bybit web trading interface in a browser.
2. Use **Developer Tools → Network → WS** to capture the WebSocket URLs and subscription messages (e.g., `wss://stream.bybit.com/v5/public/spot`).
3. Note the channels (e.g., `publicTrade`, `orderbook.50`, `tickers`) and required parameters such as symbol lists.

## 3. Subscribe to live channels
Use a WebSocket client (no API key required) to subscribe to public streams. Example in Python:

```python
import gzip
import json
import time
import websocket

WS_URL = "wss://stream.bybit.com/v5/public/spot"

subscriptions = [
    {"op": "subscribe", "args": ["publicTrade.BTCUSDT", "orderbook.50.BTCUSDT"]},
]

def on_message(ws, message):
    # Bybit sends gzip-compressed frames; decompress if needed
    if isinstance(message, (bytes, bytearray)):
        message = gzip.decompress(message).decode()
    payload = json.loads(message)
    print(payload)

def on_open(ws):
    for sub in subscriptions:
        ws.send(json.dumps(sub))

while True:
    ws = websocket.WebSocketApp(
        WS_URL,
        on_open=on_open,
        on_message=on_message,
    )
    ws.run_forever(ping_interval=20, ping_timeout=10)
    time.sleep(2)  # simple reconnect backoff
```

Notes:
- Switch `WS_URL` to `wss://stream.bybit.com/v5/public/linear` or `/inverse` for derivatives.
- Channels typically send snapshots followed by deltas; apply updates in order to maintain accurate books.

## 4. Store data into a database
1. Create a schema for the entities you want (e.g., trades, order book updates, funding).
2. In the `on_message` callback, normalize messages into rows and insert them into a database like PostgreSQL or ClickHouse.
3. Use batch inserts and write-ahead queues (e.g., Kafka, Redis Streams) if throughput is high.

## 5. Handle resilience
- Implement auto-reconnect with exponential backoff.
- Track sequence numbers to detect gaps; on gaps, resubscribe and rebuild state from the next snapshot.
- Rotate log files and monitor disk usage because order book deltas can be large.

## 6. Supplement with public HTTP resources (optional)
- Some Bybit web pages expose precomputed snapshots (e.g., ticker lists) via unauthenticated JSON endpoints. Use `curl` or `requests` to collect these as fallbacks.
- Combine periodic HTTP snapshots with WebSocket deltas to rebuild any missing intervals.

## 7. Validate and monitor
- Compare captured prices with secondary sources (e.g., TradingView widgets) to detect drift.
- Add metrics for message lag, reconnect counts, and insert latency to ensure the pipeline stays healthy.

Following these steps allows you to build a live Bybit market data database using publicly available WebSocket feeds and web resources without authenticated APIs.
