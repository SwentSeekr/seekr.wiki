# ⚙️ CI/CD Pipeline

---

## 🧩 Workflow: `CI - Test Runner`

Runs automatically on:
- Pushes to `main`
- Pull Request updates

---

## 🔁 Steps Overview

1. **Checkout repository**
2. **Decode Firebase config** (`GOOGLE_SERVICES` secret)
3. **Setup JDK 17**
4. **Enable Gradle caching**
5. **Assemble & lint** (`./gradlew assemble lint`)
6. **Run unit tests** (`./gradlew check`)
7. **Run instrumented tests** on emulator
8. **Generate coverage report**
9. **Upload results to SonarCloud**

---

## 🔑 Secrets Used

| Secret | Description |
|--------|-------------|
| `GOOGLE_SERVICES` | Base64-encoded `google-services.json` |
| `SONAR_TOKEN` | SonarCloud authentication token |

---

## 🧱 CI Key File Example

```yaml
- name: Decode google-services.json
  run: |
    echo "$GOOGLE_SERVICES" | base64 --decode > app/google-services.json
  env:
    GOOGLE_SERVICES: ${{ secrets.GOOGLE_SERVICES }}
