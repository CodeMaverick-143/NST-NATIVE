# NST_Native

NST_Native is a high-fidelity web-based playground for React Native, designed to provide an instant, zero-setup development environment for students and researchers at Newton School of Technology.

Unlike traditional web editors, this platform leverages **React Native for Web** and **Sandpack** to compile and render React Native primitives directly in the browser, offering a valid logic testing ground that mirrors native behavior.

## Project Overview

This tool was built to solve the "Hardware Barrier" in mobile development education. It allows students to write valid React Native code (View, Text, Flexbox, State) and see the output immediately without requiring Android Studio, Xcode, or high-performance laptops.

**Key Features:**
- **Zero-Latency Preview:** Uses client-side bundling (no server queues).
- **Native Syntax Support:** Supports standard React Native primitives (`<View>`, `<Text>`) mapped to web DOM elements.
- **Terminal Integration:** Real-time log interception for `console.log` debugging.
- **Responsive Simulation:** Built-in viewport controls to test layouts against iPhone and Android screen dimensions.

## Architecture

The project utilizes a modern client-side stack to ensure low operational costs and high scalability.

- **Core Engine:** `@codesandbox/sandpack-react` (Client-side bundler)
- **Runtime:** `react-native-web` (Native-to-Web primitive mapping)
- **Terminal:** `xterm.js` (Web-based terminal emulator)
- **Editor:** `monaco-editor` (VS Code equivalent editor experience)
- **Framework:** Next.js (App Router)

## Limitations & Compatibility

This environment is an **educational simulator**, not a full device emulator. It is optimized for learning UI patterns, state management, and business logic.

- **Supported:**
  - Flexbox Layouts & Styling
  - React Hooks (`useState`, `useEffect`)
  - Navigation (`react-navigation`)
  - Network Requests (`fetch`, `axios`)
  - Basic Sensors (Geolocation, Camera via Web APIs)

- **Not Supported:**
  - Native OS specific modules (Bluetooth, Low-level File System)
  - Background Tasks & Push Notifications
  - Native Gestures (Pan/Pinch) are approximated using web events.

## Getting Started

Follow these instructions to set up the project locally for development or contribution.

### Prerequisites

- Node.js (v18.0.0 or higher)
- npm or yarn

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/CodeMaverick-143/NST-NATIVE.git
   ```

2. Navigate to the project directory:
   ```bash
   cd NST_Native
   ```

3. Install dependencies:
   ```bash
   npm install
   ```

4. Start the development server:
   ```bash
   npm run dev
   ```

5. Open your browser and navigate to `http://localhost:3000`.

## Usage Guide

1. **Editor:** Write standard React Native code in the left panel. The entry file is `App.js`.
2. **Preview:** The right panel updates automatically. Toggle "Auto-Run" to control compilation timing.
3. **Console:** Use the bottom terminal pane to view build errors and `console.log` outputs.
4. **Dependencies:** Add external packages by updating the `package.json` definition in the editor settings.

## Contributing

This is an institutional project. Pull requests are welcome for bug fixes and feature enhancements aligned with the academic curriculum.

1. Fork the project.
2. Create your feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.
