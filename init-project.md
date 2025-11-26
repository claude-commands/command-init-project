---
argument-hint: "<name> [--type=node|go|python|rust]"
description: "Initialize new project with best practices"
model: claude-opus-4-5-20251101
allowed-tools: ["Bash", "Read", "Write", "Edit", "Glob", "Grep", "AskUserQuestion"]
---

**If `$ARGUMENTS` is empty or not provided:**

Initialize a new project with best practices and tooling.

**Usage:** `/init-project <name> [options]`

**Examples:**

- `/init-project my-app` - Interactive project setup
- `/init-project my-api --type=node` - Node.js project
- `/init-project my-service --type=go` - Go project
- `/init-project my-cli --type=rust` - Rust project
- `/init-project my-app --template=react` - Use specific template

**Workflow:**

1. Gather project requirements
2. Create directory structure
3. Initialize package manager and dependencies
4. Set up linting, formatting, and testing
5. Configure git and CI/CD
6. Generate documentation scaffolding

Please provide a project name.

---

**If `$ARGUMENTS` is provided:**

Initialize project with specified name and options.

## Configuration

Parse arguments:

- **Name**: Project directory name
- **--type**: Language/runtime (node, go, python, rust, etc.)
- **--template**: Specific template (react, express, cli, lib)
- **--no-git**: Skip git initialization
- **--minimal**: Minimal setup without extras

## Steps

### 1. Gather Requirements

If type not specified, ask:

```text
Project Setup

Name: my-app

What type of project?

1. Node.js (TypeScript)
2. Node.js (JavaScript)
3. Go
4. Python
5. Rust
6. Other

Select [1-6]:
```

Follow-up questions based on type:

```text
Node.js Project Configuration

What kind of project?

1. Web API (Express/Fastify)
2. React Application
3. CLI Tool
4. Library/Package
5. Full-stack (Next.js)

Select [1-5]:
```

### 2. Create Directory Structure

**Node.js (TypeScript API):**

```bash
mkdir -p my-app/{src,tests,docs}
mkdir -p my-app/src/{routes,services,utils,types,middleware}
```

```text
my-app/
├── src/
│   ├── index.ts
│   ├── routes/
│   ├── services/
│   ├── middleware/
│   ├── utils/
│   └── types/
├── tests/
├── docs/
├── .github/
│   └── workflows/
├── package.json
├── tsconfig.json
├── .eslintrc.js
├── .prettierrc
├── .gitignore
└── README.md
```

**Go:**

```bash
mkdir -p my-app/{cmd,internal,pkg,api,tests}
mkdir -p my-app/internal/{handlers,services,models}
```

```text
my-app/
├── cmd/
│   └── my-app/
│       └── main.go
├── internal/
│   ├── handlers/
│   ├── services/
│   └── models/
├── pkg/
├── api/
├── tests/
├── .github/
│   └── workflows/
├── go.mod
├── .golangci.yml
├── Makefile
├── .gitignore
└── README.md
```

**Python:**

```bash
mkdir -p my-app/{src/my_app,tests,docs}
```

```text
my-app/
├── src/
│   └── my_app/
│       ├── __init__.py
│       └── main.py
├── tests/
│   ├── __init__.py
│   └── test_main.py
├── docs/
├── .github/
│   └── workflows/
├── pyproject.toml
├── .pre-commit-config.yaml
├── .gitignore
└── README.md
```

### 3. Initialize Package Manager

**Node.js:**

```bash
cd my-app
npm init -y

# Update package.json
npm pkg set name="my-app"
npm pkg set version="0.1.0"
npm pkg set type="module"
npm pkg set main="dist/index.js"
npm pkg set scripts.build="tsc"
npm pkg set scripts.dev="tsx watch src/index.ts"
npm pkg set scripts.test="vitest"
npm pkg set scripts.lint="eslint src/"
npm pkg set scripts.format="prettier --write ."
```

**Go:**

```bash
cd my-app
go mod init github.com/user/my-app
```

**Python:**

```bash
cd my-app
# Create pyproject.toml with project metadata
```

**Rust:**

```bash
cargo new my-app
cd my-app
```

### 4. Install Dependencies

**Node.js (TypeScript API):**

```bash
# Core
npm install express dotenv

# Dev dependencies
npm install -D typescript tsx vitest @types/node @types/express
npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin
npm install -D prettier eslint-config-prettier
```

**Go:**

```bash
# Common dependencies
go get github.com/go-chi/chi/v5
go get github.com/joho/godotenv
go get go.uber.org/zap
```

**Python:**

```bash
# Using uv or pip
uv init
uv add fastapi uvicorn
uv add --dev pytest ruff mypy
```

### 5. Configure Tooling

**TypeScript (tsconfig.json):**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

**ESLint (.eslintrc.js):**

```javascript
module.exports = {
  parser: '@typescript-eslint/parser',
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended',
    'prettier'
  ],
  env: {
    node: true,
    es2022: true
  },
  rules: {
    '@typescript-eslint/explicit-function-return-type': 'warn'
  }
};
```

**Prettier (.prettierrc):**

```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

**Go (.golangci.yml):**

```yaml
linters:
  enable:
    - gofmt
    - golint
    - govet
    - errcheck
    - staticcheck
    - gosimple
    - ineffassign

linters-settings:
  gofmt:
    simplify: true
```

### 6. Create Entry Point

**Node.js (src/index.ts):**

```typescript
import express from 'express';
import { config } from 'dotenv';

config();

const app = express();
const port = process.env.PORT || 3000;

app.use(express.json());

app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});

app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

**Go (cmd/my-app/main.go):**

```go
package main

import (
    "log"
    "net/http"

    "github.com/go-chi/chi/v5"
)

func main() {
    r := chi.NewRouter()

    r.Get("/health", func(w http.ResponseWriter, r *http.Request) {
        w.Write([]byte(`{"status":"ok"}`))
    })

    log.Println("Server starting on :8080")
    log.Fatal(http.ListenAndServe(":8080", r))
}
```

### 7. Configure Git

```bash
# Initialize git
git init

# Create .gitignore
cat > .gitignore << 'EOF'
# Dependencies
node_modules/
vendor/
__pycache__/
*.pyc
target/

# Build output
dist/
build/
*.exe

# Environment
.env
.env.local
*.local

# IDE
.idea/
.vscode/
*.swp

# OS
.DS_Store
Thumbs.db

# Logs
*.log
logs/

# Test coverage
coverage/
.coverage
EOF
```

### 8. Add CI Workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Test
        run: npm test

      - name: Build
        run: npm run build
```

### 9. Generate README

```markdown
# my-app

Brief description of the project.

## Getting Started

### Prerequisites

- Node.js 20+
- npm 10+

### Installation

git clone https://github.com/user/my-app.git
cd my-app
npm install

### Development

npm run dev

### Testing

npm test

### Building

npm run build

## Project Structure

Describe the directory layout...

## License

MIT
```

### 10. Final Setup

```bash
# Initial commit
git add -A
git commit -m "feat: initial project setup"

# Display summary
echo "Project created successfully!"
```

## Output Summary

```text
Project Initialized: my-app

Type: Node.js (TypeScript API)
Location: /path/to/my-app

Created:

- Project structure (src/, tests/, docs/)
- Package configuration (package.json, tsconfig.json)
- Linting (ESLint, Prettier)
- Testing (Vitest)
- CI/CD (.github/workflows/ci.yml)
- Git repository with initial commit

Next Steps:

1. cd my-app
2. npm run dev
3. Open http://localhost:3000/health

Optional:

- Create GitHub repo: gh repo create my-app --public --source=.
- Add environment variables to .env
- Configure deployment
```

## Templates Available

| Template | Description |
| -------- | ----------- |
| node-api | Express/Fastify API |
| node-cli | Command-line tool |
| react | React with Vite |
| nextjs | Next.js full-stack |
| go-api | Go HTTP service |
| go-cli | Go CLI application |
| python-api | FastAPI service |
| python-cli | Python CLI tool |
| rust-cli | Rust CLI application |

## Notes

- Follows language-specific conventions
- Includes security best practices
- Pre-configured for common workflows
- Customizable after generation
