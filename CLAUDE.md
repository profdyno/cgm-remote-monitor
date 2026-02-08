# CLAUDE.md - Nightscout CGM Remote Monitor

## Project Overview

Nightscout (CGM-Remote-Monitor) is a web-based Continuous Glucose Monitor (CGM) system that allows caregivers to remotely view a patient's glucose data in real-time. It reads CGM data from MongoDB and displays it with trend predictions and alarms.

- **License:** AGPL-3
- **Node.js:** >=0.10, <0.12 (legacy)
- **Database:** MongoDB

## Quick Reference

```bash
# Install dependencies (also runs bower install via postinstall)
npm install

# Run the server
npm start              # or: node server.js

# Run tests (requires local MongoDB)
npm test               # or: make test
```

## Build & Test Commands

### Running Tests

Tests use **Mocha** with **Supertest** and **Should.js** assertions. They require a running MongoDB instance.

```bash
# Run tests (TAP reporter)
make test

# The Makefile sets these env vars for tests:
#   MONGO_CONNECTION=mongodb://localhost/test_db
#   CUSTOMCONNSTR_mongo_collection=test_sgvs
#   CUSTOMCONNSTR_mongo_settings_collection=test_settings
```

Test files are in `tests/`:
- `tests/api.entries.test.js` — Entries REST API tests
- `tests/security.test.js` — API authentication/authorization tests
- `tests/fixtures/` — Test data (JSON, TSV fixtures and loader)

### Coverage

```bash
make coverhtml          # HTML coverage report → tests/coverage.html
make travis-cov         # Travis CI coverage reporter
make coveralls          # LCOV coverage for Coveralls
```

### CI

Travis CI is configured (`.travis.yml`) to test on Node 0.10 and 0.11 with MongoDB service.

## Architecture

### Entry Point

`server.js` — Loads config, connects to MongoDB, sets up Express + Socket.IO, mounts API at `/api/v1`.

### Directory Structure

```
server.js                  # Main entry point
env.js                     # Environment/config loader
lib/
  api/                     # REST API (Express routers)
    index.js               # Main API router
    entries/               # /entries endpoints
    treatments/            # /treatments endpoints
    settings/              # /settings endpoints
    devicestatus/          # /devicestatus endpoints
    experiments/           # /experiments endpoints (auth-protected)
    status.js              # /status endpoint
  middleware/              # Express middleware
    index.js               # Middleware setup
    verify-token.js        # API secret auth (SHA1-based)
    send-json-status.js    # JSON error responses
    require-ssl.js         # HTTPS enforcement
  storage.js               # MongoDB connection wrapper
  entries.js               # SGV entries data module
  treatments.js            # Treatments data module
  devicestatus.js          # Device status data module
  settings.js              # Settings/profiles data module
  websocket.js             # Socket.IO real-time updates
  pebble.js                # Pebble smartwatch endpoint
  pushover.js              # Pushover notification integration
  utils.js                 # Utility functions
  constants.json           # App constants (HTTP codes, limits)
static/                    # Frontend assets
  js/
    client.js              # Main AngularJS app
    ui-utils.js            # UI utility functions
  css/, images/, audio/    # Static resources
tests/                     # Test files
  fixtures/                # Test data
bin/                       # Shell scripts for data operations
```

### Technology Stack

- **Backend:** Express 4.x, MongoDB driver, Socket.IO 0.9.x
- **Frontend:** AngularJS 1.3, D3.js 3.4, jQuery 2.1, Bootstrap 3.2
- **Frontend deps:** Managed via Bower (`bower.json`, installed to `static/bower_components/`)
- **Notifications:** Pushover
- **Real-time:** Socket.IO (XHR polling transport)

### Module Pattern

Server modules follow a factory pattern:

```javascript
// Typical module: export a function that takes config/dependencies
module.exports = function(collection, store, pushover) {
  // ... return API or storage interface
};
```

### API Structure

Base path: `/api/v1/`

| Endpoint | Methods | Auth Required | Description |
|---|---|---|---|
| `/entries` | GET, POST | POST only | SGV glucose entries |
| `/entries/current` | GET | No | Latest single entry |
| `/treatments` | GET, POST | POST only | Medical treatments |
| `/settings/:alias` | GET, POST, PUT, DELETE | Writes only | User profiles |
| `/devicestatus` | GET, POST | No | Uploader device status |
| `/status` | GET | No | System status |
| `/experiments/test` | GET | Yes | Auth-protected test |

Supported response formats: `.json`, `.csv`, `.tsv`, `.txt`, `.svg`, `.png`

### Authentication

- `API_SECRET` env var is SHA1-hashed to produce an auth token
- Minimum passphrase length: 12 characters (enforced at startup)
- Token sent via `api-secret` HTTP header or URL parameter
- Unauthenticated write requests return HTTP 401

## Configuration

All config is in `env.js`. Key environment variables:

| Variable | Default | Description |
|---|---|---|
| `PORT` | 1337 | HTTP server port |
| `MONGO_CONNECTION` | — | MongoDB connection URI |
| `MONGO_COLLECTION` | entries | SGV data collection |
| `MONGO_SETTINGS_COLLECTION` | settings | Settings collection |
| `MONGO_TREATMENTS_COLLECTION` | treatments | Treatments collection |
| `MONGO_DEVICESTATUS_COLLECTION` | devicestatus | Device status collection |
| `API_SECRET` | — | Auth passphrase (min 12 chars) |
| `DISPLAY_UNITS` | mg/dl | Glucose display units |
| `NIGHTSCOUT_STATIC_FILES` | ./static/ | Static file directory |
| `ENABLE` | — | Feature flags (space-separated) |
| `PUSHOVER_API_TOKEN` | — | Pushover API token |
| `PUSHOVER_USER_KEY` | — | Pushover user/group key |

Azure uses `CUSTOMCONNSTR_` prefix for environment variables (handled automatically in `env.js`).

`database_configuration.json` can override MongoDB settings as a fallback.

## Code Conventions

- All server-side JS files use `'use strict';` at the top
- No formal linter configured — maintain consistency with existing style
- Callbacks follow Node.js convention: `function(err, result)`
- MongoDB operations use the native driver (not Mongoose)
- Express routers are mounted as sub-apps
- Tests use `should.js` assertion style: `value.should.equal(expected)`

## Deployment

- **Heroku:** `Procfile` configured (`web: node server.js`), uses mongolab addon
- **Azure:** `deploy.sh` with KUDU deployment, uses `CUSTOMCONNSTR_` env prefix
- **Vagrant:** `Vagrantfile` with Ubuntu precise64, private network at 192.168.33.10

## Files to Never Commit

Per `.gitignore`: `*.env`, `node_modules/`, `bower_components/`, `.vagrant`, IDE files (`.idea/`, `*.iml`). Never commit files containing `API_SECRET` or database credentials.
