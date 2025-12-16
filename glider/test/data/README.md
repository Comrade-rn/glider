# Glider Test Data

This directory contains test data files for the Glider GNSS-INS fusion system.

## Data Files

### CSV Format

All CSV data files follow the same format with the following columns:

| Column | Type | Unit | Description |
|--------|------|------|-------------|
| `timestamp_ns` | int64 | nanoseconds | Timestamp in nanoseconds |
| `accel_x` | float | m/s² | Acceleration in X (East in ENU) |
| `accel_y` | float | m/s² | Acceleration in Y (North in ENU) |
| `accel_z` | float | m/s² | Acceleration in Z (Up in ENU) |
| `gyro_x` | float | rad/s | Angular velocity around X |
| `gyro_y` | float | rad/s | Angular velocity around Y |
| `gyro_z` | float | rad/s | Angular velocity around Z (yaw rate) |
| `orient_w` | float | - | Quaternion W component |
| `orient_x` | float | - | Quaternion X component |
| `orient_y` | float | - | Quaternion Y component |
| `orient_z` | float | - | Quaternion Z component |
| `gps_lat` | float | degrees | GPS latitude (0.0 if no GPS) |
| `gps_lon` | float | degrees | GPS longitude (0.0 if no GPS) |
| `gps_alt` | float | meters | GPS altitude (0.0 if no GPS) |
| `has_gps` | int | 0/1 | 1 if GPS measurement available |

### Test Scenarios

#### 1. `stationary_data.csv`
- **Purpose**: Test system initialization and stationary behavior
- **Description**: Vehicle remains stationary at a fixed location
- **Location**: Philadelphia area (39.941279, -75.199197)
- **Duration**: ~1.5 seconds
- **IMU Rate**: 100 Hz
- **GPS Rate**: 10 Hz (after initialization)
- **Key Features**:
  - 100+ IMU samples for bias calibration
  - 6+ GPS measurements for system initialization
  - Small sensor noise to simulate realistic conditions

#### 2. `straight_line_motion.csv`
- **Purpose**: Test linear motion estimation
- **Description**: Vehicle accelerates north, then maintains constant velocity
- **Location**: Starting at Philadelphia (39.941279, -75.199197)
- **Motion Profile**:
  - Phase 1: Stationary (bias calibration + GPS init)
  - Phase 2: Acceleration at 2.5 m/s² northward for 2 seconds
  - Phase 3: Constant velocity at 5 m/s northward
- **Duration**: ~6.5 seconds
- **Key Features**:
  - Tests acceleration detection
  - Tests velocity estimation
  - Tests position integration

#### 3. `circular_motion.csv`
- **Purpose**: Test turning/rotation handling
- **Description**: Vehicle moves in a clockwise circle
- **Location**: Starting at Philadelphia (39.941279, -75.199197)
- **Motion Profile**:
  - Phase 1: Stationary (initialization)
  - Phase 2: Circular motion at 5 m/s, ~16m radius
  - Yaw rate: ~0.3125 rad/s (clockwise)
  - Centripetal acceleration: ~1.56 m/s²
- **Duration**: ~5 seconds of circular motion
- **Key Features**:
  - Tests gyroscope integration (yaw rate)
  - Tests centripetal acceleration handling
  - Tests heading estimation

## Configuration Files

### `test_config.yaml`
Standard test configuration with typical sensor noise levels:
- Accelerometer noise: 0.00001 (m/s²)²
- Gyroscope noise: 0.00001 (rad/s)²
- GPS covariance: 2.0 m
- Frame: ENU

### `test_config_noisy.yaml`
Configuration for testing with noisier sensors:
- Accelerometer noise: 0.001 (m/s²)²
- Gyroscope noise: 0.001 (rad/s)²
- GPS covariance: 5.0 m

## Usage Example

```cpp
#include <fstream>
#include <sstream>
#include "glider/core/glider.hpp"
#include "glider/utils/parameters.hpp"

// Load parameters
Glider::Parameters params = Glider::Parameters::Load("test/data/test_config.yaml");
Glider::Glider glider(params);

// Read CSV file
std::ifstream file("test/data/stationary_data.csv");
std::string line;

while (std::getline(file, line)) {
    // Skip comments
    if (line[0] == '#') continue;

    // Parse CSV line
    std::stringstream ss(line);
    int64_t timestamp;
    double accel_x, accel_y, accel_z;
    double gyro_x, gyro_y, gyro_z;
    double orient_w, orient_x, orient_y, orient_z;
    double gps_lat, gps_lon, gps_alt;
    int has_gps;

    // ... parse values ...

    // Add IMU measurement
    Eigen::Vector3d accel(accel_x, accel_y, accel_z);
    Eigen::Vector3d gyro(gyro_x, gyro_y, gyro_z);
    Eigen::Vector4d orient(orient_w, orient_x, orient_y, orient_z);
    glider.addImu(timestamp, accel, gyro, orient);

    // Add GPS measurement if available
    if (has_gps) {
        Eigen::Vector3d gps(gps_lat, gps_lon, gps_alt);
        glider.addGps(timestamp, gps);
    }

    // Get state estimate
    if (glider.isInitialized()) {
        Glider::OdometryWithCovariance state = glider.getState(timestamp);
        // Use state...
    }
}
```

## Coordinate Conventions

- **ENU Frame**: East-North-Up (default)
  - X: East
  - Y: North
  - Z: Up
  - Gravity: [0, 0, -9.81] in world frame, [0, 0, 9.81] measured by IMU

- **Quaternion**: [w, x, y, z] format
  - Identity: [1, 0, 0, 0] = no rotation

- **GPS**: WGS84 coordinates
  - Latitude: degrees (-90 to 90)
  - Longitude: degrees (-180 to 180)
  - Altitude: meters above ellipsoid

## Notes

1. **Initialization Requirements**:
   - 100+ IMU samples for bias calibration (configurable)
   - 4+ GPS measurements for system initialization (configurable)

2. **Sensor Rates**:
   - IMU: 100 Hz (10ms between samples)
   - GPS: 10 Hz (100ms between samples)

3. **Noise Characteristics**:
   - Small Gaussian noise added to all measurements
   - Realistic sensor drift patterns
   - GPS noise varies slightly between measurements
