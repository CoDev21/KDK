# KDK Project - Deployment Documentation

**For Future Students (2025+)**

This document explains the deployment architecture, network setup, and important technical decisions made during the development of the KDK (Karl der Käfer) autonomous robot project.

---

## Table of Contents
1. [System Architecture Overview](#system-architecture-overview)
2. [Why We Didn't Use ROS/Docker](#why-we-didnt-use-rosdocker)
3. [Network Configuration](#network-configuration)
4. [Deployment Process](#deployment-process)
5. [Hardware Setup](#hardware-setup)
6. [Troubleshooting](#troubleshooting)

---

## System Architecture Overview

The KDK project controls a Rosmaster robot using:
- **Direct hardware interfacing** via Python libraries (no ROS/Docker)
- **Flask web application** for remote control interface
- **Custom WiFi network** without internet capabilities
- **Linux laptops** with automatic WiFi switching for deployment

### Key Components
- **Rosmaster Robot**: Jetson-based robot platform
  - IP Address: `192.168.0.111`
  - Default credentials: `jetson` / `yahboom`
- **Control Library**: `src/lib/Car_Serial_Lib.py` (extracted from ROS3 Docker image)
- **LiDAR Library**: `src/lib/rplidar.py` (manually uploaded, not via pip)
- **Web Interface**: Flask app running on port 5000
- **Deployment**: rsync over SSH with automatic WiFi management

---

## Why We Didn't Use ROS/Docker

### The Original Setup Problem
The Rosmaster robot ships with **ROS3 as a Docker image**. While functional, we encountered significant issues:

1. **Performance**: The Docker image was extremely slow and cumbersome
2. **Complexity**: Unnecessary overhead for our use case
3. **Limited flexibility**: Hard to modify and debug

### Our Solution: Direct Hardware Interfacing

We decided to **bypass ROS/Docker entirely** and use direct Python libraries:

#### 1. Car Control Library Extraction
- **File**: `src/lib/Car_Serial_Lib.py`
- **Source**: Extracted directly from the ROS3 Docker image
- **Purpose**: Direct serial communication with the robot's hardware (motors, sensors)
- **Version**: V3.3.1
- **Key Features**:
  - Serial communication via `/dev/myserial` (115200 baud)
  - Motor control
  - Sensor reading
  - Low-level hardware commands

```python
# Example usage:
from Car_Serial_Lib import Rosmaster
car = Rosmaster(car_type=1, com="/dev/myserial")
```

#### 2. LiDAR Library
- **File**: `src/lib/rplidar.py`
- **Why manually uploaded**: Cannot use pip install due to internet connectivity issues (see Network Configuration)
- **Purpose**: Direct interface with the RPLiDAR sensor
- **Usage**: Obstacle detection and avoidance

### Benefits of This Approach
✅ **Much faster** - No Docker overhead  
✅ **Easier to debug** - Direct Python code  
✅ **Simpler deployment** - Just copy Python files  
✅ **Full control** - Modify libraries as needed  

---

## Network Configuration

### The Network Challenge

The robot operates on a **custom WiFi network WITHOUT internet access**:

- **Network Name**: `Router SEK Team`
- **Password**: `tplink12`
- **Purpose**: Direct communication with robot
- **Limitation**: No internet = no pip installs, no package downloads

### Why No Internet?

The custom router creates an isolated network for reliable robot communication, but this means:
- ❌ Cannot use `pip install` on the robot
- ❌ Cannot download packages during deployment
- ✅ All dependencies must be pre-uploaded
- ✅ Libraries like `rplidar.py` must be manually copied

### Workaround: Smartphone Internet Sharing

While we manged to use smartphones as internet providers to the router (for installing _some_ dependencies), this is **NOT the main deployment method** due to obvious reasons.

### Main Deployment Method: Automatic WiFi Switching

**Development laptops** (Linux required) use NetworkManager to automatically switch between networks:

1. **Development WiFi**: `SWSGUEST01` (with internet)
   - Used for: Development, git pulls, package installation
   
2. **Robot WiFi**: `Router SEK Team` (no internet)
   - Used for: Deploying code to robot via rsync/SSH

#### How It Works

The deployment script (`updates/update.sh`) automatically:
1. Switches from `SWSGUEST01` → `Router SEK Team`
2. Deploys code via rsync over SSH
3. *Automatically* starts the program using `start.sh` 
4. Switches back to `SWSGUEST01`

```bash
# Switch to robot network
nmcli dev wifi connect "Router SEK Team" password "tplink12"

# Deploy code
sshpass -p "yahboom" rsync -avz --delete ./src/ jetson@192.168.0.111:~/src

# Automatically start the application
sshpass -p "yahboom" ssh jetson@192.168.0.111 "cd ~/src && chmod u+x start.sh && ./start.sh"

# Switch back to internet network
nmcli dev wifi connect "SWSGUEST01"
```

Note that the [start script](src/start.sh) mostly starts screen sessions. Screen is a utillity used to create tasks that are run in the background. Normally, everything is run inside the current shell but when terminated (e.g. wifi change), the programm is killed.

---

## Deployment Process

### Prerequisites

**On your development laptop (Linux):**
```bash
# Install required tools
sudo apt-get install sshpass rsync

# Ensure NetworkManager is installed (usually pre-installed)
which nmcli
```

**Verify robot connectivity:**
```bash
# Switch to robot network
nmcli dev wifi connect "Router SEK Team" password "tplink12"

# Test SSH connection
ssh jetson@192.168.0.111
# Password: yahboom

# Switch back
nmcli dev wifi connect "SWSGUEST01"
```

### Manual Deployment

From the project root directory:

```bash
# Run the update script
./updates/update.sh
```

This script:
1. Creates a semaphore file to prevent concurrent updates
2. Switches to robot WiFi network
3. Syncs `./src/` to robot's `~/src` directory
4. **Automatically starts the application** by running `start.sh` on the robot
5. Switches back to development WiFi

### Automatic Deployment (Continuous)

For continuous deployment monitoring:

```bash
# Automatically check for git changes every 5 seconds and deploy
./updates/automatic_update.sh
```

This runs `updates/check_update.sh` in a loop.

### Starting the Application on the Robot

**Note**: The `update.sh` script **automatically starts the application** after deployment, so you typically don't need to manually start it.

However, if you need to manually restart the application (e.g., after a crash or for debugging):

```bash
ssh jetson@192.168.0.111
cd ~/src
./start.sh
```

The `start.sh` script:
1. Copies library files to web directory
2. Starts Flask web server in a `screen` session (port 5000)
3. Starts additional services (ffmpeg, etc.) as needed

### Accessing the Web Interface

Once the Flask app is running:
```
http://192.168.0.111:5000
```

(You must be connected to the `Router SEK Team` network)

---

## Hardware Setup

### Rosmaster Robot Configuration

- **Platform**: NVIDIA Jetson (or compatible)
- **Serial Device**: `/dev/myserial` (symlink to actual device)
- **Baud Rate**: 115200
- **Sensors**: LiDAR, cameras, ultrasonic

### Important Files

| File | Purpose |
|------|---------|
| `src/lib/Car_Serial_Lib.py` | Main robot control library (extracted from ROS Docker) |
| `src/lib/rplidar.py` | LiDAR sensor interface (manually uploaded) |
| `src/lib/CarWithEmergencyStop.py` | Safety wrapper with emergency stop |
| `src/lib/obstacle_avoidance.py` | Autonomous navigation logic |
| `src/web/app.py` | Flask web server for remote control |
| `src/start.sh` | Startup script for robot services |
| `updates/update.sh` | Deployment script with WiFi switching |

### Serial Port Configuration

If `/dev/myserial` doesn't exist, create a symlink:

```bash
# Find your actual serial device
ls /dev/ttyUSB* /dev/ttyTHS* /dev/ttyAMA*

# Create symlink (example for ttyTHS1)
sudo ln -s /dev/ttyTHS1 /dev/myserial
```

---

## Troubleshooting

### Deployment Issues

**Problem**: Cannot connect to robot WiFi
```bash
# Check available networks
nmcli dev wifi list

# Manually connect
nmcli dev wifi connect "Router SEK Team" password "tplink12"

# Check connection status
nmcli con show --active
```

**Problem**: rsync fails or hangs
```bash
# Test SSH connection first
ssh jetson@192.168.0.111

# Run rsync manually with verbose output
sshpass -p "yahboom" rsync -avz --progress ./src/ jetson@192.168.0.111:~/src
```

**Problem**: Update already in progress
```bash
# Remove semaphore file
rm -f /tmp/update_in_progress
```

### Robot Runtime Issues

**Problem**: Flask app not starting
```bash
# SSH into robot
ssh jetson@192.168.0.111

# Check screen sessions
screen -ls

# Attach to webserver session
screen -r webserver

# Restart manually
cd ~/src
./start.sh
```

**Problem**: Serial port errors
```bash
# Check if serial device exists
ls -l /dev/myserial

# Check permissions
sudo chmod 666 /dev/myserial

# Or add user to dialout group
sudo usermod -a -G dialout jetson
```

**Problem**: LiDAR not working
```bash
# Check LiDAR connection
ls -l /dev/ttyUSB*

# Ensure rplidar.py is present
ls -l ~/src/lib/rplidar.py
```

### Network Issues

**Problem**: Cannot access web interface
1. Verify you're on `Router SEK Team` network
2. Ping robot: `ping 192.168.0.111`
3. Check if Flask is running: `ssh jetson@192.168.0.111 'screen -ls'`
4. Check firewall: `ssh jetson@192.168.0.111 'sudo ufw status'`

**Problem**: Internet needed on robot (for pip install, etc.)
- Use smartphone internet sharing workaround (complex, not documented here)
- Or: Pre-install all dependencies on development machine, then copy to robot
- Or: Download .whl files on development machine, transfer to robot, install offline

### Common Mistakes

❌ **Don't use ROS commands** - We're not using ROS!  
❌ **Don't try pip install on robot** - No internet access  
❌ **Don't forget WiFi switching** - Robot network has no internet  
✅ **Do use the provided scripts** - They handle WiFi switching automatically  
✅ **Do test SSH connectivity first** - Before attempting deployment  
✅ **Do use screen sessions** - For persistent processes on robot  

---

## Additional Resources

- **Requirements Documentation**: `docs/requirements/`
- **Technical Documentation**: `docs/technical/`
- **Git Workflow**: `docs/gitflow_workflow.md`
- **Pipeline Overview**: `docs/technical/PIPELINE.md`
- **Hardware Configurations**: `docs/technical/hardwarekonfigurationen.md`

---

## Quick Reference Commands

```bash
# === DEPLOYMENT ===
# Single deployment
./updates/update.sh

# Continuous deployment monitoring
./updates/automatic_update.sh

# === ROBOT CONTROL ===
# SSH into robot
ssh jetson@192.168.0.111  # password: yahboom

# Start services
cd ~/src && ./start.sh

# Check running services
screen -ls

# Attach to web server
screen -r webserver

# === NETWORK SWITCHING ===
# Switch to robot network
nmcli dev wifi connect "Router SEK Team" password "tplink12"

# Switch to internet network
nmcli dev wifi connect "SWSGUEST01"

# Check current connection
nmcli con show --active

# === WEB INTERFACE ===
# Access at: http://192.168.0.111:5000
# (Must be on Router SEK Team network)
```

---

## Contact & Handover Notes

**Project Team**: Karl der Käfer (KDK)  
**Founded**: October 28, 2024  
**Repository**: https://github.com/CoDev21/KDK

### Key Decisions Made

1. **No ROS/Docker**: Too slow, direct Python libraries extracted instead
2. **Manual library upload**: Due to no internet on robot network
3. **WiFi switching**: Linux laptops with NetworkManager for automated deployment
4. **Screen sessions**: For persistent processes on robot
5. **Flask web app**: Simple remote control interface

### What Works Well

- ✅ Direct hardware control is fast and reliable
- ✅ Deployment automation with WiFi switching
- ✅ Web interface for remote operation
- ✅ Emergency stop functionality

### Known Limitations

- ⚠️ No internet on robot network (by design)
- ⚠️ Requires Linux laptop for deployment (NetworkManager)
- ⚠️ Must manually upload any new Python libraries
- ⚠️ Serial port configuration can be finicky

### Recommendations for Next Year

1. **Consider**: Setting up a local package mirror if more dependencies are needed
2. **Maintain**: The WiFi switching automation - it works well
3. **Document**: Any new libraries you extract from Docker or upload manually
4. **Test**: Deployment process early and often
5. **Backup**: The working `Car_Serial_Lib.py` - extraction is non-trivial

Good luck! 🚀

---

*Last Updated: October 2025*
