## General configuration

- **DEBUG**: Whether the app starts in debug mode or not.

## Logging configuration

- **LOG_FILE**: A path to the log file.
- **LOG_LEVEL**: A level of logging. 
- **LOG_BACKTRACE**: Whether the exception trace should display the variables values.

## Database configuration

- **DATABASE_URL**: Database configuration in a URL form.
  - Format: `DB_TYPE://USERNAME:PASSWORD@HOST:PORT/DB_NAME?PARAM1=value&PARAM2=value`
  - e.g.:
    - SQLite: `sqlite:///data/db.sqlite`
    - MySQL: `mysql://myuser:mypass:pass@db.host:3306/somedb`

## Puppeteer configuration

In general, uzen automatically downloads a chromium executable and uses it.

You might interested in off-loading chromium related tasks because it consumes computing resources.

In such case, you can connect to external chromium by specifying the endpoint of it.

- **BROWSER_WS_ENDPOINT**: `wss://HOST/`

