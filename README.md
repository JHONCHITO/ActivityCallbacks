@"
# Ejercicio 2.01 – Callbacks del ciclo de vida de una Activity (Jetpack Compose, API 34)

Este proyecto demuestra **todas las devoluciones de llamada (callbacks) del ciclo de vida** de una `Activity`
y cómo observar su flujo en **Logcat** y en pantalla usando **Jetpack Compose**.

> onCreate → onStart → onResume → (onPause → onStop → onRestart) → onStart → onResume → … → onPause → onStop → onDestroy

---

## 🎥 Video (≤ 5 min)
[Ver video](https://youtu.be/D3dnysTHI5Q)

---

## 🧰 Stack técnico
- Kotlin + Jetpack Compose
- Android Gradle Plugin 8.x
- compileSdk 34, minSdk 24+ (recomendado 26+)
- Material 3, Activity KTX

---

## ✅ Objetivos
- Mostrar en UI y Logcat cuándo se dispara cada callback:
  `onCreate`, `onStart`, `onResume`, `onPause`, `onStop`, `onRestart`, `onDestroy`
- Reproducir escenarios: rotación, Home, volver, matar proceso.
- Relación ciclo de vida ↔ recomposición en Compose.

---

## ▶️ Cómo ejecutar
1. Abrir en Android Studio.
2. Sync Gradle.
3. Elegir emulador/dispositivo (API 34).
4. Run.

---

## 🔎 Pruebas rápidas
| Acción | Callbacks esperados |
|---|---|
| Abrir app | onCreate → onStart → onResume |
| Home | onPause → onStop |
| Volver desde recientes | onRestart → onStart → onResume |
| Rotar | onPause → onStop → onDestroy → onCreate → onStart → onResume |
| Back | onPause → onStop → onDestroy |

### Logcat
- **Tag:** `ActivityLifecycle`
- Nivel: INFO

---

## 🧩 Snippet clave
```kotlin
class MainActivity : ComponentActivity() {
  private fun log(m: String) = Log.i("ActivityLifecycle", m)
  override fun onCreate(b: Bundle?) { super.onCreate(b); log("onCreate"); setContent { /* UI */ } }
  override fun onStart()   { super.onStart();   log("onStart") }
  override fun onResume()  { super.onResume();  log("onResume") }
  override fun onPause()   { super.onPause();   log("onPause") }
  override fun onStop()    { super.onStop();    log("onStop") }
  override fun onRestart() { super.onRestart(); log("onRestart") }
  override fun onDestroy() { super.onDestroy(); log("onDestroy") }
}
