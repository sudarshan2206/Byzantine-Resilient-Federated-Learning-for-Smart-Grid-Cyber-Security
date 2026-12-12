# AISG Security Operations Center Dashboard

A professional web-based dashboard for a cyber-security and fault detection system using Distributed Learning to monitor Relay Health with Krum's Defense against Byzantine Attacks.

## Features

- **Network Topology**: Visual representation of 13 bus/node system with real-time status
- **Federated Learning Status**: Monitor distributed learning rounds, accuracy, precision, recall, and loss
- **Security Logs**: Real-time security event logging with filtering capabilities
- **Relay Health Monitor**: Detailed analytics for voltage, thermal, and latency metrics
- **Byzantine Defender**: Krum's defense mechanism visualization with:
  - Defense sensitivity control
  - Byzantine node simulator
  - Euclidean distance calculations
  - Intelligent controller logs
- **Live Attack Monitor**: Real-time Byzantine attack detection with pulsing animations

## Tech Stack

- **React 18** with TypeScript
- **Tailwind CSS** for styling
- **Lucide React** for icons
- **Recharts** for real-time monitoring graphs
- **Vite** for build tooling

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
```

## Project Structure

```
src/
├── components/
│   ├── Dashboard.tsx          # Main dashboard layout
│   ├── AttackMonitor.tsx     # Live attack status monitor
│   ├── ByzantineDefender.tsx # Krum defense visualization
│   ├── FederatedLearningStatus.tsx # FL metrics and charts
│   ├── NetworkTopology.tsx    # 13-node network visualization
│   ├── RelayHealthMonitor.tsx # Health analytics with charts
│   └── SecurityLogs.tsx       # Security event logs
├── services/
│   └── api.ts                 # API service (simulates ML backend)
├── types/
│   └── index.ts               # TypeScript type definitions
├── App.tsx                    # Root component
├── main.tsx                   # Entry point
└── index.css                  # Global styles
```

## UI Features

- **SOC Aesthetic**: Dark mode with high-contrast safety colors
  - Neon Green (#00ff41) for Healthy status
  - Red (#ff0040) for Attack Detected
  - Amber (#ffb800) for Fault conditions
- **Glassmorphism**: Translucent cards with backdrop blur
- **Responsive Layout**: Works on desktop and tablet devices
- **Monospace Font**: Technical data displayed in Courier New
- **Real-time Updates**: 2-second refresh intervals for live data

## ML Model Integration

The dashboard integrates with the ML model logic from `AISG_EL.ipynb`:

- **Federated Learning**: Simulates FedAvg aggregation with multiple clients
- **Krum's Defense**: Implements Byzantine attack mitigation
- **Attack Scenarios**: Supports noise injection, bias injection, and scaled attacks
- **Relay Health**: Monitors voltage phases (A, B, C), thermal, and latency metrics

## Usage

1. **Network Topology**: View and select nodes to see detailed information
2. **Federated Learning**: Monitor training progress and performance metrics
3. **Security Logs**: Filter and review security events
4. **Relay Health**: Select a node to view detailed health analytics
5. **Krum Defense**: 
   - Adjust defense sensitivity
   - Simulate Byzantine attacks
   - View Euclidean distance calculations
   - Read intelligent controller explanations

## Development

The API service (`src/services/api.ts`) simulates the backend ML model. To integrate with a real backend:

1. Replace the `apiService` methods with actual API calls
2. Update the data structures to match your backend response format
3. Adjust the update intervals as needed

## License

This project is part of the AISG (AI Security Grid) system for cyber-security and fault detection.
