# Avisos y licencias de terceros — SaveMost

> **Actualizado:** 2026-12-27 · Referencia para la versión `0.1.0`

**SaveMost** (su aplicación, diseño visual y logotipo **Tarjetas Escalonadas**) mantiene **Todos los derechos reservados** y **no** es software *Open Source* (ver [Condiciones de uso](CONDICIONES_DE_USO.md)).

Sin embargo, la aplicación incorpora o puede compilarse opcionalmente junto a bibliotecas de terceros que conservan sus propias licencias originales. Los **textos legales oficiales originales** se conservan sin alteraciones en la carpeta [`licencias/`](licencias/) y también pueden consultarse sin conexión dentro de la aplicación en:

**`Configuración → Acerca de SaveMost → Licencias de terceros`**

---

## 1. Bibliotecas empaquetadas en la aplicación

| Componente | Versión | Titular de copyright | Licencia oficial | Texto original |
|---|---|---|---|---|
| **SQLCipher for Android (Community Edition)** | `4.14.0@aar` | Zetetic LLC (`2008-2026`) | BSD 3-Clause (estilo Zetetic) | [`licencias/sqlcipher_bsd.txt`](licencias/sqlcipher_bsd.txt) |
| **LibTomCrypt** *(embebido en SQLCipher `4.14.0` Community)* | `1.18.2` | The LibTom developers | Public Domain / The Unlicense | [`licencias/libtomcrypt.txt`](licencias/libtomcrypt.txt) |
| **SQLite** *(motor base embebido)* | Base / `androidx.sqlite 2.6.2` | SQLite Consortium / D. Richard Hipp | Public Domain | [`licencias/sqlite_public_domain.txt`](licencias/sqlite_public_domain.txt) |
| **Kotlin y `kotlinx.coroutines`** | `2.2.20` / `1.10.2` | JetBrains s.r.o. | Apache License 2.0 | [`licencias/apache_2_0.txt`](licencias/apache_2_0.txt) |
| **AndroidX, Jetpack Compose BOM y Material 3** | BOM `2025.10.01` · `core-ktx 1.17.0` · `lifecycle 2.9.4` · `activity-compose 1.11.0` · `biometric 1.1.0` | Google LLC / AOSP | Apache License 2.0 | [`licencias/apache_2_0.txt`](licencias/apache_2_0.txt) |
| **AndroidX Room y SQLite KTX** | `2.8.4` / `2.6.2` | Google LLC / AOSP | Apache License 2.0 | [`licencias/apache_2_0.txt`](licencias/apache_2_0.txt) |
| **Dagger Hilt y `javax.inject`** | `2.58` / `1` | Google LLC / JCP Community | Apache License 2.0 | [`licencias/apache_2_0.txt`](licencias/apache_2_0.txt) |

> **Aviso obligatorio de SQLCipher (Zetetic LLC):** la edición Community `4.14.0` utiliza **LibTomCrypt `1.18.2`** como proveedor criptográfico predeterminado (no OpenSSL; OpenSSL `3.5.5 LTS` aplica a ediciones Comercial/Enterprise). Queda prohibido usar el nombre de Zetetic LLC o sus contribuyentes para promocionar productos derivados sin autorización escrita. Sitio oficial: <https://www.zetetic.net/sqlcipher/license/>. *(Nota técnica: Zetetic publicó `4.14.1` para corregir un empaquetado de SQLite presente en `4.14.0`; se recomienda evaluar esa actualización en próximas versiones).*

---

## 2. Componente nativo opcional

| Componente | Versión | Titular de copyright | Licencia oficial | Texto original |
|---|---|---|---|---|
| **`llama.cpp`** *(runtime IA local CPU `arm64-v8a`)* | `b5598` (commit `669c13e0f67edfba891c5bd7105eb4376bcf8626`) | The ggml authors (`2023-2024`) | MIT License | [`licencias/llama_cpp_mit.txt`](licencias/llama_cpp_mit.txt) |

*Los pesos de modelos de IA (archivos GGUF) **no** se incluyen ni redistribuyen con SaveMost. Si el usuario decide importar un modelo por su cuenta, es responsable de cumplir la licencia de ese modelo.*

---

## 3. Dependencias utilizadas solo en pruebas (no incluidas en el APK)

| Componente | Versión | Licencia oficial | Texto original |
|---|---|---|---|
| **JUnit 4** | `4.13.2` | EPL-1.0 | [`licencias/epl_1_0.txt`](licencias/epl_1_0.txt) |
| **Robolectric** | `4.14.1` | MIT License | [`licencias/robolectric_mit.txt`](licencias/robolectric_mit.txt) |

---

## 4. Tipografía, iconos y marcas

- El logotipo **SaveMost** utiliza tipografía sans-serif nativa de Android (sin fuentes `.ttf`/`.otf` propietarias empaquetadas).
- El emblema **Tarjetas Escalonadas** y los iconos internos fueron creados geométricamente para SaveMost.
- No se incluyen logotipos oficiales de bancos ni de servicios de suscripción.
