# 📷 Camclick (CamCraft) ✨

**Camclick** (also known as **CamCraft**) is a feature-rich, beautifully designed Android camera application built with **Kotlin**, **Jetpack Compose (Material 3)**, and **CameraX**. Featuring a pastel aesthetic with custom sparkle canvas effects, advanced camera controls, a built-in MediaStore photo gallery, and an EXIF metadata inspector & photo editor.

---

## 🌟 Key Features

### 📷 Advanced Camera Engine
- **Live Feed & Lens Switching**: Real-time preview with seamless switching between front and rear cameras.
- **Flash Control**: Toggle between Flash OFF, Flash ON, and Flash AUTO modes.
- **Rule-of-Thirds Grid**: Toggleable 3x3 framing grid overlay for precise composition.
- **Countdown Timer**: 3s, 5s, and 10s configurable photo timers with visual countdown overlay.
- **Burst Mode**: Quick 5x continuous shot capture.
- **GPS Geotagging**: Embed current location metadata directly into captured photos using device Location services.

### ⚙️ Customizable Settings
- **Save Location Types**:
  - 📂 **Public**: Saves to `Pictures/CamCraft` in shared external storage.
  - 🔒 **Private**: Saves inside the app's internal private storage directory.
  - 📁 **Custom (SAF)**: Pick any folder on the device using Android's Storage Access Framework.
- **Image Format**: Choose between **JPEG** and **PNG**.
- **Resolution Selector**: Choose resolution targets (**High - 1080p**, **Medium - 720p**, **Low - 480p**).

### 🖼️ Photo Gallery & Slider
- **Media Grid**: 3-column grid displaying all photos captured by the app.
- **Swipeable Photo Viewer**: Full-screen dialog with horizontal left/right swipe navigation (`HorizontalPager`) and page indicators.
- **Instant Thumbnail**: Live thumbnail preview of the latest photo on the camera shutter panel.

### ✂️ Editor & EXIF Metadata Viewer
- **Photo Manipulation**: Rotate photos by 90° or crop to a 1:1 square ratio.
- **EXIF Metadata Inspector**: View detailed photo details including Date/Time, Image Resolution, and GPS Geotag coordinates (Latitude & Longitude).
- **Save Copy & Share**: Save edited copies to MediaStore or share directly to other apps via standard Android Intents.

---

## 🛠️ Tech Stack & Architecture

- **Language**: [Kotlin](https://kotlinlang.org/)
- **UI Framework**: [Jetpack Compose](https://developer.android.com/jetpack/compose) with Material 3 Design
- **Camera API**: [CameraX 1.4.1](https://developer.android.com/training/camerax) (`camera-core`, `camera-camera2`, `camera-lifecycle`, `camera-view`)
- **Metadata**: AndroidX [ExifInterface 1.4.0](https://developer.android.com/reference/androidx/exifinterface/media/ExifInterface)
- **Asynchronous Execution**: Kotlin Coroutines & Flow
- **Dependency Management**: Gradle Version Catalog (`gradle/libs.versions.toml`)

---

## 📁 Project Structure

```text
Camclick/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/camclick/
│   │   │   ├── MainActivity.kt        # Main Entry point & Navigation Router
│   │   │   ├── CameraScreen.kt        # CameraX Live Feed & Controls UI
│   │   │   ├── GalleryScreen.kt       # MediaStore Photo Grid & Swipe Viewer
│   │   │   ├── EditImageScreen.kt     # Image Editor & EXIF Metadata Inspector
│   │   │   └── ui/theme/              # Material 3 Pastel Colors, Theme & Typography
│   │   └── AndroidManifest.xml        # App Permissions & Component Declarations
│   └── build.gradle.kts               # App Module Build Configuration
├── gradle/
│   └── libs.versions.toml             # Centralized Version Catalog
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- **Android Studio**: Ladybug / 2024.x or newer recommended
- **JDK**: Java 11 or higher
- **Android Device / Emulator**: Running Android 7.0 (API level 24) or higher *(Camera feature requires a physical device or emulator with camera support)*

### Installation & Build

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-username/Camclick.git
   cd Camclick
   ```

2. **Open in Android Studio**:
   - Launch Android Studio, select **Open**, and navigate to the `Camclick` folder.

3. **Sync & Build**:
   - Allow Gradle to download dependencies and sync the project structure.
   - Run the app using `./gradlew assembleDebug` or click **Run (Shift + F10)** in Android Studio.

---

## 🔑 Required Permissions

| Permission | Purpose |
| :--- | :--- |
| `android.permission.CAMERA` | Required to capture photos and render live camera feed |
| `android.permission.ACCESS_FINE_LOCATION` | Required for embedded GPS geotagging metadata |
| `android.permission.ACCESS_COARSE_LOCATION` | Fallback location provider for geotagging |
| `android.permission.READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE` | Required to load saved photos into the gallery |
| `android.permission.WRITE_EXTERNAL_STORAGE` | Required on API 28 and below to save captured photos |

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
