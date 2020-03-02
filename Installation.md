# Installation

```bash
git clone https://github.com/ninoseki/uzen
cd uzen
# Install dependencies for backend
pipenv install
# Install dependencies for frontend
cd frontend 
npm install
```

# Database initialization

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

Note that `APP_MODELS` is a customizable parameter.

Then run the following to create your application's database tables and perform the initial migration.

```bash
python init_db.py
```

# Deployment

```bash
# Build frontend assets
cd frontend
npm run build
# Start a server
cd ..
uvicorn uzen:app
```

Your application is running at: http://localhost:8000/ in your browser.