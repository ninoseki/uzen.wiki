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

### Database initialization

Copy `.env.sample` over to `.env` and edit the parameters to match your environment.

```
# Debug
DEBUG=False

# Logging
LOG_FILE=/tmp/uzen.log
LOG_LEVEL=INFO
LOG_BACKTRACE=True

# Database
DATABASE_URL=sqlite:////tmp/uzen.db
# Do not change
APP_MODELS=uzen.models,
```

Note that `APP_MODELS` is not a customizable parameter.

Then run the following to create your application's database tables and perform the initial migration.

```bash
alembic upgrade head
```

### Deployment

```bash
# Build frontend assets
cd frontend
npm run build
# Start a server
cd ..
uvicorn uzen:app
```

Your application is running at: http://localhost:8000/ in your browser.