# Minecraft Velocity Proxy Network

A setup for linking several Minecraft servers behind one [Velocity](https://papermc.io/software/velocity) proxy, so players join one address and move between servers with `/server <name>`.

```
                 players
                    │  :25565 (the only forwarded port)
              ┌─────▼─────┐
              │ Velocity  │  proxy, modern forwarding
              └──┬─────┬──┘
     127.0.0.1:25566   127.0.0.1:25567
          ┌──────▼┐   ┌▼──────┐
          │ Lobby │   │ Games │  Paper servers
          └───────┘   └───────┘
```

The backend servers only listen on localhost, and Velocity forwards each player's identity to them with a shared secret. So only the proxy is exposed to the internet, which is how production server networks are usually set up. The Games server is where [PleiadesPVP](https://github.com/chillinturt/PleiadesPVP) runs.

## Setup

Written for Minecraft 1.21.10 and Java 21.

### 1. Java and server jars

Edit the `start.bat` in each folder (`Velocity`, `Lobby`, `Games`) to point at your Java install, for example `jdk21.0.9_10\bin\java.exe`.

Download the jars from [papermc.io](https://papermc.io) and put `velocity.jar` in `Velocity`, and `paper.jar` in `Lobby` and `Games`.

### 2. Velocity

1. Run `Velocity/start.bat` once to generate the config files.
2. In `velocity.toml`:
   - Set `player-info-forwarding-mode = "modern"`.
   - Under `[servers]`, delete `minigames`, rename `factions` to `games`, and set:
     ```toml
     lobby = "127.0.0.1:25566"
     games = "127.0.0.1:25567"
     ```
     Add more servers on new ports the same way.
   - Delete every entry under `[forced-hosts]`.
3. Copy the contents of `forwarding.secret` for the next step.

### 3. Lobby

1. Run `Lobby/start.bat`, set `eula=true` in `eula.txt`, and restart.
2. In `server.properties`, set `online-mode=false` and `server-port=25566`. (The proxy handles authentication.)
3. In `config/paper-global.yml`, under `velocity:`:
   ```yaml
   enabled: true
   online-mode: true
   secret: "PASTE_FORWARDING_SECRET_HERE"
   ```

### 4. Games

Copy the contents of `Lobby` into `Games`, then set `server-port=25567` in its `server.properties`.

### 5. Run it

Run `start.bat` in `Velocity`, `Lobby` and `Games`, then join on the Velocity port (usually 25565). You'll land in the lobby. Use `/server games` to switch.
