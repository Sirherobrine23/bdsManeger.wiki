# What is this NodeJS module?

with a simple node module We can send commands and manage a large part of the server.

In this version of this document, the node module is not yet perfect but resolving most of the long lines for just one context with `require ("@the-bds-maneger/core")`.

Simple commands are included such as sending commands to the server, backing up maps, and getting versions or downloading them.

And now the new versions are coming several REST implementations to see the players online on the server, check if the server is running, in addition to asking for the server to be updated.

some variables are included in the module to standardize the location between operating systems, in addition to being able to locate the module without having to keep placing the directory every time.

## Telegram Bot

Our Telegram bot is getting more and more distant from the new versions, it ended up getting out of date with our platform and that sucks, in the not too distant future it will be necessary to use a Docker Image to use the Bds Maneger Core Telegram Bot to start your bot.

## Commands

```javascript
const {home, system, server_dir, rest, command, backup, kill, download, date, detect} = require('@the-bds-maneger/core').
```

- home: User directory

- system: Which system is

- server_dir: server directory

- rest: Activate a powerful REST API, in which you interact directly with the server and Bds Maneger Core.

- command: Send commands to the Server

- backup: Create backups of the worlds

- kill: Kill servers that have not been closed

- download: Download any version of the Minecraft server

- date: Get multiple date formats in Bds Maneger Core

- detect: Verify that the Minecraft server is running in the background.