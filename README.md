<p align="center">
  <img src="imagenes/savemost_icono.png" alt="Logotipo oficial de SaveMost" width="96" height="96" />
</p>

<h1 align="center">SaveMost</h1>

<p align="center">
  <strong>Finanzas personales en Android, 100 % locales, cifradas y de alta precisión contable.</strong>
</p>

<p align="center">

  <a href="https://github.com/jhxn660/SaveMost-Publico/releases/latest/download/app-release.apk"><strong>Descargar SaveMost v0.1.0 (APK)</strong></a>
  ·
  <a href="https://github.com/jhxn660/SaveMost-Publico/releases/latest">GitHub Releases</a>

  ·
  <a href="INSTALACION.md">Guía de instalación</a>
  ·
  <a href="PREGUNTAS_FRECUENTES.md">Preguntas frecuentes</a>
  ·
  <a href="HISTORIAL_VERSIONES.md">Historial de versiones</a>
</p>

---

> **Estado actual de publicación:** **SaveMost `v0.1.0` ya está disponible oficialmente en GitHub Releases (27 de diciembre de 2026).**
> - **Código fuente:** privado (no se distribuye en este repositorio).
> - **Instalador oficial (APK firmado):** disponible en [GitHub Releases](https://github.com/jhxn660/SaveMost-Publico/releases/latest) (`app-release.apk`).
> - **Google Play:** SaveMost **no** está publicada ni aprobada en Google Play.
> - **Licencia:** **Todos los derechos reservados.** SaveMost **no** es software *Open Source* ni concede derechos generales de copia, modificación o redistribución.
>
> **Aviso importante:** SaveMost **no** es un banco, **no** custodia dinero, **no** realiza transferencias ni pagos, **no** está afiliada a entidades bancarias ni proveedores de suscripciones y **no** brinda asesoría financiera, contable, tributaria ni jurídica personalizada.

---

## Descarga oficial

La primera versión oficial de **SaveMost (`v0.1.0`)** para Android ya está publicada en **GitHub Releases**:

- **Descarga directa (`app-release.apk`):** <https://github.com/jhxn660/SaveMost-Publico/releases/latest/download/app-release.apk>
- **Publicación oficial (Releases):** <https://github.com/jhxn660/SaveMost-Publico/releases/latest>
- **Versión:** `v0.1.0` · **Fecha de publicación:** 27 de diciembre de 2026
- **SHA-256 (`app-release.apk`):** `82DDCB3F18A03F7F5A072A6FC2DA3FACA876AA0C40709E4A043BF1137E0BB3B0`
- **Historial y notas de versiones:** [HISTORIAL_VERSIONES.md](HISTORIAL_VERSIONES.md)

> **Recomendación de seguridad:** descarga SaveMost **únicamente** desde la sección **Releases** de este repositorio y verifica el código **SHA-256** publicado junto al archivo APK antes de instalarlo. Nunca descargues instaladores `Debug`, APK sin firma ni archivos AAB desde enlaces de terceros.

---

## ¿Qué es SaveMost?

**SaveMost** es una aplicación Android pensada principalmente para usuarios en **Colombia** (moneda principal: peso colombiano **COP**) que desean llevar el control completo de su dinero en un solo lugar, **sin servidores en la nube, sin cuentas externas, sin publicidad y sin enviar datos financieros por Internet**.

Toda tu información se almacena cifrada directamente en tu teléfono mediante **SQLCipher** y **Android Keystore**.

---

## Características principales

- **Precisión contable de partida doble:** cada movimiento respeta el equilibrio contable real (`Σ débitos = Σ créditos`), usa aritmética entera exacta (sin redondeos de coma flotante) y calcula todos los saldos directamente desde el libro de asientos.
- **Cuentas, billeteras y efectivo:** organiza **Nequi**, **Nu**, **DaviPlata**, **Bancolombia**, **Davivienda**, otras cuentas bancarias, efectivo y bolsillos/cajitas de dinero reservado, incluyendo **saldos iniciales** auditables.
- **Transferencias propias sin doble conteo:** mover dinero entre tus propias cuentas no se registra como ingreso ni gasto. El GMF (**4x1000**) y otras comisiones son configurables por separado.
- **Panel principal y métricas claras:** consulta tu **Dinero disponible**, **Total de cuentas**, **Patrimonio neto**, ingresos frente a gastos, distribución de cuentas y alertas importantes en un vistazo.
- **Tarjetas, préstamos y deudas personales:** control de ciclos de corte y pago, compras a cuotas, préstamos amortizables (sistema francés), dinero que debes y dinero que te deben (separando capital de intereses).
- **Planificación financiera y suscripciones:**
  - Módulo independiente de **Suscripciones** con frecuencias flexibles, estados y recordatorios locales opcionales.
  - **Gastos fijos recurrentes** (sin generar cargos automáticos sin tu confirmación).
  - **Presupuestos mensuales** por categoría descontando reembolsos.
  - **Metas de ahorro** con seguimiento visual y fotografías locales opcionales cifradas.
  - **Estadísticas** mensuales, anuales y personalizadas con exportación local a **PDF** y **CSV**.
- **Automatización local opcional por notificaciones:** lectura complementaria opcional (`NotificationListenerService`) únicamente de las 5 apps bancarias colombianas seleccionadas, **sin permisos de SMS**, sin almacenar el cuerpo completo de las notificaciones y con conciliación de transferencias propias. *(La validación física completa de los 5 analizadores sigue en curso).*
- **Asistente financiero 100 % local:** 35 herramientas de solo lectura sobre tus propios registros guardados, con validación numérica estricta y soporte opcional para modelos de IA locales (GGUF) importados manualmente por el usuario. No usa APIs externas ni conexión a Internet.
- **Copias de seguridad cifradas (`.finbk`):** exporta y restaura tu información mediante el selector de archivos de Android usando cifrado protegido con contraseña (*zero-knowledge*: si pierdes la contraseña no es posible recuperar la copia).
- **Privacidad y seguridad en el dispositivo:** desbloqueo biométrico (**BiometricPrompt** / credencial del dispositivo), protección contra capturas de pantalla (`FLAG_SECURE` por defecto) y ausencia de permisos de `INTERNET`, `ACCESS_NETWORK_STATE` y SMS.
- **Licencias de terceros integradas:** consulta sin conexión los avisos oficiales dentro de la aplicación en **`Configuración → Acerca de SaveMost → Licencias de terceros`**.

---

## Tres identidades visuales de alto contraste

SaveMost permite elegir en vivo entre **tres identidades visuales completas** (cada una con modo **claro**, **oscuro** o **seguir el sistema** — 6 combinaciones en total), sin reiniciar la aplicación y sin afectar tus datos financieros:

1. **Emerald Elite** *(predeterminada)* — esmeralda profundo, grafito, superficies sólidas y acentos cálidos en cobre.
2. **Forest Classic** — verde bosque profundo con tonos oliva y gran legibilidad.
3. **Violeta Prestige** — violeta real maduro y sobrio, sin brillos ni colores neón.

Los ingresos se destacan siempre en verde intenso, los gastos en rojo profundo y las transferencias internas en un tercer tono neutro.

![Tres identidades visuales de alto contraste de SaveMost con datos ficticios de demostración](imagenes/temas_savemost.png)

*(Las imágenes muestran datos exclusivamente ficticios de demostración.)*

---

## Compatibilidad y requisitos de Android

| Requisito | Detalle |
|---|---|
| **Sistema operativo** | Android **12 (API 31)** o superior |
| **Versión objetivo** | Android **16 (API 36)** |
| **Arquitectura recomendada** | `arm64-v8a` *(incluye librerías nativas para `armeabi-v7a`, `x86` y `x86_64` para SQLCipher)* |
| **Permisos de red** | **Ninguno** (sin `INTERNET` ni `ACCESS_NETWORK_STATE`) |
| **Permisos de SMS** | **Ninguno** (sin lectura ni envío de SMS) |
| **Permisos opcionales** | Acceso a notificaciones bancarias (opcional) y notificaciones locales para recordatorios de suscripciones (`POST_NOTIFICATIONS`, Android 13+) |
| **Espacio estimado** | ~80 MB para la app *(los modelos locales de IA son opcionales y no vienen incluidos)* |

---

## Guías y documentación para usuarios

- [**Guía de instalación y actualización**](INSTALACION.md) — cómo instalar el APK firmado, actualizar sin perder datos y habilitar ajustes restringidos en Samsung One UI.
- [**Preguntas frecuentes (FAQ)**](PREGUNTAS_FRECUENTES.md) — dudas comunes sobre privacidad, bancos, saldos iniciales, copias `.finbk`, notificaciones e IA local.
- [**Historial de versiones**](HISTORIAL_VERSIONES.md) — novedades, correcciones y verificaciones SHA-256 de cada versión publicada.
- [**Seguridad**](SEGURIDAD.md) — cómo protege SaveMost tu información y cómo reportar vulnerabilidades en privado.
- [**Soporte**](SOPORTE.md) — cómo reportar un error o enviar sugerencias de forma segura.

## Documentos legales, privacidad y licencias

- [**Política de privacidad**](POLITICA_DE_PRIVACIDAD.md) *(borrador técnico sujeto a revisión jurídica)*
- [**Condiciones de uso y descarga**](CONDICIONES_DE_USO.md) *(borrador sujeto a revisión jurídica)*
- [**Descargo de responsabilidad financiera**](DESCARGO_FINANCIERO.md) *(borrador sujeto a revisión jurídica)*
- [**Avisos y licencias de terceros**](LICENCIAS_DE_TERCEROS.md) *(incluye textos originales intactos en [`licencias/`](licencias/))*
- [**Marcas comerciales y no afiliación**](MARCAS_COMERCIALES.md)

---

## Transparencia sobre el desarrollo

SaveMost se ha desarrollado mediante un flujo de trabajo de desarrollo asistido por inteligencia artificial (*vibe coding*), bajo la dirección, decisiones de producto y aprobación final del propietario. Las funciones implementadas cuentan con pruebas automatizadas, pero el uso de herramientas de IA no garantiza que el software esté libre de errores o vulnerabilidades.

---

## Derechos reservados

© SaveMost — **Todos los derechos reservados.** La publicación de esta página y la descarga del instalador APK no conceden derechos de copia, modificación, descompilación ni redistribución del software. Consulta las [Condiciones de uso](CONDICIONES_DE_USO.md) y los [Avisos de terceros](LICENCIAS_DE_TERCEROS.md).
