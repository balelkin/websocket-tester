# WebSocket Tester

A simple tool for testing Socket.IO connections and monitoring real-time events.

## Features

- Connect to two different Socket.IO endpoints simultaneously
- Monitor `tickerUpdate` and `ticker-crypto` events separately
- Filter events by type
- Configurable connection settings (URL, path, namespace)
- Shareable configuration links
- Newest messages appear at the top with animation
- Real-time connection status indicators

## Usage

1. Open the tester in your browser
2. Set your Socket.IO server URL, path, and namespace
3. Click "Connect" to establish connections
4. View incoming events in the log panel
5. Use the tabs to filter specific event types

## URL Parameters

You can configure the connections using URL parameters:

- `tickerUrl`: URL for the ticker connection
- `tickerPath`: Socket.IO path for ticker
- `tickerNamespace`: Namespace for ticker
- `cryptoUrl`: URL for crypto connection
- `cryptoPath`: Socket.IO path for crypto
- `cryptoNamespace`: Namespace for crypto

Example: `index.html?tickerUrl=https://example.com&tickerPath=/socket.io`

## Development

This is a standalone HTML file with vanilla JavaScript, no build steps required.

## License

MIT
