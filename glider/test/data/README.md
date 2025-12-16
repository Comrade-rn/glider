# Glider Test Data & Analysis

This directory contains test data files, test execution scripts, and analysis tools for the **Glider GNSS-INS Fusion** system. It provides a complete testing and analysis workflow for validating and visualizing the Glider algorithm performance.

---

## 📋 Table of Contents

- [Quick Start](#-quick-start)
- [Complete Workflow](#-complete-workflow)
- [Directory Structure](#-directory-structure)
- [Running Tests](#-running-tests)
- [Analyzing Results](#-analyzing-results)
- [Test Data Files](#-test-data-files)
- [Configuration Files](#-configuration-files)
- [Output Files](#-output-files)
- [Troubleshooting](#-troubleshooting)

---

## 🚀 Quick Start

### Prerequisites

- **Docker** (for running C++ tests)
- **Python 3.8+** (for analysis scripts)
- **Dependencies**: numpy, matplotlib, PyYAML

### 1. Run Tests (Generate Odometry Output)

**Windows PowerShell:**
```powershell
cd glider/test/data
.\run_tests.ps1
```

**Linux/Mac/WSL:**
```bash
cd glider/test/data
bash run_tests.bash
```

### 2. Analyze Results (Generate Visualizations)

```bash
python analyze_glider_output.py --input . --odometry-dir output --output output/analysis --verbose
```

**That's it!** You'll have:
- ✅ Odometry CSV files with full state estimates
- ✅ 18 visualization plots (6 per dataset)
- ✅ Analysis reports with statistics
- ✅ Log files from the Glider library

---

## 🔄 Complete Workflow

### Step-by-Step Guide

#### Step 1: Set Up Python Environment (First Time Only)

```bash
cd glider/test/data

# Create virtual environment
python -m venv venv

# Activate (Windows PowerShell)
.\venv\Scripts\Activate.ps1

# Activate (Linux/Mac/WSL)
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

**Note for Windows PowerShell:** If you get an execution policy error:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

#### Step 2: Run C++ Tests (Generate Odometry)

The test scripts will:
1. Build the Glider library with tests enabled
2. Run data playback tests on all CSV files
3. Generate odometry output CSV files
4. Save log files

**Output Location:** `output/`
- `*_odometry.csv` - Odometry estimates
- `logs/` - Glider library logs

#### Step 3: Analyze Results (Generate Visualizations)

```bash
python analyze_glider_output.py \
    --input . \
    --odometry-dir output \
    --output output/analysis \
    --verbose
```

**Output Location:** `output/analysis/`
- 18 PNG plots (trajectories, velocities, covariances, etc.)
- `analysis_report.txt` - Human-readable statistics
- `analysis_results.json` - Machine-readable data

---

## 📁 Directory Structure

```
glider/test/data/
├── README.md                    # This file
├── ANALYSIS.md                  # Detailed analysis guide
├── requirements.txt             # Python dependencies
│
├── test_data.py                # Input data validation script
├── analyze_glider_output.py    # Output analysis & visualization script
├── run_tests.ps1               # Windows test runner
├── run_tests.bash              # Linux/Mac test runner
│
├── test_config.yaml            # Standard test configuration
├── test_config_noisy.yaml      # Noisy sensor configuration
│
├── stationary_data.csv          # Stationary test scenario
├── straight_line_motion.csv     # Straight line motion scenario
├── circular_motion.csv          # Circular motion scenario
│
└── output/                     # Generated outputs
    ├── logs/                   # Glider library logs
    ├── *_odometry.csv          # Odometry estimates (3 files)
    └── analysis/                # Analysis results
        ├── *_trajectory_2d.png
        ├── *_trajectory_3d.png
        ├── *_position_time.png
        ├── *_velocity_time.png
        ├── *_heading_altitude.png
        ├── *_covariance.png
        ├── analysis_report.txt
        └── analysis_results.json
```

---

## 🧪 Running Tests

### Method 1: Using Helper Scripts (Recommended)

**Windows:**
```powershell
.\run_tests.ps1
```

**Linux/Mac/WSL:**
```bash
bash run_tests.bash
```

### Method 2: Manual Docker Command

```bash
docker run --rm -v "${PWD}/../../..:/workspace" -w /workspace glider-ros:humble \
    bash -c "mkdir -p /workspace/glider/test/data/output/logs && \
             cd glider && mkdir -p /tmp/glider-build && \
             cd /tmp/glider-build && \
             cmake /workspace/glider -DBUILD_TESTS=ON -DBUILD_ROS=OFF && \
             cmake --build . --target data_playback_test data_output_test && \
             cd /workspace/glider && \
             /tmp/glider-build/data_playback_test --gtest_filter=DataPlaybackTest.* && \
             /tmp/glider-build/data_output_test --gtest_filter=DataOutputTest.*"
```

### What the Tests Do

1. **Data Playback Tests** (`data_playback_test`)
   - Validates CSV parsing
   - Tests system initialization
   - Verifies basic functionality

2. **Output Capture Tests** (`data_output_test`)
   - Processes test data through Glider
   - Captures odometry at GPS updates
   - Interpolates between GPS measurements (~10Hz)
   - Saves results to CSV files

---

## 📊 Analyzing Results

### Basic Analysis

```bash
python analyze_glider_output.py \
    --input . \
    --odometry-dir output \
    --output output/analysis \
    --verbose
```

### Command Options

| Option | Description | Default |
|--------|-------------|---------|
| `--input`, `-i` | Input directory with test CSV files | `.` |
| `--odometry-dir` | Directory containing odometry CSV files | `output` |
| `--output`, `-o` | Output directory for analysis results | `output/analysis` |
| `--verbose`, `-v` | Enable verbose output | `False` |

### Generated Visualizations

For each dataset, 6 plots are generated:

1. **2D Trajectory** - Top-down view with GPS markers and covariance ellipses
2. **3D Trajectory** - Full 3D path color-coded by altitude
3. **Position Over Time** - East, North, Altitude components
4. **Velocity Over Time** - Velocity components and speed magnitude
5. **Heading & Altitude** - Orientation and altitude profiles
6. **Covariance Evolution** - Position and velocity uncertainty

### Statistics Generated

- Sample count and duration
- Position statistics (mean, std, min, max, range)
- Velocity statistics (mean, max speed, std)
- Heading statistics
- Altitude statistics
- Covariance metrics

See [ANALYSIS.md](ANALYSIS.md) for detailed information about interpreting the results.

---

## 📄 Test Data Files

### CSV Format

All test CSV files follow this format:

| Column | Type | Unit | Description |
|--------|------|------|-------------|
| `timestamp_ns` | int64 | nanoseconds | Timestamp |
| `accel_x, accel_y, accel_z` | float | m/s² | Acceleration (ENU) |
| `gyro_x, gyro_y, gyro_z` | float | rad/s | Angular velocity |
| `orient_w, orient_x, orient_y, orient_z` | float | - | Orientation quaternion |
| `gps_lat, gps_lon, gps_alt` | float | deg, deg, m | GPS coordinates |
| `has_gps` | int | 0/1 | GPS measurement flag |

### Test Scenarios

#### 1. `stationary_data.csv`
- **Purpose**: Test initialization and stationary behavior
- **Duration**: ~1.5 seconds
- **Features**: 100+ IMU samples, 6+ GPS measurements
- **Expected**: Near-zero velocity, constant position

#### 2. `straight_line_motion.csv`
- **Purpose**: Test linear motion estimation
- **Duration**: ~6.5 seconds
- **Motion**: Accelerates north, then constant velocity
- **Expected**: Consistent velocity, linear position increase

#### 3. `circular_motion.csv`
- **Purpose**: Test turning/rotation handling
- **Duration**: ~5 seconds
- **Motion**: Clockwise circular path at ~5 m/s
- **Expected**: Changing heading, circular trajectory

---

## ⚙️ Configuration Files

### `test_config.yaml`

Standard test configuration:
```yaml
imu:
  covariances:
    accelerometer: 0.00001  # (m/s²)²
    gyroscope: 0.00001      # (rad/s)²
    integration: 0.001
    heading: 0.09           # ~5 degrees
    roll_pitch: 0.001
    bias: 0.001
  frame: "enu"

gps:
  covariance: 2.0           # meters

constants:
  gravity: 9.81
  bias_num_measurements: 100
  initial_num_measurements: 4

optimizer:
  smooth: true
  lag_time: 5.0

logging:
  stdout: true
  directory: "/workspace/glider/test/data/output/logs"
```

### `test_config_noisy.yaml`

Configuration with higher sensor noise for robustness testing.

---

## 📤 Output Files

### Odometry CSV Files

**Location:** `output/*_odometry.csv`

**Columns:**
- `timestamp_ns` - Nanosecond timestamp
- `pos_x, pos_y, pos_z` - Position in UTM/ENU (meters)
- `vel_x, vel_y, vel_z` - Velocity in ENU (m/s)
- `orient_w, orient_x, orient_y, orient_z` - Orientation quaternion
- `heading_rad` - Heading angle (radians)
- `altitude` - Altitude (meters)
- `pos_cov_xx, pos_cov_yy, pos_cov_zz` - Position covariance diagonal
- `vel_cov_xx, vel_cov_yy, vel_cov_zz` - Velocity covariance diagonal
- `initialized` - Initialization status (1/0)

**Note:** Covariance values are 0.0 for interpolated points (between GPS updates).

### Log Files

**Location:** `output/logs/`

Contains Glider library debug output:
- System initialization messages
- Factor graph optimization logs
- IMU and GPS processing information
- Error and warning messages

### Analysis Outputs

**Location:** `output/analysis/`

- **18 PNG plots** - Visualizations (6 per dataset)
- **`analysis_report.txt`** - Human-readable statistics
- **`analysis_results.json`** - Machine-readable JSON data

---

## 🔧 Troubleshooting

### Common Issues

#### "Docker not found"
- Install Docker Desktop
- Ensure Docker is running
- Verify with: `docker --version`

#### "Python is not recognized"
```bash
# Try:
py -m venv venv
# Or specify full path:
C:\Python311\python.exe -m venv venv
```

#### "No module named 'numpy'"
```bash
# Make sure virtual environment is activated
source venv/bin/activate  # Linux/Mac
.\venv\Scripts\Activate.ps1  # Windows PowerShell

# Then install
pip install -r requirements.txt
```

#### "Permission denied" (PowerShell)
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

#### "No odometry files found"
- Run the tests first: `.\run_tests.ps1` or `bash run_tests.bash`
- Check that `output/` directory contains `*_odometry.csv` files

#### Matplotlib backend errors (headless systems)
```bash
export MPLBACKEND=Agg  # Linux/Mac
$env:MPLBACKEND="Agg"  # Windows PowerShell
```

### Getting Help

- **Test data issues**: Check this README
- **Analysis script**: See [ANALYSIS.md](ANALYSIS.md)
- **Glider library**: See main project README
- **ROS2 integration**: See `glider/launch/` documentation

---

## 📝 Notes

### Initialization Requirements

- **100+ IMU samples** for bias calibration (configurable)
- **4+ GPS measurements** for system initialization (configurable)

### Sensor Rates

- **IMU**: 100 Hz (10ms between samples)
- **GPS**: 10 Hz (100ms between samples)
- **Odometry Output**: ~10 Hz (interpolated between GPS updates)

### Coordinate Conventions

- **ENU Frame**: East-North-Up (default)
  - X: East
  - Y: North
  - Z: Up
- **Quaternion**: [w, x, y, z] format
- **GPS**: WGS84 coordinates

---

## 📚 Additional Resources

- [ANALYSIS.md](ANALYSIS.md) - Detailed analysis guide
- [output/README.md](output/README.md) - Output directory documentation
- Main project README - Glider library documentation

---

## 🎯 Quick Reference

```bash
# Complete workflow (copy-paste ready)

# 1. Setup (first time only)
cd glider/test/data
python -m venv venv
.\venv\Scripts\Activate.ps1  # Windows
# source venv/bin/activate   # Linux/Mac
pip install -r requirements.txt

# 2. Run tests
.\run_tests.ps1  # Windows
# bash run_tests.bash  # Linux/Mac

# 3. Analyze results
python analyze_glider_output.py --input . --odometry-dir output --output output/analysis --verbose

# 4. View results
# - CSV files: output/*_odometry.csv
# - Plots: output/analysis/*.png
# - Report: output/analysis/analysis_report.txt
```

---

**Happy Testing! 🚀**
