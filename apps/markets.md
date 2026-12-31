# Market Capsule

## Interface

- A menu-bar capsule rotating through watchlist symbols: name/ticker, price, percent change. Red for gains, green for losses (or switchable per user habit).
- Clicking opens the markets window: watchlist cards + sparklines, add/remove symbols.
- On narrow phone screens the capsule collapses; tap the app icon for details.

## Data

- Pull real quotes from an API, cached with ~5-minute refresh. On API failure, show the last cache labeled with its time — never invent prices.
- The watchlist is private user data (it can reveal holdings): examples use fictional symbols, and real watchlists never enter a public repository.
