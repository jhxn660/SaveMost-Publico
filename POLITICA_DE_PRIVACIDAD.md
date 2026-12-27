# Política de privacidad — SaveMost

> **Estado:** **BORRADOR TÉCNICO SUJETO A REVISIÓN JURÍDICA** *(no constituye asesoría legal ni política comercial definitiva).*
>
> **Última actualización técnica:** 2026-12-27 · **Versión de referencia:** `0.1.0`
>
> **Titular / Responsable del tratamiento:** `[PENDIENTE: nombre legal o razón social del titular]`
>
> **Domicilio / Ciudad:** `[PENDIENTE: ciudad y país]`
>
> **Correo de privacidad / PQR:** `[PENDIENTE: correo electrónico oficial de contacto]`

---

## 1. Principio fundamental: 100 % local (*local-first*)

En su versión `0.1.0`, **SaveMost opera completamente sin conexión a Internet**:
- La aplicación **no** solicita permisos `INTERNET`, `ACCESS_NETWORK_STATE`, lectura/envío de SMS ni acceso total al almacenamiento (`MANAGE_EXTERNAL_STORAGE`).
- No existen servidores propios, cuentas en la nube, publicidad, analítica de terceros ni telemetría externa.
- Todos tus datos permanecen exclusivamente en tu dispositivo Android.

---

## 2. Datos tratados localmente en tu dispositivo

1. **Información financiera registrada por ti:** cuentas (alias, tipo y moneda), saldos iniciales, movimientos contables, tarjetas, préstamos, deudas, presupuestos, metas de ahorro (con fotografías opcionales locales cifradas), gastos fijos y suscripciones.
2. **Metadatos mínimos de notificaciones bancarias (solo si activas esta función opcional):** entidad, importe, fecha, concepto corto limpio, tipo sugerido, nivel de confianza y claves de deduplicación. **SaveMost no almacena el cuerpo completo de las notificaciones ni códigos OTP.**
3. **Preferencias locales:** identidad visual (**Emerald Elite**, **Forest Classic** o **Violeta Prestige**), modo claro/oscuro/sistema, política de bloqueo biométrico y configuración de captura.
4. **Auditoría técnica local:** registros internos de integridad contable y mantenimiento (sin descripciones ni importes eliminados durante limpiezas protegidas).
5. **Modelos de IA local (opcionales):** archivos GGUF elegidos manualmente por ti mediante el selector de archivos de Android (SAF). Las consultas no salen del teléfono y el historial del chat vive únicamente en memoria durante la sesión.

**Datos que SaveMost NO solicita ni almacena:** contraseñas bancarias, PIN bancarios, CVV, números completos de tarjeta o cuenta, datos biométricos (procesados exclusivamente por Android) ni ubicación GPS.

---

## 3. Permisos utilizados

| Permiso / Acceso | Carácter | Finalidad |
|---|---|---|
| Acceso a notificaciones (`NotificationListenerService`) | Opcional | Detectar movimientos únicamente de las 5 apps bancarias seleccionadas localmente. SaveMost funciona al 100 % sin este permiso. |
| Notificaciones (`POST_NOTIFICATIONS`) | Opcional (Android 13+) | Enviar recordatorios locales de vencimiento de suscripciones. |
| Biometría (`BiometricPrompt`) | Configurable | Desbloquear la interfaz de SaveMost y re-autenticar acciones críticas. |
| Selector de archivos de Android (SAF) | Bajo acción expresa | Importar o exportar respaldos `.finbk`, fotos de metas, reportes PDF/CSV o modelos GGUF. |

---

## 4. Seguridad y almacenamiento

- Base de datos local cifrada con **SQLCipher `4.14.0`** y clave aleatoria protegida mediante **Android Keystore (`AES-256-GCM`)**.
- Copias automáticas en la nube de Android deshabilitadas (`allowBackup = false`).
- Respaldos portables `.finbk` cifrados con `PBKDF2WithHmacSHA256` + `AES-256-GCM` (*zero-knowledge*: perder la contraseña impide recuperar la copia).
- Protección contra capturas de pantalla (`FLAG_SECURE`) activada por defecto.

---

## 5. Conservación, eliminación y marco legal (Colombia)

- **Transferencias a terceros en `0.1.0`:** **ninguna.** El titular no recibe ni accede a los datos almacenados localmente en tu teléfono.
- **Conservación y eliminación:** tú controlas directamente tus datos (edición, exportación `.finbk`/PDF/CSV, restablecimiento protegido del historial o desinstalación completa de la app).
- **Referencia normativa colombiana:** Ley 1581 de 2012 y Decreto Reglamentario 1377 de 2013 (compilado en el DUR 1074 de 2015). Si en el futuro se habilitan canales de soporte por correo, sitio web o integraciones autorizadas de Open Finance (Decreto 0368 de 2026), deberá publicarse una versión definitiva aprobada por asesoría jurídica y recabar autorización previa, expresa e informada cuando corresponda.
