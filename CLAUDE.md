# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains RoboticsAcademy (humble-devel branch), an open source platform for learning robotics, AI, and computer vision through practical exercises. The project is ROS2-based (Humble distribution) and includes Gazebo simulations, a Django backend, and a React frontend.

## Development Setup

### Quick Start (Recommended)

1. Clone with submodules:
```bash
git clone --recurse-submodules https://github.com/JdeRobot/RoboticsAcademy.git -b humble-devel
cd RoboticsAcademy/
```

2. Run development script:
```bash
./scripts/develop_academy.sh -r <RAM-repo-url> -b <branch> -i humble
```

Options:
- `-r`: RoboticsApplicationManager repo URL (default: official repo)
- `-b`: RAM branch (default: humble-devel)
- `-i`: ROS2 version (default: humble)
- `-g`: Enable GPU mode
- `-n`: Enable Nvidia support
- Use `-h` for full help

3. Access frontend at: http://127.0.0.1:7164/exercises/

### Docker Compose Setup (Windows/WSL)

1. Clone repos:
```bash
git clone --recurse-submodules https://github.com/JdeRobot/RoboticsAcademy.git -b humble-devel
cd RoboticsAcademy/
git clone https://github.com/JdeRobot/RoboticsApplicationManager.git -b humble-devel src
```

2. Create common.zip:
```bash
cd common/console_interfaces && zip -r ../common.zip console_interfaces/
cd ../gui_interfaces && zip -r -u ../common.zip gui_interfaces/
cd ../hal_interfaces && zip -r -u ../common.zip hal_interfaces/
cd ../.. && mv common/common.zip react_frontend/src/common.zip
```

3. Build React frontend:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
nvm install 20
nvm use 20
npm install --global yarn
cd react_frontend/ && yarn install && yarn run dev
```

4. Copy compose config and start:
```bash
cp compose_cfg/dev_humble_cpu.yaml docker-compose.yaml
docker-compose up
```

5. Stop and clean:
```bash
docker-compose down
```

## Architecture

### Three-Tier Structure

1. **Frontend (React)**: `/react_frontend/`
   - Built with React 18, TypeScript, Material-UI
   - Uses webpack for bundling
   - Communicates via websockets with backend
   - Package manager: yarn

2. **Backend (Django)**: `/academy/`
   - Django web server serving exercises
   - REST API in `/academy/academy_rest_api/`
   - Manages exercise lifecycle via `manage.py`
   - Database: PostgreSQL

3. **Exercises**: `/exercises/static/exercises/<exercise_id>/`
   - Each exercise has `python_template/<ros_version>/` and `react-components/`
   - Python template contains: `WebGUI.py`, `HAL.py`, `Frequency.py`

### Communication Architecture

- **Manager websocket (port 6080)**: Exercise requests, simulation control
- **Code websocket (port 1905)**: Robot brain control, user code execution
- **GUI websocket (port 2303)**: Data streaming (images, robot state)
- **VNC**: Gazebo client visualization and console output

User code flow:
1. Browser → manager.py (Pylint validation)
2. Browser → exercise.py (via code websocket)
3. exercise.py separates sequential/iterative code portions
4. Iterative code runs at controlled frequency

### Key Directories

- `/common/`: Shared interfaces (hal_interfaces, gui_interfaces, console_interfaces)
- `/database/`: PostgreSQL schemas and initialization scripts
- `/docs/`: Development documentation
- `/scripts/`: Docker configs, RADI generation, development tools
- `/compose_cfg/`: Docker compose configurations for different environments

## Common Commands

### Frontend Development

```bash
# Development mode (watch)
cd react_frontend/
yarn run dev

# Production build
yarn run build

# Linting
yarn run lint

# Format code
yarn run format
```

### Backend/Django

```bash
# Run Django management commands
python manage.py <command>

# Access admin interface
# URL: http://127.0.0.1:7164/admin/
# Default credentials: user/pass
```

### Testing

```bash
# Run all tests (inside Docker container)
docker exec -it developer-container bash
cd RoboticsAcademy/
pip install -r tests/requirements.txt
pytest

# Run specific test module
pytest tests/gui_interfaces/
pytest tests/hal_interfaces/
pytest tests/console_interfaces/
```

Test structure defined in `pytest.ini`:
- Test markers: django, hal, gui, console
- Test paths: `tests/` directory

### Docker Operations

```bash
# Launch database container
docker run --hostname my-postgres --name academy_db -d \
    -e POSTGRES_DB=academy_db \
    -e POSTGRES_USER=user-dev \
    -e POSTGRES_PASSWORD=robotics-academy-dev \
    -e POSTGRES_PORT=5432 \
    -p 5432:5432 \
    jderobot/robotics-database:latest

# Launch RoboticsAcademy (with auto GPU detection)
docker run --rm -it $(nvidia-smi >/dev/null 2>&1 && echo "--gpus all" || echo "") \
    --device /dev/dri -p 6080-6090:6080-6090 -p 7163:7163 -p 7164:7164 \
    --link academy_db jderobot/robotics-academy:latest
```

## Adding New Exercises

1. Create directory: `exercises/static/exercises/<exercise_id>/`

2. Add subdirectories:
   - `python_template/ros2_humble/`: Backend code (WebGUI.py, HAL.py, Frequency.py)
   - `react-components/`: Frontend code (WebGUI.js)

3. Add template: `exercises/templates/exercises/<exercise_id>.html`

4. Add database entry in `database/exercise/db.sql`:
   - exercise_id (must match folder name)
   - name, description
   - tags (must include "ROS2")
   - status (ACTIVE/PROTOTYPE/INACTIVE)
   - url (documentation link)

5. Update database:
```bash
docker exec -it universe_db bash
./scripts/saveDb.sh
```

## Development Notes

- **ROS Version**: ROS2 Humble
- **Python Packages**: hal_interfaces, gui_interfaces, console_interfaces (in `/common/`)
- **Node Version**: Node 20 required (managed via nvm)
- **Apple M1/M2**: Enable Rosetta in Docker Desktop settings
- **RAM folder**: Must be named `src/` when cloned inside RoboticsAcademy
- **Frontend watch mode**: `yarn run dev` runs continuously, use separate terminal

## Related Repositories

- **RoboticsApplicationManager (RAM)**: Exercise runtime manager (cloned to `src/`)
- **RoboticsInfrastructure**: Gazebo models and simulation infrastructure
- **CustomRobots**: Robot models and world files for Gazebo
- **drones**: Drone models and world files for Gazebo
