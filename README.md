# Google Chat Desktop for macOS

A native desktop application for Google Chat built with Electron, optimized for macOS ARM (Apple Silicon).

## Features

- Native macOS application
- Optimized for Apple Silicon (M1/M2/M3)
- Clean, native-feeling UI
- System menu integration
- Secure web browsing with proper isolation

## Installation

### Prerequisites
- Node.js 18+ 
- npm or yarn
- macOS 11+ (Big Sur or later)

### Build from Source

1. Install dependencies:
```bash
npm install
```

2. Run in development:
```bash
npm start
```

3. Build for macOS ARM:
```bash
npm run dist
```

The built application will be in the `dist` folder.

## Development

- `npm start` - Run the app in development mode
- `npm run build` - Build the app without packaging
- `npm run dist` - Build and package for distribution

## Security

The app uses:
- Context isolation for security
- Hardened runtime on macOS
- Proper entitlements for macOS security
- Secure partition for Google Chat data

## License

MIT