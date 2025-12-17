# 🏗️ Architecture

---

## Figma Diagram (screenshot)
![diagram m3](https://github.com/user-attachments/assets/58fa4358-8775-42a6-b3f4-4e58ced4eca1)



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

