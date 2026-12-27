# Preguntas frecuentes (FAQ) — SaveMost

## 1. ¿SaveMost se conecta a Internet o envía mis datos a algún servidor?
**No.** En la versión `0.1.0`, SaveMost opera **100 % sin conexión**. No tiene servidores propios, no solicita el permiso `INTERNET`, no incluye publicidad ni telemetría y toda tu información permanece cifrada en tu propio teléfono.

## 2. ¿Necesito ingresar mis contraseñas bancarias o números de tarjeta?
**Nunca.** SaveMost jamás pide contraseñas bancarias, claves dinámicas, códigos OTP, CVV ni números completos de cuentas o tarjetas.

## 3. ¿SaveMost es una aplicación oficial de Nequi, Nu, DaviPlata, Bancolombia o Davivienda?
**No.** SaveMost es una herramienta personal independiente. Los nombres de entidades financieras se usan únicamente de manera descriptiva para que puedas organizar tus cuentas propias.

## 4. ¿Por qué una cuenta puede mostrar saldo negativo o en cero al empezar?
SaveMost no puede conocer el dinero que ya tenías en tus cuentas antes de instalar la app. Para que **Total de cuentas** y **Dinero disponible** reflejen tu realidad, configura el **saldo inicial** de cada cuenta desde **`Cuentas` → abrir cuenta → Configurar saldo inicial**. Esto no se registra como ingreso ni altera tu historial de transferencias.

## 5. ¿Las transferencias entre mis propias cuentas se cuentan como ingresos o gastos?
**No.** Una transferencia entre cuentas propias (por ejemplo, de Nequi a Nu o un retiro a efectivo) solo redistribuye tu dinero; tu **Dinero disponible** total se mantiene igual.

## 6. ¿Es obligatorio activar la lectura de notificaciones bancarias?
**No.** Es completamente opcional y **no** usa permisos de SMS. SaveMost solo procesa las apps bancarias que autorices, **no** guarda el cuerpo completo de las notificaciones y sigue funcionando al 100 % si decides no activar este permiso.

## 7. ¿Por qué la automatización de notificaciones figura «en validación»?
Cada banco cambia el formato de sus notificaciones con el tiempo y Samsung One UI aplica reglas de ahorro de batería. Por transparencia, SaveMost mantiene los analizadores en validación física y te recomienda revisar periódicamente tus saldos frente a los extractos oficiales de tu banco.

## 8. ¿Qué pasa si olvido la contraseña de mi copia de seguridad `.finbk`?
Las copias `.finbk` son *zero-knowledge*: están cifradas exclusivamente con la contraseña que elegiste. **No existe recuperación de contraseña ni acceso por parte del desarrollador.** Guárdala en un lugar seguro.

## 9. ¿El asistente financiero con IA envía mis preguntas a Internet?
**No.** Funciona localmente con 35 herramientas de solo lectura sobre tus datos guardados. Si además importas un modelo GGUF local mediante el selector de archivos de Android, todo el procesamiento ocurre en tu dispositivo.

## 10. ¿Puedo cambiar los colores de SaveMost?
**Sí.** En **`Configuración → Apariencia y personalización`** puedes alternar al instante entre **Emerald Elite**, **Forest Classic** y **Violeta Prestige**, y combinar cualquiera con modo **claro**, **oscuro** o **seguir el sistema**.

## 11. ¿SaveMost es gratis o de código abierto (*Open Source*)?
**SaveMost no es Open Source.** El propietario conserva todos los derechos reservados sobre la aplicación, su código fuente y su marca. Consultar las [Condiciones de uso](CONDICIONES_DE_USO.md).

## 12. ¿Cómo desinstalo SaveMost y borro toda mi información?
Desinstala la aplicación desde los ajustes de Android. Al hacerlo se eliminarán la base cifrada local, las claves en Android Keystore y todas tus preferencias. Si deseas conservar tus datos antes de desinstalarla, exporta primero un respaldo `.finbk`.
