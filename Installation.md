## Installation and Setup

The recommended way to get ORMI running is using Docker Compose, which handles all dependencies including the database.

### Quick Start with Docker

1. **Clone and navigate:**

```bash
git clone --recurse-submodules https://github.com/RMA-Robotics-Autonomous-Systems/ORMI.git
cd ORMI
```

2. **Create `.env` file in `apps/web`:**

```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=__YOUR__SUPER__MAGNIFICIENT__SECRET__
DATABASE_URL=postgresql://ormi_user:ormi_password@postgres:5432/ormi_db
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

3. **Start the application:**

```bash
docker-compose up -d
```

Application: `http://localhost:3000`
PostgreSQL: `localhost:5432`

4. **Stop the application:**

```bash
docker-compose down
```

### Local Development Setup

For local development without Docker, see [Development Setup](Development-Setup).

### Cloning with Submodules

This wiki is included as a git submodule. Make sure to clone with:

```bash
git clone --recurse-submodules <repo-url>
```

Or initialize if you've already cloned:

```bash
git submodule update --init --recursive
```
