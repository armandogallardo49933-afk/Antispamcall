# AntiSpam Call — proyecto Android

## Obtener el APK sin instalar Android Studio
1. Inicia sesión en GitHub y crea un repositorio privado llamado `AntiSpamCall`.
2. Sube todo el contenido de esta carpeta, incluida la carpeta oculta `.github`.
3. Abre **Actions** y ejecuta **Build AntiSpam Call APK**.
4. Al terminar, abre la ejecución y descarga el artefacto `AntiSpamCall-debug-apk`.
5. Descomprime el artefacto; dentro estará `app-debug.apk`.

## Instalar y activar
1. Pasa `app-debug.apk` al teléfono Android.
2. Abre la app y concede permiso de Contactos.
3. Pulsa **Activar como filtro de llamadas** y selecciónala en el diálogo de Android.

## Funciones y límites
- Permite llamadas de tus contactos y de la lista blanca manual.
- Rechaza las demás llamadas y guarda un historial local.
- Bloquea todos los números que no estén permitidos, no solo los confirmados como spam.
- Requiere Android 10 o superior y el rol de filtro de llamadas.
- La compilación en la nube no se ha ejecutado desde aquí; comparte cualquier error de GitHub para corregirlo.
