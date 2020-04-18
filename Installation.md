## Deploy to Heroku

The easiest way to try Uzen is deploying it on Heroku. It works on Heroku free dyno.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/ninoseki/uzen)

## Install with Docker

```bash
git clone https://github.com/ninoseki/uzen
docker build -t uzen .
docker run -i -d -p 8000:8000 uzen
```

Your application is running at: http://localhost:8000/ in your browser.

## Manual install

```bash
git clone https://github.com/ninoseki/uzen
cd uzen
# Install dependencies for backend
pipenv install
# Install dependencies for frontend
cd frontend 
npm install
```

### Deployment

Copy `.env.sample` over to `.env` and edit the parameters to match your environment.

```
# Debug
DEBUG=False

# Logging
LOG_FILE=/tmp/uzen.log
LOG_LEVEL=INFO
LOG_BACKTRACE=True

# Database
## SQLite
DATABASE_URL=sqlite:////tmp/uzen.db
## MySQL
DATABASE_URL=mysql://myuser:mypass:pass@db.host:3306/somedb
```

Please check [Configuration](https://github.com/ninoseki/uzen/wiki/Configuration) for more details.

The database will be initialized when the app is started.

```bash
# Build frontend assets
cd frontend
npm run build
# Start a server
cd ..
uvicorn uzen:app
```

Your application is running at: http://localhost:8000/ in your browser.