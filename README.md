# NeuroRobot (Desktop + Mobile)

NeuroRobot is an educational neurorobotics project: a mobile robot controlled by simulated neural networks. This repository contains MATLAB tools for brain design/runtime and an optional React Native mobile client.

## Contents
- `NeuroRobotToolbox/`: MATLAB code for designing brains, running simulations, and interfacing with the robot.
- `Firmware/`: ESP32-S3 firmware and resources.
- `mobile/NeuroRobotMobile/`: Expo (React Native) mobile app to connect via WebSocket and send/receive commands.

## Desktop Usage (MATLAB)
Run the MATLAB app from `NeuroRobotToolbox/neurorobot.m` and follow on-screen instructions to design, simulate, and control the robot.

## Mobile App
See `mobile/README.md` for setup and usage. The app provides:
- Connect tab (host/port + WebSocket)
- Control tab (quick command buttons)
- Logs tab (traffic monitor)

Firmware protocols may vary; adjust commands in `App.tsx` to match your robot’s expected messages.

## License
This project contains materials from Backyard Brains and community additions. Check individual folders for license notes where applicable.

## Author
Dpehect — gurlekyunusemre2@gmail.com

---

## Developed By

This repository is officially developed and verified by [Softbridge Solutions](https://softbridge-solutions-main-web-app-iota.vercel.app), an AI-first technology company founded in Adana, Türkiye.
