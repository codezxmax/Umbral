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
  <a href="LICENSE"><img alt="Licencia GPL-3" src="https://img.shields.io/badge/licencia-GPL--3-blue"></a>
</p>

<p align="center">
  <img src="docs/umbral.png" width="88%" alt="La ventana principal de Umbral">
</p>

## ✨ Qué hace

- 📺 **Ventana flotante** para ver YouTube, Netflix, Spotify, Twitch o Crunchyroll mientras trabajas, siempre encima.
- 📬 **Correo** de Gmail, **tareas** con recordatorio, **notas** y un **bloc**, con avisos de Windows.
- 🤖 **Light Terminal**: Claude Code, ChatGPT y Gemini con tus cuentas, tus carpetas y PowerShell.
- 📱 **La pantalla del celular** en el PC: iPhone con Duplicar pantalla y Android por Wi-Fi o cable.
- 🧰 **Herramientas** al estilo PowerToys: Despierto, selector de color, Mouse sin bordes y Pantalla extra (otro PC como segunda pantalla).
- 🔄 **Se actualiza solo**, cuando no estás usando el PC.

## ⬇️ Instalar

1. Descarga **[Umbral-Setup.exe](https://github.com/codezxmax/Umbral/releases/latest/download/Umbral-Setup.exe)** y ábrelo.
2. Si Windows muestra «Windows protegió tu PC»: *Más información › Ejecutar de todas formas* (Umbral no está firmado digitalmente).
3. Listo: queda en el menú Inicio. Se instala para tu usuario, sin pedir permisos de administrador.

Necesita Windows 10 u 11 con WebView2 y .NET Framework 4.8, que ya vienen en Windows 11 y en casi todos los Windows 10.

## 🔄 Actualizaciones

Umbral revisa este repositorio cada pocas horas. Cuando hay una versión nueva, la baja, comprueba que su suma SHA-256 sea la de `SHA256SUMS.txt` y la instala sola cuando el PC está bloqueado o lleva un rato sin usarse. Se cierra unos segundos y vuelve a abrirse; tus sesiones y ajustes se mantienen. Todo se maneja en *Preferencias › General › Actualizaciones*.

## 🗑️ Desinstalar

*Configuración › Aplicaciones › Umbral › Desinstalar*. Al final pregunta si borrar también tus datos (sesiones, ajustes, notas y tareas, en `%LOCALAPPDATA%\CodezxMax\Umbral`).

## 🔒 Privacidad

Todo queda en tu PC. Umbral no envía estadísticas: se conecta a internet para lo que abres, para tu correo y para buscar versiones nuevas aquí.

## 📄 Licencia y código

Umbral es software libre bajo la licencia [GPL-3](LICENSE). Cada versión trae su código fuente (`Umbral-X.Y.Z-codigo.zip`) junto al instalador.

Incluye trabajo de terceros: el receptor del iPhone adaptado de [UxPlay](https://github.com/FDH2/UxPlay) (GPL-3), los decodificadores AAC-ELD y ALAC adaptados de [FFmpeg](https://ffmpeg.org) (LGPL-2.1+), Microsoft Edge WebView2, [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT), la letra [Nunito](https://github.com/googlefonts/nunito) (OFL 1.1) y datos de [SponsorBlock](https://sponsor.ajay.app) (CC BY-NC-SA 4.0). scrcpy y Virtual Display Driver se descargan aparte, desde sus páginas oficiales.

<p align="center">Hecho por <a href="https://github.com/codezxmax">CodezxMax</a></p>
