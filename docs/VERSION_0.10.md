# Versión 0.10 — Corrección de compilación Android

- Se retiró `usb_serial` porque no se utiliza en el código Dart y su módulo Android antiguo falla con Gradle moderno (`jcenter()` y configuración Kotlin/Android).
- Se actualizó la versión de la aplicación a `0.10.0+10`.
- El flujo de Codemagic ahora ejecuta `flutter create --no-pub` para separar la generación de la estructura Android de la resolución de paquetes.
- La resolución de dependencias queda en el paso independiente `flutter pub get`, seguido de `flutter build apk --release`.

La impresión térmica ESC/POS por USB no está implementada actualmente y deberá integrarse más adelante con una biblioteca compatible con el Gradle/Android Plugin actual.
