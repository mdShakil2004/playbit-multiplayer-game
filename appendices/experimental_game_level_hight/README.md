# Playbit Experimental Game Level: Height Estimation via Sensors

## Overview

This directory contains an experimental prototype exploring the use of mobile device motion sensors, including the accelerometer, gyroscope, and magnetometer, for a potential gameplay mechanic inspired by **"The Floor Is Lava."**

The experiment investigates how physical movements, such as jumping or raising a device, can be detected and translated into game events.

**Note:** This prototype is not integrated into the main Playbit application. It is preserved as an educational reference demonstrating sensor integration, signal processing, and algorithmic experimentation.

---

## Concept

### Game Idea: The Floor Is Lava

Players physically jump, squat, or raise their devices to trigger game events based on detected movement.

The accelerometer captures changes in acceleration, which can be processed to estimate movement relative to a calibrated baseline.

### Technical Challenge

Estimating vertical position using accelerometer data requires:

1. Sensor calibration to establish a baseline.
2. Double integration of acceleration to estimate velocity and position.
3. Noise filtering to reduce measurement errors.
4. Threshold detection to identify discrete movement events.

---

## What's Inside

### Project Structure

```text
experimental_game_level_hight/
├── main.dart
└── calculation_height.dart
```

### `calculation_height.dart`

The core sensor-processing module contains:

- **Sensor Data Collection** — Processes accelerometer readings.
- **Calibration** — Establishes a baseline reference.
- **Filtering** — Smooths noisy sensor measurements.
- **Integration Logic** — Converts acceleration into estimated velocity and position.
- **Event Detection** — Identifies potential jump and squat events.
- **Threshold Configuration** — Allows adjustment of detection sensitivity.

### `main.dart`

The standalone Flutter application demonstrates:

- Motion sensor stream initialization.
- Real-time acceleration display.
- Height estimation visualization.
- Jump event callbacks.
- Manual sensitivity and threshold adjustment.

---

## Technical Deep Dive

### Sensor Data Processing

#### Raw Accelerometer Data

The accelerometer provides acceleration measurements across three axes.

```dart
accelerometerEvents.listen((AccelerometerEvent event) {
  double ax = event.x; // X-axis
  double ay = event.y; // Y-axis
  double az = event.z; // Z-axis

  // Acceleration values are measured in m/s².
});
```

The Z-axis may provide useful information about vertical movement, depending on the device orientation.

#### Converting Acceleration into Height

Position can theoretically be estimated through double integration:

```text
Acceleration (a)
       |
       | Integrate over time
       v
Velocity (v)
       |
       | Integrate over time
       v
Position (p) / Height
```

However, even small measurement errors can accumulate during integration, making long-term position estimation unreliable.

### Challenges

1. **Sensor Noise** — Small fluctuations can affect acceleration measurements.
2. **Gravity Offset** — Gravity must be accounted for when interpreting acceleration.
3. **Integration Drift** — Errors accumulate when acceleration is integrated twice.
4. **Device Orientation** — Rotations affect how acceleration is distributed across axes.
5. **Real-Time Processing** — Sensor readings must be processed efficiently for responsive gameplay.

---

## Algorithm: Height Calculation

The prototype explores a basic height estimation approach using acceleration integration, filtering, and dampening.

```dart
class HeightCalculator {
  double _velocity = 0.0;
  double _height = 0.0;
  double _lastZ = 0.0;

  /// Calculate estimated height change from acceleration.
  double calculateHeight(double currentZ, double deltaTime) {
    // Account for gravity.
    double acceleration = currentZ - GRAVITY_OFFSET;

    // Smooth noisy acceleration readings.
    acceleration = _lowPassFilter(acceleration);

    // Integrate acceleration to estimate velocity.
    _velocity += acceleration * deltaTime;

    // Integrate velocity to estimate position.
    double heightDelta = _velocity * deltaTime;
    _height += heightDelta;

    // Apply dampening to reduce accumulated drift.
    _height *= DAMPENING_FACTOR;

    return _height;
  }

  /// Low-pass filter for sensor noise reduction.
  double _lowPassFilter(double value) {
    return _lastZ * (1 - FILTER_ALPHA) + value * FILTER_ALPHA;
  }
}
```

This is an illustrative version of the algorithm. Accurate implementation also requires correct gravity compensation, sensor orientation handling, and updating filter state.

### Configuration Parameters

```dart
const double GRAVITY_OFFSET = 9.8;
const double FILTER_ALPHA = 0.1;
const double DAMPENING_FACTOR = 0.99;
const double JUMP_THRESHOLD = 2.5;
const double JUMP_COOLDOWN = 0.5;
```

These values represent experimental configuration parameters and may require adjustment depending on sensor characteristics and device behavior.

---

## Running the Experiment

### Prerequisites

- Flutter SDK and Dart.
- Android Studio or Visual Studio Code.
- Physical Android or iOS device recommended.
- Motion sensor access on the device.

### Installation

If the files are available as a standalone Flutter project:

```bash
flutter run
```

To experiment with the files inside the main Playbit application:

```bash
cp *.dart ../../../playbit/lib/debug/

cd ../../../playbit

flutter pub get
flutter run
```

The second approach assumes the application directory has been renamed to `playbit` and that the required dependencies and sensor configuration are available.

### Using the Application

#### 1. Calibration
- Tap the **Calibrate** button.
- Hold the device steady for approximately two seconds.
- Allow the system to establish baseline readings.

#### 2. Testing Height Detection
- Tap **Start Detection**.
- Hold the device in the intended orientation.
- Jump or raise the device vertically.
- Observe whether a jump event is detected.

#### 3. Adjusting Sensitivity
- Use the sensitivity slider to modify the jump threshold.
- Lower thresholds increase sensitivity.
- Higher thresholds can reduce false-positive detections.

#### 4. Viewing Sensor Data
- Monitor real-time acceleration readings.
- Observe estimated height over time.
- Review detected events in the event log.

---

## Results and Findings

### What Worked Well

- **Acceleration Detection** — Rapid movement can be detected through sensor readings.
- **Event Triggering** — Threshold-based jump detection works with suitable tuning.
- **Noise Filtering** — Low-pass filtering smooths sensor measurements.
- **Responsiveness** — Real-time processing is suitable for experimental gameplay.

### Limitations

- **Position Drift** — Integration errors accumulate over time.
- **Absolute Height** — Accelerometer-only measurements cannot reliably determine absolute jump height.
- **Device Orientation** — Changes in pitch and roll affect individual axis readings.
- **Sensor Calibration** — Different devices produce different baseline measurements.

### Realistic Use Cases

**More feasible:**
- Detecting binary jump/no-jump events.
- Counting detected jumps within a time window.
- Comparing player activity based on jump frequency.

**Not reliably supported:**
- Measuring exact physical jump height.
- Estimating vertical position over extended periods.
- Maintaining consistent results across arbitrary device orientations.

---

## Why It Was Not Integrated into Playbit

The experiment was evaluated but excluded from the main application for several reasons:

1. **Accuracy Limitations** — Position drift made gameplay less precise.
2. **Device Variation** — Sensor characteristics differ across mobile devices.
3. **User Experience** — Event detection was more practical than accurate physical height measurement.
4. **Development Priorities** — The existing six game stages provided better gameplay variety.
5. **Accessibility** — Motion sensor capabilities and user interaction requirements vary between devices.

### Potential Future Improvements

- **Sensor Fusion** — Combine accelerometer, gyroscope, and magnetometer measurements.
- **Orientation Compensation** — Use quaternion-based calculations or rotation matrices.
- **Machine Learning** — Train a classifier to recognize jump patterns.
- **Personalized Calibration** — Establish user-specific sensor baselines.
- **Advanced Filtering** — Explore Kalman filters and other statistical techniques.

---

## Educational Value

This experiment provides practical exposure to several engineering concepts.

### Software Engineering
- Flutter sensor API integration.
- Real-time signal processing.
- Algorithm design for mobile applications.
- Testing physical behavior through software.

### Mathematics and Physics
- Kinematics: acceleration, velocity, and position.
- Numerical integration.
- Low-pass filtering.
- Sensor noise and error accumulation.

### Mobile Development
- Motion sensor access.
- High-frequency event streams.
- State management during continuous input.
- Responsive UI updates while processing sensor data.

---

## Code Structure

### Key Classes

The prototype explores two primary responsibilities:

```dart
class HeightCalculator {
  /// Estimate height from acceleration measurements.
  double calculateHeight(double currentZ, double deltaTime);

  /// Reset internal calculation state.
  void reset();

  /// Retrieve the current velocity estimate.
  double getVelocity();
}

class JumpDetector {
  /// Determine whether the estimated movement indicates a jump.
  bool isJumping(double heightEstimate);

  /// Configure jump detection sensitivity.
  void setThreshold(double threshold);
}
```

### Main UI Flow

```text
Home Screen
├── Calibrate Button
│   └── Establish baseline
├── Start Detection
│   └── Begin sensor stream
├── Real-Time Graphs
│   └── Display acceleration and estimated height
├── Event Log
│   └── Display detected jumps
└── Sensitivity Slider
    └── Adjust detection threshold
```

---

## Lessons Learned

### Key Findings

1. **Sensor data is noisy** — Filtering is important for stable measurements.
2. **Gravity compensation matters** — Calibration and gravity handling are essential.
3. **Integration compounds errors** — Small errors can become significant over time.
4. **Threshold tuning is important** — Detection sensitivity needs experimentation.
5. **Real-device testing is essential** — Emulator behavior may not represent physical sensor performance.

### Iteration Process

The experiment followed an iterative approach:

1. Initial double integration resulted in significant drift.
2. Gravity compensation improved the initial measurements.
3. Low-pass filtering produced smoother sensor readings.
4. Dampening reduced some accumulated drift.
5. Threshold controls enabled sensitivity experimentation.

### Further Reading

- [Inertial Measurement Unit (IMU)](https://en.wikipedia.org/wiki/Inertial_measurement_unit)
- [Kalman Filtering](https://en.wikipedia.org/wiki/Kalman_filter)
- [Signal Processing for Mobile Sensors](https://www.researchgate.net/publication/260391339_Signal_processing_for_mobile_sensors)

---

## If You Were to Implement This

### Recommended Approach

For a gameplay mechanic, detecting movement events is generally more practical than attempting to estimate absolute physical height using double integration.

A peak-detection approach can identify sudden acceleration changes without continuously integrating acceleration into position.

```dart
class SmartJumpDetector {
  final _peakDetector = PeakDetector(windowSize: 10);

  /// Detect a potential jump from acceleration peaks.
  bool detectJump(double acceleration) {
    if (_peakDetector.isPeak(acceleration)) {
      return acceleration > JUMP_THRESHOLD;
    }

    return false;
  }
}
```

This is a conceptual example; a production implementation would also need orientation-aware processing, calibration, event validation, and cooldown handling.

---

## Files Reference

- [`main.dart`](main.dart) — Standalone Flutter application entry point and UI.
- [`calculation_height.dart`](calculation_height.dart) — Sensor processing and height estimation algorithms.

---

## Further Exploration

### Topics to Study

- Sensor calibration techniques.
- Kalman filter theory.
- Quaternion mathematics.
- Machine learning for movement classification.
- Digital signal processing, including FFT and wavelets.

### Possible Extensions

- Combine accelerometer and gyroscope data for orientation tracking.
- Explore step-counting algorithms.
- Implement gesture recognition.
- Develop motion-controlled augmented reality gameplay.

---

## Conclusion

Although the sensor-based "The Floor Is Lava" concept was not included in the final Playbit application, the experiment provided valuable insight into mobile sensor integration, signal processing, and the practical limitations of motion-based gameplay.

It remains an archived engineering experiment and educational reference.

---

*Experiment Date: 2026-01-15*  
*Status: Archived — Educational Reference*