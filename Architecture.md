## Bird's Eye View

![](https://i.imgur.com/vbjMro0.png)

### Frontend

- [Vue.js(v3)](https://vuejs.org/)

### API

- Python 3.9+
- [FastAPI](https://fastapi.tiangolo.com/)

### Job queue

- [arq](https://arq-docs.helpmanual.io/)

### Database

- MySQL v8

### Storage

- [MinIO](https://min.io/)

### Headless Chromium

- [playwright-python](https://playwright.dev/python/)

### Pattern matching

- [YARA](https://virustotal.github.io/yara/)

### Others

- [iptoasn-webservice](https://github.com/jedisct1/iptoasn-webservice)

## Code map

### Backend

#### `app`

Fast API application and arq workers & tasks.

#### `app/api`

FastAPI API routers.

#### `app/arq`

arq settings and workers.

#### `app/core`

- Settings for FastAPI
- Setup (start app) and teardown (stop app) events handlers
- Exceptions for the app

#### `app/database`

Functions for Tortoise ORM.

#### `app/dataclasses`

Data Classes classes for the app.

Use Data Classes for data models which do not used in API schemas.

#### `app/factories`

Factory classes for building API schemas.

#### `app/models`

Tortoise ORM models.

#### `app/schemas`

Pydantic classes for API schemas.

#### `app/services`

Service classes for the app.

#### `app/tasks`

arq tasks.

#### `app/utils`

Utility functions for the app.

#### `tests`

pytest tests for the app.

### Frontend

#### `frontend`

Vue (v2) based SPA.
