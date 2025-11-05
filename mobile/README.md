# NeuroRobot Mobile (React Native / Expo)

A minimal mobile client to connect to the NeuroRobot ESP32 (BYB ESP32-S3) over WebSocket, send basic control commands, and view logs.

## Prerequisites
- Node.js 18+ and npm
- Expo CLI (optional): `npm i -g expo`
- iOS: Xcode + iOS Simulator (or Expo Go on your iPhone)
- Android: Android Studio + emulator (or Expo Go on your Android)

## Install & Run
```bash
cd mobile/NeuroRobotMobile
npm install
npm run ios    # or: npm run android, or: npm run web
```

If you use a physical phone, install Expo Go and scan the QR code from the terminal (LAN must be reachable).

## Connect to the Robot
1. Power the NeuroRobot and ensure the ESP32 is running firmware with a WebSocket server.
2. Join the robot's Wi‑Fi AP or ensure both phone and robot are on the same network.
3. Open the app:
   - Tab: Connect
   - Enter host (e.g., `192.168.4.1`) and port (often `81`)
   - Press Connect
4. Use the Message field to send raw commands or switch to the Control tab for quick buttons (forward/left/stop/right/backward).
5. View traffic in the Logs tab.

## Command Mapping
The default buttons send simple strings: `forward`, `left`, `stop`, `right`, `backward`.
Adjust them in `App.tsx` to match your firmware protocol.

## Notes
- This mobile app does not run MATLAB. MATLAB algorithms from `NeuroRobotToolbox/` would need to be re‑implemented (e.g., TypeScript) or hosted on a server; the app can call that server and forward motor/sensor messages to the robot.
- WebSocket is built-in to React Native/Expo. No extra dependency is required.

## Next Steps (Ideas)
- Persist connections and recent hosts
- Secure channels and auth
- Real-time telemetry charts
- Camera streaming view (MJPEG or WebRTC depending on firmware)
- Full brain design UI (requires substantial re‑implementation)

## Author
Dpehect — gurlekyunusemre2@gmail.com

