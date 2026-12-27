# Guía de instalación y actualización — SaveMost

Esta guía explica cómo instalar y actualizar **SaveMost** en tu teléfono Android utilizando el instalador oficial APK publicado en **GitHub Releases**.

---

## 1. Requisitos previos

- Teléfono o tableta con **Android 12 o superior** (`minSdk = 31`).
- Descargar el archivo **APK oficial firmado** (`app-release.apk`) únicamente desde **GitHub Releases**:
  - Publicación oficial: <https://github.com/jhxn660/SaveMost-Publico/releases/latest>
  - Descarga directa (`v0.1.0`): <https://github.com/jhxn660/SaveMost-Publico/releases/latest/download/app-release.apk>

> **Importante:** instala únicamente archivos `.apk` firmados publicados en *Releases*. **No** utilices compilaciones `Debug`, archivos `Release` sin firma ni archivos `.aab` como instalador directo.

---

## 2. Verificar la integridad del APK (recomendado)

Antes de instalar, compara el código **SHA-256** del archivo descargado con el publicado en las notas de la versión:

### En Windows (PowerShell)
```powershell
Get-FileHash -Algorithm SHA256 .\SaveMost-vX.Y.Z.apk
```

### En Linux / macOS
```bash
sha256sum SaveMost-vX.Y.Z.apk
```

Si el código no coincide exactamente, **no instales el archivo** y bórralo de inmediato.

---

## 3. Instalar SaveMost por primera vez

1. Descarga el archivo `.apk` firmado en tu teléfono Android desde la sección **Releases**.
2. Abre el archivo desde la barra de notificaciones o desde la aplicación **Mis archivos / Descargas**.
3. Si Android te solicita permiso para instalar desde esa fuente (*Instalar aplicaciones desconocidas*), concédelo únicamente para esa instalación.
4. Toca **Instalar** y espera a que finalice.
5. Una vez instalada, **desactiva** el permiso de instalación desde fuentes desconocidas si lo deseas por mayor seguridad.
6. Abre **SaveMost** y configura tus cuentas y **saldos iniciales**.

---

## 4. Actualizar SaveMost sin perder tus datos

1. **Recomendación preventiva:** antes de actualizar, crea una copia de seguridad cifrada **`.finbk`** desde **`Configuración → Copias de seguridad`**.
2. Descarga el nuevo archivo `.apk` firmado desde <https://github.com/jhxn660/SaveMost-Publico/releases/latest>.
3. Verifica su código **SHA-256**.
4. Ábrelo y selecciona **Actualizar / Instalar** **sin desinstalar la versión anterior**.
5. SaveMost conservará tu base de datos cifrada, tu historial de movimientos, tus cuentas y tus preferencias de apariencia.

> **Advertencia:** si desinstalas SaveMost manualmente antes de actualizar, Android eliminará los datos locales de la aplicación. En ese caso solo podrás recuperar tu información si tienes una copia cifrada `.finbk` y su contraseña.

---

## 5. Nota especial para Samsung One UI (Android 13 o superior)

Si decides activar la función opcional de **lectura local de notificaciones bancarias** en un APK instalado directamente, Android / Samsung One UI puede bloquear el acceso inicialmente bajo **Ajustes restringidos**.

Para habilitarlo de forma segura:

1. Ve a **Ajustes de Android → Aplicaciones → SaveMost**.
2. Toca el menú **`⋮`** (esquina superior derecha).
3. Selecciona **Permitir ajustes restringidos** y confirma con tu huella o PIN.
4. Regresa a SaveMost → **Configuración → Automatización financiera** y activa el acceso a notificaciones.
5. Selecciona únicamente las apps bancarias que quieras autorizar.

*Si no deseas usar esta función, no es necesario activar el permiso: SaveMost funciona al 100 % con registro manual.*

---

## 6. Permiso opcional de notificaciones (Android 13+)

Al usar el módulo de **Suscripciones**, puedes autorizar el permiso de notificaciones locales para recibir recordatorios antes de tus fechas de cobro. Este permiso también es completamente opcional y no conecta SaveMost a Internet.

---

## 7. Solución de problemas frecuentes

- **«La app no se instaló porque el paquete parece no ser válido»:** verifica que el archivo no se haya descargado incompleto comparando su SHA-256 y confirma que tu teléfono tenga Android 12 o superior.
- **«La app no se instaló porque entra en conflicto con un paquete existente»:** puede ocurrir si tenías instalada una compilación `Debug` o firmada con una clave distinta a la de producción. Crea primero una copia `.finbk` desde la app anterior antes de desinstalarla, instala la nueva versión oficial firmada y restaura tu respaldo.
- **¿Cómo revisar las licencias de terceros?** Dentro de SaveMost ve a **`Configuración → Acerca de SaveMost → Licencias de terceros`**.
