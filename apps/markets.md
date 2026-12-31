# Market Capsule

## Interface

- A menu-bar capsule rotating through watchlist symbols: name/ticker, price, percent change. Red for gains, green for losses (or switchable per user habit).
- Clicking opens the markets window: watchlist cards + sparklines, add/remove symbols.
- On narrow phone screens the capsule collapses; tap the app icon for details.
- The capsule can be hidden entirely from Settings (menu-bar customization, see `specs/desktop.md`).

## Watchlist contents

- Stocks and indices (e.g. individual tickers, a broad index).
- **Cryptocurrencies** (BTC, ETH, SOL, …) as first-class watchlist entries, with one-tap quick-add for the common ones. Quote them against a fiat pair (e.g. BTC-USD) and validate the returned asset name/symbol before displaying — some quote APIs silently return a different instrument for an ambiguous ticker.

## Data

- Pull real quotes from an API, cached with ~5-minute refresh. On API failure, show the last cache labeled with its time; if a symbol has never loaded (common for crypto on stock-only quote channels), show "no data" plainly — never invent prices.
- The watchlist is private user data (it can reveal holdings): examples use fictional symbols, and real watchlists never enter a public repository.
