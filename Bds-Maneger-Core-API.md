# Bds Maneger Core API

The Bds Maneger Core API is a small express application with a set of routes pre-defined by the Project.

For project compatibility reasons the API exports the express `app` for integration of new routes into express.

It also comes pre-configured with some middleware:

- `express-rate-limit`
- `body-parser`
- `express-fileupload`
- `express-prettify`
- `cors`

## Default routes:

- `/v2` and `/v2/*` to inform to user was `/v2` route is moved to root routes
- `/bds/info`, `/bds` and `/`
- `/bds/info/server`
- `/bds/info/server/whitelist`
- `/bds/download_server`
- `/bds/save_settings`
- `/bds/bridge`
- `/players`
- `/players/kick`
- `/players/ban`
- `/players/op`
- `/players/deop`
- `/players/say`
- `/players/tp`