<!--
VisionAssit — project landing page
Implementation details below were checked against the supplied Android project archive.
-->

<div align="center">

# VisionAssit

### On-device object detection with directional voice feedback for Android

A mobile computer-vision prototype that analyses live camera frames, identifies familiar objects, estimates their horizontal position, and announces selected detections aloud.

<br/>

![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)
![CameraX](https://img.shields.io/badge/Camera-CameraX-4285F4)
![LiteRT](https://img.shields.io/badge/Inference-LiteRT-34A853)
![Status](https://img.shields.io/badge/Status-Prototype-orange)

</div>

---

## Overview

VisionAssit explores how an Android phone can provide simple, spoken awareness of objects in the camera's field of view. It combines a live CameraX feed with a YOLOv8n model running through LiteRT, then converts selected detections into left, ahead, or right voice announcements.

The current implementation focuses on the **AI Vision module**: camera-frame processing, object detection, horizontal position estimation, detection stabilisation, visual overlays, and text-to-speech feedback.

> **Important:** VisionAssit is a prototype, not a certified mobility aid. It does not measure distance, detect every hazard, or provide safe route guidance. It must not replace a white cane, guide dog, or other established mobility support.

## What it does

- Reads frames from the Android device's back camera using CameraX.
- Preprocesses frames for a 640 × 640 YOLO model input.
- Runs on-device inference with the bundled YOLOv8n TensorFlow Lite model through LiteRT's GPU accelerator.
- Decodes detections across the model's 80 COCO classes.
- Filters duplicate detections with class-aware non-maximum suppression.
- Divides the image horizontally into **left**, **centre**, and **right** regions.
- Stabilises detections and direction changes across consecutive inference frames.
- Draws bounding boxes, class labels, and confidence values over the camera preview.
- Uses Android Text-to-Speech to announce a selected object and its direction.

## How the pipeline works

```mermaid
flowchart TD
    A[CameraX back-camera feed] --> B[ImageAnalysis]
    B --> C[Frame preprocessing]
    C --> D[640 × 640 RGB tensor]
    D --> E[YOLOv8n via LiteRT GPU]
    E --> F[Output decoding]
    F --> G[Confidence filtering + class-aware NMS]
    G --> H[Detection stabilisation]
    H --> I[Left / centre / right analysis]
    I --> J[Bounding-box overlay]
    I --> K[Android Text-to-Speech]
```

### Detection and feedback flow

1. **Capture:** CameraX supplies frames from the back camera. The analysis pipeline uses `STRATEGY_KEEP_ONLY_LATEST` to avoid building up a queue of stale frames.
2. **Preprocess:** The image is rotated as needed, resized with aspect ratio preserved, letterboxed to 640 × 640, converted to RGB, and normalised to floating-point values in the 0–1 range.
3. **Infer:** LiteRT executes the YOLOv8n model using the GPU accelerator.
4. **Decode and filter:** The detector decodes the model output, applies a 0.40 confidence threshold, then performs class-aware NMS with an IoU threshold of 0.45. At most 10 detections are retained per inference.
5. **Stabilise:** A class must appear in two consecutive AI frames before it is treated as confirmed.
6. **Locate horizontally:** The frame is split into three zones. The centre zone spans approximately 35%–65% of the model-frame width; positions outside it are classified as left or right. A changed direction must persist across consecutive frames before the new direction is accepted.
7. **Respond:** Confirmed detections are drawn on the preview and passed to Android Text-to-Speech. The announcer selects the highest-confidence eligible detection and applies a four-second cooldown per class-and-direction pair.

## Technology stack

| Area | Technology |
|---|---|
| Application | Native Android |
| Language | Kotlin |
| UI | Jetpack Compose |
| Camera | CameraX 1.5.3 |
| On-device inference | Google AI Edge LiteRT 2.1.0 |
| Detection model | YOLOv8n, TensorFlow Lite format |
| Voice feedback | Android Text-to-Speech |
| Build system | Gradle 9.6.0 |
| Android Gradle Plugin | 9.4.1 |
| Minimum Android SDK | API 26 |
| Compile / target SDK | API 37 |
| Java source compatibility | Java 11 |

## Repository status

The implementation has been reviewed from the supplied Android Studio project archive. This first GitHub update publishes the project documentation; the full application source is still being prepared for a clean repository release.

The source archive contained generated Gradle state, build outputs, an APK, and machine-specific IDE files. Those items should not be committed as application source. The source release should contain the Kotlin code, Android resources, Gradle configuration, wrapper files, and the model only after its origin and redistribution terms are documented.

## Current implementation details

| Component | Current behaviour |
|---|---|
| Camera analysis | Back camera; latest-frame strategy |
| AI processing interval | Approximately one inference cycle every 500 ms |
| Model input | 640 × 640 RGB, normalised float values |
| Model classes | 80 COCO categories |
| Confidence threshold | 0.40 |
| NMS IoU threshold | 0.45 |
| Maximum retained detections | 10 per inference |
| Detection confirmation | Two consecutive AI frames, tracked by class |
| Position zones | Left / centre / right |
| Direction-change confirmation | Two consecutive AI frames |
| Voice language | English (US) preference |
| Voice rate | 1.1× |
| Announcement policy | Highest-confidence eligible detection; one announcement per AI cycle |
| Repeat suppression | Four seconds per class-and-direction pair |

These values describe the current code configuration; they are **not** claims of measured accuracy, latency, or real-world reliability.

## Build and run

Once the application source has been published to this repository:

1. Install Android Studio with Android SDK Platform 37.
2. Open the project root in Android Studio.
3. Allow Gradle to sync and download the configured dependencies.
4. Connect an Android device running Android 8.0 (API 26) or later.
5. Grant camera permission when prompted.
6. Run the `app` configuration.

The project requests the LiteRT GPU accelerator when loading the model. The current implementation does not provide a CPU fallback, so compatible GPU delegate support is required for inference.

## Known limitations

- **No distance estimation:** left / centre / right describes horizontal image position only. It does not tell the user how far away an object is.
- **No obstacle avoidance:** the app does not calculate collision risk, safe paths, or walking instructions.
- **Class-based stabilisation:** detections are stabilised by class ID, not by unique object tracking. Multiple objects of the same class are not independently tracked.
- **GPU dependency:** model loading requests GPU acceleration; a CPU fallback is not implemented.
- **Voice availability:** English voice output depends on the speech engine and language data installed on the device.
- **Limited automated tests:** the included test files are Android Studio template tests; they do not validate the object-detection pipeline.
- **No published field results:** accuracy, device compatibility, latency, battery consumption, and usability have not yet been established through documented testing.

## Roadmap

- [ ] Publish the cleaned Android Studio source project.
- [ ] Document the YOLOv8n model's origin and applicable licence.
- [ ] Add unit tests for preprocessing, output decoding, NMS, position analysis, and stabilisation.
- [ ] Add a CPU fallback or clearly validate supported GPU devices.
- [ ] Test on multiple Android devices and publish measured results.
- [ ] Add genuine application screenshots and a short demonstration video.
- [ ] Evaluate object-instance tracking and more useful spoken feedback.

## Safety note

VisionAssit is an experimental computer-vision project. Object detection can fail because of lighting, camera angle, occlusion, motion blur, model limitations, or device performance. A missing announcement must never be interpreted as proof that an area is clear. Do not rely on this prototype for independent travel or safety-critical decisions.

## Licence and model attribution

No repository licence has been specified yet. Until a licence is added, the source should not be assumed to be available for reuse. The bundled model's provenance and redistribution terms also need to be documented before the model is published.

---

<div align="center">

**VisionAssit** · An Android computer-vision prototype

Built with Kotlin, CameraX, LiteRT, and YOLOv8n.

</div>
