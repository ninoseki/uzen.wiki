## ASGI server configuration

Uzen is built on FastAPI, Starlette and Uvicorn.

Please refer to [the official Uvicorn doc](https://www.uvicorn.org/) for learning how to configure the ASGI server.

## Application configuration 

Configuration should be stored in environment variables, or in a ".env".

### Configuration precedence

The order in which configuration values are read is:

- From an environment variable.
- From the ".env" file.

### Configuration items

#### General configuration

- **DEBUG**: Whether the app starts in debug mode or not. (default = False)
- **ENABLE_HTTPX_FALLBACK**: Whether fallback to [HTTPX](https://www.python-httpx.org/) when something goes wrong with Puppeteer to access a website or not. (default = True)

#### Logging configuration

- **LOG_FILE**: A path to the log file.
- **LOG_LEVEL**: A level of logging. 
- **LOG_BACKTRACE**: Whether the exception trace should display the variables values.

#### Database configuration

- **DATABASE_URL**: Database configuration in a URL form.
  - Format: `DB_TYPE://USERNAME:PASSWORD@HOST:PORT/DB_NAME?PARAM1=value&PARAM2=value`
  - e.g.:
    - SQLite: `sqlite:///data/db.sqlite`
    - MySQL: `mysql://myuser:mypass@db.host:3306/somedb`

#### Puppeteer configuration

In general, uzen automatically downloads a chromium executable and uses it.

You might interested in off-loading chromium related tasks because it consumes computing resources.

In such case, you can connect to external chromium by specifying the endpoint of it.

- **BROWSER_WS_ENDPOINT**: `wss://HOST/`

#### Example

```
DEBUG=False
ENABLE_HTTP_FALLBACK=True

LOG_FILE=/tmp/uzen.log
LOG_LEVEL=DEBUG
LOG_BACKTRACE=True

DATABASE_URL=mysql://root@127.0.0.1:3306/uzen

BROWSER_WS_ENDPOINT=wss://chrome.browserless.io/
```
