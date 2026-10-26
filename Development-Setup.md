## Development Setup

Set up the ORMI application for local development.

### Prerequisites

- Node.js 18+
- Bun 1.4 or newer (package manager)
- PostgreSQL 14+ (or use Docker)
- Git

### Quick Setup

1. **Clone repository with submodules:**

```bash
git clone --recurse-submodules https://github.com/RMA-Robotics-Autonomous-Systems/ORMI.git
cd ORMI
```

2. **Install dependencies:**

```bash
bun install
```

3. **Setup environment:**

Create `apps/web/.env`:

```env
# Authentication
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=dev-secret-change-in-production

# Database
DATABASE_URL=postgresql://ormi_user:ormi_password@localhost:5432/ormi_db

# Public
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_ENABLE_OFFLINE_MODE=false
```

4. **Setup database:**

```bash
cd apps/web
bun run prisma migrate dev
```

5. **Start development server:**

```bash
bun run dev
```

Visit `http://localhost:3000`

### Database with Docker

If PostgreSQL isn't installed locally:

```bash
docker run -d \
  --name postgres-ormi \
  -e POSTGRES_USER=ormi_user \
  -e POSTGRES_PASSWORD=ormi_password \
  -e POSTGRES_DB=ormi_db \
  -p 5432:5432 \
  postgres:15
```

### Project Structure

```
apps/
  └─ web/           # Next.js application
packages/
  ├─ ormi-core/    # Core framework
  ├─ ormi-plugins/ # Plugin infrastructure
  ├─ ui/           # UI components
  └─ utils/        # Utilities
plugins/
  └─ ormi-*/       # Plugin implementations
```

### Available Scripts

```bash
# Development
bun run dev              # Start dev server
bun run build            # Build for production
bun run lint             # Run ESLint
bun run typecheck        # TypeScript check
bun run test             # Run tests

# Monorepo (root)
bun run lint             # Lint all packages
bun run typecheck        # Type check all packages
bun run docs:generate    # Generate TypeDoc
```

### Turborepo

Build orchestration uses Turborepo:

```bash
bun run lint    # Runs lint in all packages (cached)
bun run build   # Builds all packages
```

### Pre-commit Hooks

Automated checks run on commit:

```bash
# Prettier formatting
# Console.log detection
# .only() detection
# Merge conflict detection
```

### Git Submodules

The wiki is included as a submodule:

```bash
# Update submodule
git submodule update --init --recursive

# Push changes to wiki
cd apps/web/content/docs
git push

# Or from root
git push --recurse-submodules=on-demand
```

### Troubleshooting

**Port 3000 already in use:**

```bash
lsof -i :3000
kill -9 <PID>
```

**Database connection failed:**

```bash
# Check PostgreSQL is running
psql -U ormi_user -d ormi_db -h localhost
```

**Node modules issues:**

```bash
bun install --force
```

**Submodule not cloned:**

```bash
git submodule update --init --recursive
```

### Next Steps

- [Creating a Plugin](Creating-a-Plugin)
- [Plugin System](Plugin-System)
- [Data Flow](Data-Flow)
