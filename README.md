<div align="center">
  <img src="assets/nextdns-perapp-icon-github.png" alt="NextDNS Per-App Icon" width="128" />
  <h1>NextDNS Per-App</h1>
  <p>
    <strong>Cliente NextDNS (DNS-over-HTTPS) selectivo por aplicación para Android, sin root.</strong>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Android-10%2B%20(API%2029--35)-3DDC84?logo=android&logoColor=white" alt="Android 10+" />
    <img src="https://img.shields.io/badge/Kotlin-2.1-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin" />
    <img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
    <img src="https://img.shields.io/badge/DNS-DoH%20HTTP%2F2-0EA5E9" alt="DoH" />
  </p>
</div>

---

## ¿Qué hace NextDNS Per-App?

El DNS Privado nativo de Android es global y no permite decidir qué aplicaciones usan NextDNS y cuáles no. **NextDNS Per-App** resuelve esa limitación mediante un `VpnService` local en modo **solo-DNS**:

- **Sin penalización de velocidad ni batería:** el túnel únicamente captura las consultas DNS (`UDP/53`) de las aplicaciones elegidas; el resto del tráfico sale directamente por Wi-Fi o datos móviles.
- **Sin root:** funciona en cualquier dispositivo Android 10 o superior usando la API oficial `VpnService`.

## Características principales

- **Inicio de sesión web oficial con NextDNS:** sincroniza automáticamente tus perfiles tras iniciar sesión y activa la protección por defecto, con acceso directo para crear cuenta nueva.
- **Filtrado selectivo por aplicación:**
  - Pestañas organizadas en **Usuario**, **Sistema** y **Habilitadas** con contadores en vivo.
  - Buscador por nombre o nombre de paquete, botón **Marcar todas** y selección masiva por categoría.
  - Dos modos de funcionamiento: *Solo elegidas* o *Todas menos...*.
- **Control rápido desde la notificación y Quick Settings:**
  - Desactiva NextDNS durante **10 min**, **30 min** (con reactivación automática incluso en reposo) o **Siempre**.
  - Acceso rápido (*Tile*) en la cortina de ajustes del sistema.
- **Motor DNS robusto:**
  - Reenvío **DoH HTTP/2** con sockets protegidos (`VpnService.protect`) y respuesta inmediata `TCP RST+ACK` a sondeos DoT (`853`) para evitar bloqueos de red.
  - Soporte opcional para **IPv6** e intercepción de DNS hardcodeados (`8.8.8.8`, `1.1.1.1`).
  - Registro en vivo de las últimas consultas DNS interceptadas con latencia en milisegundos.
  - Detector automático de conflictos con el DNS Privado manual de Android.
- **Personalización completa (Material 3):**
  - Modos **Sistema**, **Claro**, **Oscuro** y **AMOLED** (negro puro `#000000`), más opción AMOLED automática en modo sistema.
  - Colores dinámicos del fondo de pantalla (**Material You**) y **8 paletas de color** integradas.

## Compilación

Requisitos: **Android Studio** con **JDK 17** y **Android SDK 35**.

```bash
git clone [https://github.com/TU_USUARIO/NextDnsPerApp.git](https://github.com/TU_USUARIO/NextDnsPerApp.git)
cd NextDnsPerApp
./gradlew assembleRelease
