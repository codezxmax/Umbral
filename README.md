<p align="center">
  <img src="docs/icono.png" width="112" alt="Ícono de Umbral">
</p>

<h1 align="center">Umbral</h1>

<p align="center">
  Lo que ves, tu correo, tus tareas y tus herramientas en una sola ventana, para Windows.
</p>

<p align="center">
  <a href="https://github.com/codezxmax/Umbral/releases/latest"><img alt="Última versión" src="https://img.shields.io/github/v/release/codezxmax/Umbral?label=versi%C3%B3n&color=FF8A65"></a>
  <img alt="Windows 10 y 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white">
</p>

<p align="center">
  <img src="docs/umbral.png" width="88%" alt="La ventana principal de Umbral">
</p>

## ✨ Qué hace

- 📺 **Ventana flotante** para ver YouTube, Netflix, Spotify, Twitch o Crunchyroll mientras trabajas, siempre encima.
- 📬 **Correo** de Gmail, **tareas** con recordatorio, **notas** y un **bloc**, con avisos de Windows.
- 🤖 **Light Terminal**: Claude Code, ChatGPT y Gemini con tus cuentas, tus carpetas y PowerShell.
- 📱 **Tu teléfono en el PC**: la pantalla del Android por Wi-Fi o cable, y las fotos o documentos que escanees con cualquier teléfono.
- 🧰 **Herramientas** al estilo PowerToys: Despierto, selector de color, Mouse sin bordes y Pantalla extra (otro PC como segunda pantalla).
- 🔄 **Se actualiza solo**, cuando no estás usando el PC.

## ⬇️ Instalar

**Desde la versión 2.13.0 necesitas Internet y un correo habilitado por el administrador de Umbral.** Si ya tenías la aplicación, también debes tener acceso para abrirla tras la actualización. Solicítalo al administrador antes de actualizar.

1. Descarga **[Umbral-Setup.exe](https://github.com/codezxmax/Umbral/releases/latest/download/Umbral-Setup.exe)** y ábrelo.
2. Si Windows muestra «Windows protegió tu PC»: *Más información › Ejecutar de todas formas* (Umbral no está firmado digitalmente).
3. Abre Umbral desde el menú Inicio y confirma tu correo con el código recibido. El PIN local sigue disponible para desbloquear tus datos en este equipo.

Necesita Windows 10 u 11 con WebView2 y .NET Framework 4.8, que ya vienen en Windows 11 y en casi todos los Windows 10.

## 🔄 Actualizaciones

La versión instalada comprueba las actualizaciones al abrirse y aproximadamente cada minuto. Con la aplicación cerrada, una tarea de Windows revisa las versiones durante tu sesión. Umbral comprueba la suma SHA-256 del instalador y espera a que termines de reproducir contenido o de usar las herramientas que podrían interrumpirse.

Las instalaciones anteriores recibirán esta versión cuando su actualizador la detecte. Si tenías las actualizaciones desactivadas, descarga el instalador desde el enlace de arriba.

## 🗑️ Desinstalar

*Configuración › Aplicaciones › Umbral › Desinstalar*. Al final pregunta si borrar también tus datos (sesiones, ajustes, notas y tareas, en `%LOCALAPPDATA%\CodezxMax\Umbral`).

## 🔒 Privacidad

Umbral verifica tu acceso con Supabase al abrirse y lo vuelve a comprobar durante la sesión. Al entrar se activa la sincronización cifrada de tareas, notas, bloc, historial y cola de reproducción, calendario local, ajustes compatibles, avisos, memoria, mensajes y chats. Puedes pausarla en **Preferencias → Nube**. Guarda el código de vinculación en un lugar seguro para recuperar tus datos en otro PC.

El PIN, las semillas de autenticación y las sesiones de terceros se quedan en tu equipo. Gmail permite compartir de forma opcional una contraseña de aplicación nueva y cifrada entre los equipos vinculados. Para invalidarla, revócala en Google. Los respaldos manuales tienen una frase de cifrado propia y excluyen esa contraseña.

Umbral también se conecta a los servicios que utilizas, a los proveedores de IA que elijas y a GitHub para comprobar las actualizaciones. El detalle está en la [política de privacidad](https://codezxmax.github.io/Umbral/privacidad.html).

## 📄 Licencia

© CodezxMax. Todos los derechos reservados desde la versión 2.16.0: puedes instalarlo y usarlo gratis ([licencia](LICENSE)). Las versiones hasta la 2.15.0 se publicaron bajo la [GPL-3](https://www.gnu.org/licenses/gpl-3.0.html) y siguen con ella.

Incluye trabajo de terceros, cada uno con su propia licencia: Microsoft Edge WebView2, [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT), la letra [Nunito](https://github.com/googlefonts/nunito) (OFL 1.1) y datos de [SponsorBlock](https://sponsor.ajay.app) (CC BY-NC-SA 4.0). scrcpy se descarga aparte, desde su página oficial. La lista completa viene con el programa.

<p align="center">Hecho por <a href="https://github.com/codezxmax">CodezxMax</a></p>
