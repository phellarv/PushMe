# PushMe

Self-hosted push notifications without Firebase or any other third-party service. A Kotlin/Ktor server receives notifications over a REST API and delivers them in real time over WebSocket to an Android app.

This repository ties the two parts together as Git submodules.

## Repositories

| Repository | Description |
|------------|-------------|
| [PushMe-Server](https://github.com/phellarv/PushMe-Server) | Kotlin/Ktor push notification server |
| [PushMe-App](https://github.com/phellarv/PushMe-App) | Android client |

Each repository's README covers setup and usage.

## Cloning

```bash
git clone --recurse-submodules https://github.com/phellarv/PushMe.git
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```
