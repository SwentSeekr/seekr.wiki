# 🏗️ Architecture

---

## Figma Diagram (screenshot)

<img width="777" height="400" alt="image" src="https://github.com/user-attachments/assets/75d9ffa8-991c-418e-b5a3-1bd1ee1e4ac3" />

---

## 🧩 System Overview

| Layer | Technology |
|--------|-------------|
| **Frontend** | Android (Kotlin + Jetpack Compose) |
| **Backend** | Firebase (Firestore, Auth, Storage) |
| **Auth** | Google Sign-In |
| **CI/CD** | GitHub Actions |
| **Testing** | JUnit, Kaspresso, Espresso, Robolectric |

---

## 🗂️ Project Structure

TreasureHuntApp/
├── app/ # Main Android module
│ ├── src/
│ ├── build.gradle.kts
│ └── google-services.json (ignored)
├── gradle/
│ └── libs.versions.toml
├── .github/
│ └── workflows/
│ └── ci.yml
├── build.gradle.kts
└── README.md


---

## 🗄️ Firebase Backend

- **Firestore** – stores hunts and player progress  
- **Authentication** – handles Google Sign-In  
- **Storage** – reserved for media (optional)  

Secrets such as `google-services.json` are **not committed**.  
They are stored as **GitHub Secrets** and decoded during CI.

---

## 🔐 Security Practices

- `google-services.json` excluded via `.gitignore`
- Secrets handled in CI using Base64 encoding
- Protected `main` branch to prevent direct pushes

