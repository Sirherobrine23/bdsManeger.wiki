# Which is?

with a simple node module We can send commands and manage a large part of the server.

In this version of this document, the node module is not yet perfect but resolving most of the long lines for just one context with `require ('bds_maneger_api')`.

Simple commands are included such as sending commands to the server, backing up maps, and getting versions or downloading them.

some variables are included in the module to standardize the location between operating systems, in addition to being able to locate the module without having to keep placing the directory every time.


## Commands

```javascript
const {home, system, server_dir, electron, command, backup, kill, download, date, detect} = require('@the-bds-maneger/core').
```

- home: User directory

- system: Which system is

- server_dir: server directory

- electron: is being used in electron

- command: send commands to the Server

- backup: create backups of the worlds

- kill: kill servers that have not been closed

- download: download any version of the Minecraft server

- date: dates

- detect: detect if there is a server before starting bds maneger