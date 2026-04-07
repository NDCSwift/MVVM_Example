# 🏗️ MVVM Example
A SwiftUI project demonstrating the Model-View-ViewModel architecture pattern — clean separation of data, logic, and UI.

---

## 🤔 What this is
This project shows how to structure a SwiftUI app using MVVM. It separates the data layer (Model), business logic and state (ViewModel with `@Observable` or `ObservableObject`), and the presentation layer (View). A practical reference for keeping SwiftUI views thin and testable.

## ✅ Why you'd use it
- **ViewModel pattern** — Shows how to move business logic out of views and into a dedicated `@Observable` or `ObservableObject` class
- **Clean state ownership** — Demonstrates how Views bind to ViewModel state without directly managing data
- **Testable architecture** — Structures the app so the ViewModel can be unit tested independently of the UI

## 📺 Watch on YouTube
[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/ellNNYTJBwg)

> This project was built for the [NoahDoesCoding YouTube channel](https://www.youtube.com/@NoahDoesCoding97).

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/NDCSwift/MVVM_Example.git
cd MVVM_Example
```

### 2. Open in Xcode
Double-click `MVVM_Example.xcodeproj`.

### 3. Set Your Development Team
In Xcode: **TARGET → Signing & Capabilities → Team** — select your team.

### 4. Update the Bundle Identifier
Change `com.example.MyApp` to a unique reverse-domain ID.

## 🛠️ Notes
- If you see a code signing error, verify Team and Bundle ID are set.

## 📦 Requirements
- Xcode 15+
- iOS 16+

📺 [Watch the guide on YouTube](https://youtu.be/ellNNYTJBwg)
