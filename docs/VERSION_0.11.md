# Versión 0.11.0 — Corrección de exportación Excel

## Corrección
- Se quitaron los modificadores `const` de las instancias `TextCellValue` en `lib/features/report_exporter.dart`.
- En la versión de `excel` declarada por el proyecto (`^4.0.6`), `TextCellValue` no admite invocación `const`; el uso anterior impedía compilar el código Dart.
- No se cambió el contenido ni la estructura de los reportes PDF/Excel.

## Versión
- `pubspec.yaml`: `0.11.0+11`.

## Verificación local
- Se comprobó que ya no quedan ocurrencias de `const TextCellValue` en el código fuente.
- El entorno de trabajo no dispone de Flutter/Dart para ejecutar `flutter analyze` o compilar; la confirmación final debe realizarse en Codemagic.
