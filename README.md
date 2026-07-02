# MiBanco - App Clientes

Aplicación Flutter de autoservicio para clientes de MiBanco. Incluye acceso
con DNI, perfil, cuentas de ahorro, créditos, cronograma, movimientos y
operaciones conectadas al Core Mobile.

## Identidad visual

La interfaz usa la paleta verde y amarilla de MiBanco y el logo oficial del
proyecto ubicado en `assets/branding/mibanco_logo.png`.

## Ejecución local

```bash
flutter pub get
flutter run -d chrome --dart-define=CORE_BASE_URL=http://127.0.0.1:8003
```

Credenciales demo:

- DNI: `72028183`
- Clave: `12345`

La API debe estar disponible en el puerto `8003`.

## Build web

```bash
flutter build web --release \
  --dart-define=CORE_BASE_URL=https://api.example.com
```

Para despliegue, configura `CORE_BASE_URL` con la URL pública del backend. No
subas archivos `.env` ni secretos al repositorio.
