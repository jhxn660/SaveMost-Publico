# Historial de versiones — SaveMost

Aquí se documentan las versiones oficiales firmadas y publicadas en **GitHub Releases**:
<https://github.com/jhxn660/SaveMost-Publico/releases/latest>

---

## Versión `v0.1.0` — Publicada *(primera versión oficial)*

- **Estado:** **publicada (APK firmado disponible).**
- **Fecha de publicación:** 27/12/2026
- **Publicación oficial:** <https://github.com/jhxn660/SaveMost-Publico/releases/latest>
- **Instalador APK:** [`app-release.apk`](https://github.com/jhxn660/SaveMost-Publico/releases/latest/download/app-release.apk)
- **SHA-256:** `82DDCB3F18A03F7F5A072A6FC2DA3FACA876AA0C40709E4A043BF1137E0BB3B0`
- **Requisitos:** Android 12 (API 31) o superior · `arm64-v8a` recomendado.

### Características incluidas en `0.1.0`
- Libro contable de partida doble con aritmética entera exacta (`Long` / `BigDecimal`, sin coma flotante).
- Base de datos local cifrada (**Room `v7` + SQLCipher `4.14.0` + Android Keystore**).
- Bloqueo biométrico de interfaz (**BiometricPrompt** / credencial del dispositivo) y `FLAG_SECURE` por defecto.
- Panel principal con **Dinero disponible**, **Total de cuentas**, **Patrimonio neto**, ingresos frente a gastos y distribución de cuentas.
- Gestión de cuentas, bolsillos reservados, **saldos iniciales auditables**, movimientos, reversiones y conciliaciones.
- Tarjetas de crédito (ciclos y compras a cuotas), préstamos amortizables y deudas personales por pagar/cobrar.
- Planificación: módulo independiente de **Suscripciones**, gastos fijos recurrentes, presupuestos mensuales, metas de ahorro con fotos cifradas y estadísticas con exportación local **PDF** y **CSV**.
- Copias de seguridad cifradas **`.finbk`** (*zero-knowledge*) con restauración atómica.
- Tres identidades visuales de alto contraste (**Emerald Elite**, **Forest Classic**, **Violeta Prestige**) con modo claro, oscuro y sistema independientes, e icono **Tarjetas Escalonadas**.
- Automatización local opcional por notificaciones bancarias (sin SMS; analizadores en validación física).
- Asistente financiero local con 35 herramientas de solo lectura y soporte opcional `llama.cpp` (`b5598`) para modelos GGUF importados por el usuario.
- Pantalla integrada **`Configuración → Acerca de SaveMost → Licencias de terceros`**.

### Limitaciones conocidas de `0.1.0`
- Validación física continua (`androidTest` y analizadores bancarios) pendiente de cierre en dispositivo real.
- Benchmark físico del modelo opcional de IA local pendiente.
- Recordatorios locales de suscripciones sujetos a políticas de ahorro de batería de Samsung One UI.
- Nota técnica: `sqlcipher-android:4.14.0` Community usa **LibTomCrypt `1.18.2`** (se recomienda evaluar actualización a `4.14.1`+ en una próxima versión).
