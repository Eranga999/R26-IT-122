# HeritageAR – AI-Powered Offline AR Heritage Exploration System

---

## 📌 Project Overview

HeritageAR is a final-year research-based mobile application designed to provide immersive offline augmented reality (AR) experiences for cultural heritage sites.

The system integrates:

- On-device AI landmark recognition
- Augmented Reality (AR) overlays
- Offline SQLite database
- Optional Retrieval-Augmented Generation (RAG)
- GPS-free visual landmark navigation

This project eliminates internet dependency and provides real-time contextual heritage exploration.

---

## 🎯 Research Objectives

1. Develop fine-grained landmark & sub-landmark recognition.
2. Provide immersive AR visualization.
3. Enable fully offline contextual information retrieval.
4. Reduce GPS dependency using vision-based tracking.
5. Deliver educational and interactive heritage experiences.

---

## 🏗 System Architecture

Camera Feed  
↓  
TensorFlow Lite Model (Landmark Detection)  
↓  
Landmark ID  
↓  
SQLite Database  
↓  
AR Overlay Rendering  
↓  
Optional Offline RAG Assistant  

---

## 🛠 Technology Stack

| Component | Technology |
|------------|------------|
| Mobile Framework | Flutter |
| AR Engine | ar_flutter_plugin (ARCore) |
| AI Model | PyTorch → TensorFlow Lite |
| Database | SQLite (sqflite) |
| Model Inference | tflite_flutter |
| Backend | Not Required (Fully Offline) |

---

## 📂 Project Structure

```
R26-IT-122/
│
├── android/
├── ios/
├── assets/
│   ├── models/
│   │   └── landmark_model.tflite
│   ├── images/
│   ├── embeddings/
│
├── lib/
│   ├── main.dart
│   │
│   ├── core/
│   │   ├── constants/
│   │   ├── theme/
│   │   └── utils/
│   │
│   ├── features/
│   │   ├── home/
│   │   ├── camera/
│   │   ├── recognition/
│   │   ├── ar/
│   │   ├── database/
│   │   └── rag/
│   │
│   └── widgets/
│
├── pubspec.yaml
└── README.md
```

---

## 🚀 Installation & Setup Guide

### 1️⃣ Install Required Software

- Flutter SDK (Latest Stable)
- Android Studio
- VS Code (Optional)
- Python 3.10+
- Git

Check Flutter installation:

```
flutter doctor
```

Fix all reported issues before continuing.

---

### 2️⃣ Create Flutter Project

```
flutter create R26-IT-122
cd R26-IT-122
```

---

### 3️⃣ Add Required Dependencies

Edit `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter

  camera: ^0.10.5
  tflite_flutter: ^0.10.4
  sqflite: ^2.3.0
  path_provider: ^2.1.1
  ar_flutter_plugin: ^0.7.3
```

Run:

```
flutter pub get
```

---

### 4️⃣ Android Configuration

Open:

```
android/app/src/main/AndroidManifest.xml
```

Add inside `<manifest>`:

```xml
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-feature android:name="android.hardware.camera.ar" android:required="false"/>
```

Ensure minimum SDK version is 24 or above:

```
android/app/build.gradle
```

```
minSdkVersion 24
```

---

### 5️⃣ Add Model File

Place trained model inside:

```
assets/models/landmark_model.tflite
```

Update `pubspec.yaml`:

```yaml
flutter:
  assets:
    - assets/models/
    - assets/images/
    - assets/embeddings/
```

---

### 6️⃣ Run Application

```
flutter run
```

Use a real Android device that supports ARCore.

---

## 🧠 AI Model Training Pipeline

1. Collect dataset images (200–300 per class).
2. Organize folder structure:

```
dataset/
 ├── sigiriya/
 ├── dambulla/
 ├── polonnaruwa/
```

3. Train model using PyTorch (YOLOV8).
4. Convert trained model to TensorFlow Lite.
5. Quantize model for mobile optimization.
6. Place `.tflite` model inside assets folder.

---

## 🗄 Database Schema

SQLite Table:

```
CREATE TABLE landmarks(
  id INTEGER PRIMARY KEY,
  name TEXT,
  description TEXT
);
```

Stores:

- Landmark name
- Historical description
- Metadata

---

## 📊 Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Inference Time (ms)
- FPS Performance
- Memory Usage

---

## 🔐 Ethical Considerations

- No personal user data collected
- Fully offline system
- Consent required for field photography
- Academic research use only

---


### Offline Map and Wildlife Alert Service

HeritageAR now includes an offline map focused on the Sigiriya heritage area. Locally bundled geographic data is used to display landmarks, sub-landmarks, walking paths, facilities, viewpoints, and wildlife warning areas without requiring an internet connection.

- GPS-based foreground monitoring while the offline map is open
- Offline elephant activity and Asian giant honeybee warning zones
- Approach, entry, and exit alert-state handling
- Local notifications and in-app safety warnings
- Local processing of location data; warning areas are approximate and do not track live animals

### Offline AR Signboard Translation

The application now provides camera-based offline signboard translation. It captures signboard images, performs on-device OCR, matches known heritage phrases, and uses an offline translation model or dictionary fallback when available.

- Signboard translation workflows for Sinhala, Tamil, and English
- Translated text overlaid on the captured camera view
- Confidence scoring and translation method/status information
- Support for directions, safety instructions, conservation notices, and heritage information
- Language resources must be available on the device; English OCR currently provides stronger recognition while Sinhala OCR requires further improvement

### Feature Integration

These features extend fine-grained landmark detection into a complete offline heritage exploration workflow by combining landmark recognition, local heritage information, offline mapping, camera-based multilingual signboard translation, and location-aware visitor safety alerts.

---

## 📈 Future Enhancements

- 3D historical reconstruction
- Advanced on-device RAG integration

---

## 📝 Research Contribution

This project contributes to:

- Offline AR heritage systems
- Fine-grained landmark detection
- On-device AI deployment
- Sustainable cultural education technologies

