# Seguridad — SaveMost

SaveMost está diseñada para proteger tu información financiera de manera local en tu teléfono Android. **No** ha sido sometida aún a una auditoría criptográfica ni prueba de penetración externa independiente.

---

## Cómo protege SaveMost tus datos

- **Sin conexión a Internet en `0.1.0`:** la aplicación no declara permisos `INTERNET` ni `ACCESS_NETWORK_STATE`, ni permisos de lectura o envío de SMS.
- **Cifrado en reposo:** base de datos local protegida con **SQLCipher `4.14.0`** y clave administrada por **Android Keystore (`AES-256-GCM`)**.
- **Protección ante errores:** ante un fallo de descifrado, SaveMost **no** borra ni reinicia automáticamente tu base de datos.
- **Bloqueo de interfaz:** soporte de huella o credencial del dispositivo (**BiometricPrompt**) y bloqueo de capturas de pantalla (`FLAG_SECURE`) activado por defecto.
- **Respaldos portables seguros:** archivos `.finbk` cifrados con `PBKDF2WithHmacSHA256` + `AES-256-GCM` (*zero-knowledge*).
- **Copias en la nube de Android deshabilitadas:** `allowBackup = false`.
- **Verificación de descargas:** cada versión oficial publicada en **Releases** incluirá su suma de verificación **SHA-256** para comprobar que el APK no fue alterado.

---

## Cómo reportar una vulnerabilidad

**Por favor NO publiques fallos de seguridad en incidencias públicas.**

- **Canal privado preferido:** *GitHub Private Vulnerability Reporting* (`Security → Advisories → Report a vulnerability`) en el repositorio [`jhxn660/SaveMost-Publico`](https://github.com/jhxn660/SaveMost-Publico) una vez habilitado.
- **Correo privado de seguridad:** `[PENDIENTE: correo privado de seguridad del propietario]`

Incluye la versión de SaveMost afectada, versión de Android, pasos para reproducir con **datos ficticios** y una descripción del posible impacto.
