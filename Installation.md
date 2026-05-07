## Installation and Setup

The recommended way to get ORMI running is using Docker Compose, which handles all dependencies including the database.

### Quick Start with Docker

1. **Clone and navigate:**

```bash
git clone --recurse-submodules https://github.com/RMA-Robotics-Autonomous-Systems/ORMI.git
cd ORMI
```

2. **Start the application:**

```bash
docker-compose up -d
```

Application: `http://localhost:3000`
PostgreSQL: `localhost:5432`

> **Note:** For production, set a strong `NEXTAUTH_SECRET` in `docker-compose.yml`.

3. **Stop the application:**

```bash
docker-compose down
```

### Cloning with Submodules

This wiki is included as a git submodule. Make sure to clone with:

```bash
git clone --recurse-submodules <repo-url>
```

Or initialize if you've already cloned:

```bash
git submodule update --init --recursive
```
