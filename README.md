# VisionAssit

**An experimental Android computer-vision app for object detection and spoken directional feedback.**

[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![CameraX](https://img.shields.io/badge/Camera-CameraX-4285F4)](https://developer.android.com/training/camerax)
[![LiteRT](https://img.shields.io/badge/Inference-LiteRT-34A853)](https://ai.google.dev/edge/litert)
[![Status](https://img.shields.io/badge/Status-Research%20prototype-orange)](#limitations-and-safety)

VisionAssit is a native Android prototype exploring how a phone camera and on-device machine learning can describe selected objects in the camera view. It detects common object categories, estimates whether each detection is left, centre, or right in the image, and can announce selected results using Android Text-to-Speech.

> **Safety warning:** This is not a certified assistive device. It does not measure distance, detect every obstacle, assess collision risk, or provide safe navigation. Never use it as a replacement for a white cane, guide dog, or established mobility aid. A missing detection does not mean the path is clear.

## Current capabilities

- Live back-camera analysis using CameraX.
- YOLO-style object detection through Google AI Edge LiteRT.
- Image preprocessing to a 640 × 640 model input.
- Confidence filtering and class-aware non-maximum suppression.
- Horizontal position labels: **left**, **centre**, and **right**.
- Frame-to-frame detection and direction stabilisation.
- Bounding-box overlay with class labels and confidence values.
- Spoken feedback through Android Text-to-Speech.

## Processing pipeline

```mermaid
flowchart TD
    A[CameraX] --> B[Frame preprocessing]
    B --> C[640 × 640 input tensor]
    C --> D[YOLO model via LiteRT]
    D --> E[Decode and filter detections]
    E --> F[Stabilise detections]
    F --> G[Estimate left / centre / right]
    G --> H[Visual overlay]
    G --> I[Text-to-Speech]
```

## Technology

| Component | Implementation |
|---|---|
| Platform | Native Android, min API 26 |
| Language / UI | Kotlin, Jetpack Compose |
| Camera | CameraX 1.5.3 |
| On-device inference | Google AI Edge LiteRT 2.1.0 |
| Detection model | YOLOv8n in TensorFlow Lite format (not included; see [MODEL.md](MODEL.md)) |
| Voice | Android Text-to-Speech |
| Build | Gradle 9.6.0, Android Gradle Plugin 9.4.1 |

## Getting started

1. Install Android Studio and the Android SDK required by this project (API 37).
2. Clone this repository and open the project root in Android Studio.
3. Read [MODEL.md](MODEL.md) and obtain a model file only from a source whose terms permit your intended use.
4. Place the authorised model at `app/src/main/assets/yolov8n.tflite`.
5. Sync Gradle, connect an Android device running Android 8.0 (API 26) or later, and run the `app` configuration.
6. Grant camera permission when prompted.

**Important:** The model file is intentionally not committed. The application expects the file at the path above. The current implementation requests LiteRT GPU acceleration and does not yet provide a CPU fallback; devices without compatible GPU delegate support may fail to initialise inference.

## Tests and verification

The repository is being prepared with JVM unit tests for detection stabilisation and horizontal position analysis. **Automated CI is not currently enabled.** A first CI attempt failed because the public repository did not yet contain the Gradle wrapper (`./gradlew`) or Android project files. The workflow was removed rather than leaving a knowingly broken check in place. CI should be re-enabled only after the complete Android source project and wrapper have been published. Even a green CI run would not establish real-world detection accuracy, device compatibility, accessibility, or safety.

No verified field-test results, accuracy benchmark, latency benchmark, battery measurements, or user-study results are currently published. Add genuine screenshots and measured results only after testing the app on physical devices.

## Known limitations

- Horizontal image position is not physical distance or direction-of-travel guidance.
- Objects are stabilised by class ID, not tracked as unique physical instances.
- Multiple objects of the same class are not independently tracked.
- GPU delegate support is currently required; CPU fallback is not implemented.
- Detection can fail due to lighting, occlusion, motion blur, camera angle, model limitations, or device performance.
- English voice output depends on the speech engine and language data installed on the device.

## Roadmap

- [ ] Publish the cleaned Android application source and Gradle project files.
- [ ] Add unit tests and verify the automated workflow.
- [ ] Confirm the exact model source and redistribution licence.
- [ ] Add CPU fallback and test GPU compatibility across devices.
- [ ] Capture genuine app screenshots and record reproducible device tests.
- [ ] Measure latency, battery use, and detection performance under documented conditions.
- [ ] Conduct accessibility-focused testing with appropriate safeguards.

## Licence

Project-authored source code is intended to be licensed under the MIT License once the source release is complete. Third-party libraries remain under their respective licences. The YOLO model is excluded from this repository and is **not** covered by a project source-code licence. See [MODEL.md](MODEL.md) before obtaining or using a model.
