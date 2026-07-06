# M4 macOS Development Container Setup

This is a Docker development environment optimized for Apple Silicon (M4) Macs, configured for Python development with workspace at `~/Projects/python`.

## Prerequisites

1. **Docker Desktop for Mac** (Apple Silicon version)
   - Download from: https://www.docker.com/products/docker-desktop
   - Ensure you have the ARM64 version for M4 Macs

2. **Create the workspace directory** (if it doesn't exist)
   ```bash
   mkdir -p ~/Projects/python
   ```

3. **VS Code** (optional but recommended)
   - Install the "Dev Containers" extension (ms-vscode-remote.remote-containers)

## Quick Start

### Option 1: Using Docker Compose

```bash
# Create and navigate to your workspace
mkdir -p ~/Projects/python
cd ~/Projects/python

# Copy the files from this setup into your workspace:
# - Dockerfile
# - docker-compose.yml
# - .devcontainer/devcontainer.json (optional)
# - .dockerignore
# - .gitignore

# Build and start the container
docker-compose up -d

# Access the container
docker-compose exec dev zsh
```

### Option 2: Using VS Code Dev Containers

1. Copy the `.devcontainer/devcontainer.json` to your project
2. Open your project in VS Code
3. Press `Cmd + Shift + P` and search for "Dev Containers: Reopen in Container"
4. Wait for the container to build and start
5. You're now inside the development environment!

## Usage

### Command Line Access

```bash
# Enter the container
docker-compose exec dev zsh

# Run Python commands directly
docker-compose exec dev python --version
docker-compose exec dev python -m pip install requests
docker-compose exec dev python3 script.py

# Create a virtual environment
docker-compose exec dev python -m venv venv
docker-compose exec dev source venv/bin/activate

# Use Poetry for project management
docker-compose exec dev poetry init
docker-compose exec dev poetry install

# Stop the container
docker-compose down

# Rebuild after Dockerfile changes
docker-compose down
docker-compose up --build -d
```

### Available Tools

The container includes:
- **Python 3.10** with pip, venv, and development headers
- **Poetry** for Python package management
- **Git** for version control
- **Build tools** (gcc, make, etc.)
- **Docker CLI** for Docker-in-Docker
- **Zsh with Oh My Zsh** for better shell experience
- **Vim, nano, htop, tmux** for terminal utilities

## Configuration

### Adjust Resource Limits

Edit `docker-compose.yml` to adjust CPU/memory:

```yaml
deploy:
  resources:
    limits:
      cpus: '4'      # Change this (e.g., 6 for M4 Pro)
      memory: 4G     # Change this (e.g., 8G)
```

### Add More Ports

If your Python app uses different ports, add them to `docker-compose.yml`:

```yaml
ports:
  - "5000:5000"   # Flask
  - "8000:8000"   # Django
  - "8501:8501"   # Streamlit
  - "5432:5432"   # PostgreSQL
  - "6379:6379"   # Redis
```

### Customize the Dockerfile

Add project-specific dependencies to the Dockerfile:

```dockerfile
# Add after the Python installation section
RUN apt-get update && apt-get install -y \
    postgresql-client \
    redis-tools \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Or add Python packages via pip:
RUN python3 -m pip install --upgrade \
    numpy \
    pandas \
    fastapi \
    sqlalchemy
```

## Common Issues & Solutions

### Issue: "no space left on device"
**Solution:** Docker Desktop needs more disk space. Go to Docker Settings → Resources → Disk Image Size, and increase it.

### Issue: Volume permissions issues
**Solution:** The container runs as user `developer` (UID 1000). If you have permission issues:
```bash
docker-compose exec dev sudo chown -R developer:developer /workspace
```

### Issue: pip install is slow
**Solution:** The `pip_cache` volume is persisted to speed up subsequent installs. Clear it if needed:
```bash
docker volume rm python_pip_cache
docker-compose up --build -d
```

### Issue: Docker socket connection errors
**Solution:** Ensure Docker Desktop is running and check permissions:
```bash
docker-compose exec dev docker ps
```

## Tips & Tricks

### Use shell aliases in your container
```bash
# Inside container, edit ~/.zshrc
nano ~/.zshrc

# Add your aliases
alias gs="git status"
alias gp="git push"

# Reload
source ~/.zshrc
```

### Persist shell configuration
Your shell history and config are stored in the `dev_home` volume, so they persist across restarts.

### Debug inside the container
```bash
docker-compose exec dev zsh
# You're now inside the container with full shell access
python script.py
python -m pytest tests/
python -m pdb script.py
```

### Build an optimized production image
When ready to deploy, create a separate optimized Dockerfile that excludes dev dependencies.

## Performance on M4

M4 Macs have excellent Docker performance. For reference:
- M4 Pro: Recommend 6 CPUs / 8GB RAM allocation
- M4 Max: Recommend 8 CPUs / 16GB RAM allocation
- M4 (base): Recommend 4 CPUs / 4GB RAM allocation

Monitor resource usage in Docker Desktop's Resource Usage tab.

## Next Steps

1. Customize the Dockerfile with your project's dependencies
2. Add a `requirements.txt` or `pyproject.toml` (Poetry) with your project dependencies
3. Add service containers (PostgreSQL, Redis, etc.) to `docker-compose.yml`
4. Create a `.env` file with environment variables for development
5. Commit these files to your project repository

## Resources

- Docker Desktop: https://www.docker.com/products/docker-desktop
- Dev Containers Extension: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers
- Docker Compose Docs: https://docs.docker.com/compose/