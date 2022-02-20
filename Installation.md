## Install with Docker

```bash
git clone https://github.com/ninoseki/uzen
cd uzen

mv .env.sample .env
# edit .env and change "CHANGE_ME".
# see https://github.com/ninoseki/uzen/wiki/Configuration for more details
vim .env

docker-compose up -d
```

Your application is running at: http://localhost:8000/ in your browser.
