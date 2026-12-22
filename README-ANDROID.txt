MI AÑO 2027 - PROYECTO ANDROID
Versión 1.1.0

OBJETIVO
Este proyecto empaqueta la PWA Mi Año 2027 como una aplicación Android usando Capacitor 7.

MEJORAS INCLUIDAS EN ESTA VERSIÓN
- Interfaz adaptada a pantallas pequeñas.
- Exportación de copia de seguridad en JSON.
- Restauración de copia JSON, con confirmación antes de reemplazar los datos.
- Selector de tema claro/oscuro con preferencia guardada.
- Configuración de Capacitor para Android.
- Flujo automático de compilación mediante GitHub Actions.

IMPORTANTE SOBRE LOS DATOS
La aplicación guarda los datos localmente en el dispositivo (localStorage). La copia de
seguridad permite exportar y restaurar manualmente. Todavía no hay sincronización en la
nube ni cuenta de usuario. Exportá un respaldo antes de cambiar de teléfono.

COMPILAR EL APK AUTOMÁTICAMENTE (SIN INSTALAR ANDROID STUDIO)
1. Creá una cuenta gratuita en https://github.com/ si todavía no tenés una.
2. Creá un repositorio nuevo, por ejemplo: mi-ano-2027.
3. Descomprimí este ZIP y subí TODO su contenido al repositorio (incluida la carpeta .github).
4. Abrí la pestaña Actions del repositorio.
5. Elegí "Compilar APK Android" y presioná "Run workflow". Si no aparece, verificá que
   la carpeta .github/workflows/build-android.yml esté en la raíz del repositorio.
6. Esperá a que el proceso termine en verde.
7. Entrá en la ejecución completada y descargá el artefacto "Mi-Ano-2027-APK".
8. Descomprimí el artefacto: adentro estará app-debug.apk. Pasalo al Android e instalalo.

También se inicia una compilación automáticamente al subir cambios a main o master.

COMPILAR LOCALMENTE (ALTERNATIVA)
Requiere Node.js 22, JDK 21 y Android SDK configurado.
Desde la carpeta raíz del proyecto:
  npm install
  npx cap add android
  npx cap sync android
  cd android
  ./gradlew assembleDebug

El APK de depuración queda en:
  android/app/build/outputs/apk/debug/app-debug.apk

NOTAS
- El APK debug sirve para instalar y probar; no es una versión firmada de publicación.
- Para Google Play se debe generar un AAB firmado y configurar una clave de publicación.
- El primer build descarga dependencias y puede tardar varios minutos.
