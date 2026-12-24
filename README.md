<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/icono-oscuro.png">
    <img src="docs/icono.png" width="92" alt="Ícono de Umbral">
  </picture>
</p>

<h1 align="center">Umbral</h1>

<p align="center">
  <strong>Entorno de trabajo integrado para Windows</strong><br>
  Correo, tareas, calendario, asistentes de inteligencia artificial, lectura de texto y contenido en una sola ventana.
</p>

<p align="center">
  <a href="https://github.com/codezxmax/Umbral/releases/latest"><img alt="Última versión" src="https://img.shields.io/github/v/release/codezxmax/Umbral?style=flat-square&label=versi%C3%B3n&labelColor=2B2420&color=D9623A"></a>
  <img alt="Compatible con Windows 10 y 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-D9623A?style=flat-square&labelColor=2B2420">
  <img alt="Idioma: español" src="https://img.shields.io/badge/idioma-espa%C3%B1ol-D9623A?style=flat-square&labelColor=2B2420">
  <a href="LICENSE"><img alt="Uso gratuito, todos los derechos reservados" src="https://img.shields.io/badge/uso-gratuito-D9623A?style=flat-square&labelColor=2B2420"></a>
</p>

<p align="center">
  <a href="https://github.com/codezxmax/Umbral/releases/latest/download/Umbral-Setup.exe"><img src="docs/descargar.png" width="236" alt="Descargar Umbral para Windows"></a>
</p>

<p align="center">
  <a href="#funciones">Funciones</a> ·
  <a href="#requisitos">Requisitos</a> ·
  <a href="#instalación">Instalación</a> ·
  <a href="#privacidad-y-seguridad">Privacidad</a> ·
  <a href="#preguntas-frecuentes">Preguntas frecuentes</a> ·
  <a href="https://codezxmax.github.io/Umbral/">Sitio web</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/capturas/portada-oscuro.webp">
    <img src="docs/capturas/portada-claro.webp" width="100%" alt="Ventana principal de Umbral con el resumen del día y la miniventana de video encima">
  </picture>
</p>

## Descripción general

Umbral es una aplicación de escritorio que reúne en un solo lugar las herramientas que habitualmente se reparten entre el navegador, el cliente de correo y varios programas. Está disponible en español e incorpora el calendario de feriados de Chile.

| Módulo | Contenido |
| :-- | :-- |
| **Resumen** | Reuniones y tareas del día, correos sin leer, próximo feriado, notas fijadas y accesos directos. |
| **Correo** | Lectura, redacción y avisos de una cuenta de Gmail. Admite otros proveedores compatibles con IMAP y SMTP. |
| **Tareas y notas** | Recordatorios con fecha y hora, notas rápidas y un bloc que se guarda automáticamente. |
| **Calendario** | Feriados legales, fines de semana largos, eventos propios y calendarios de Google u Outlook. |
| **Light Terminal** | Claude, ChatGPT y Gemini con las cuentas del usuario, además de PowerShell, Git y SSH. |
| **Recortes** | Captura de pantalla, lectura de texto en el propio equipo y escaneo de documentos con el teléfono. |
| **Miniventana** | Reproducción flotante de video y música, siempre visible sobre las demás aplicaciones. |
| **Herramientas** | Mouse sin bordes, Pantalla extra, selector de color, bloqueo de suspensión y otras utilidades. |

## Funciones

### Asistentes de inteligencia artificial

**Light Terminal** permite trabajar con Claude, ChatGPT y Gemini desde un mismo espacio, con las cuentas y los planes que el usuario ya tiene contratados.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/capturas/terminal-oscuro.webp">
  <img src="docs/capturas/terminal-claro.webp" width="100%" alt="Light Terminal: conversación con una tabla comparativa y dos documentos generados">
</picture>


- **Documentos.** Lee y prepara archivos de Word, Excel y PDF, muestra una vista previa y exporta las tablas a Excel.
- **Modelos vigentes.** Obtiene de cada proveedor los modelos disponibles para la cuenta y mantiene actualizada la lista.
- **Control de permisos.** El usuario define si el asistente debe solicitar autorización antes de ejecutar comandos o modificar archivos.
- **Conversaciones independientes.** Cada una trabaja en su propia carpeta y conserva sus archivos por separado.
- **Entorno técnico.** Incluye consola de PowerShell, control de cambios con Git, repositorios de GitHub y servidores por SSH.

### Lectura de texto y escaneo

**Recortes** convierte en texto editable una parte de la pantalla, una imagen o un documento en papel.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/capturas/recortes-oscuro.webp">
  <img src="docs/capturas/recortes-claro.webp" width="100%" alt="Recortes: documento escaneado con el teléfono y su texto reconocido, junto a la página que se abre en el teléfono">
</picture>


- **Reconocimiento local.** Dos motores leen el texto en el propio equipo, sin necesidad de Internet.
- **Conservación del formato.** Mantiene columnas, párrafos y tablas al copiar en un correo, en Word o en Excel.
- **Revisión de dudas.** Señala lo que podría estar mal leído y verifica dígitos de RUT, montos y fechas. Cada corrección automática queda registrada y puede deshacerse.
- **Escaneo con el teléfono.** Basta leer un código QR con la cámara, sin instalar aplicaciones. Umbral detecta la hoja, la endereza y corrige la iluminación.
- **Exportación.** Reúne las páginas en un PDF que permite buscar texto.

### Reproducción de contenido

La **miniventana** mantiene a la vista YouTube, YouTube Music, Netflix, Spotify, Twitch, Prime Video, Disney+ o Crunchyroll mientras se trabaja en otra aplicación.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/capturas/miniventana-oscuro.webp">
  <img src="docs/capturas/miniventana-claro.webp" width="100%" alt="Sección Ver con la cola y los videos recientes, y la miniventana reproduciendo un video">
</picture>


- **Adaptación.** Recuerda su ubicación para cada combinación de monitores y puede tomar la forma del video.
- **Controles propios.** Avance y retroceso de 10 segundos, velocidad, subtítulos y atajos de teclado globales.
- **Continuidad.** Conserva una cola de reproducción y el punto exacto en que quedó cada video.
- **Opcional.** Puede desactivarse por completo en Preferencias.

### Organización diaria

| Correo | Calendario |
| :-: | :-: |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/capturas/correo-oscuro.webp"><img src="docs/capturas/correo-claro.webp" alt="Bandeja de correo con un mensaje abierto y sus archivos adjuntos"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="docs/capturas/calendario-oscuro.webp"><img src="docs/capturas/calendario-claro.webp" alt="Calendario mensual con feriados y eventos"></picture> |

- **Correo.** Se conecta con la cuenta de Google desde el navegador, sin entregar la contraseña a Umbral. Las imágenes externas permanecen bloqueadas hasta que el usuario las solicita.
- **Calendario.** Calcula los feriados de Chile según la ley, incluidos los irrenunciables, los regionales y las jornadas de medio día del sector público. Imprime en tamaño Carta, Oficio o A4.
- **Avisos.** Recuerda tareas, reuniones y feriados, y espera cuando hay una presentación o un contenido en pantalla completa.

### Trabajo con varios equipos

- **Sincronización cifrada** de tareas, notas, calendario, preferencias y conversaciones entre los equipos de una misma cuenta.
- **Mouse sin bordes**, para controlar varios equipos de la misma red con un solo mouse y teclado.
- **Pantalla extra**, para utilizar un notebook como monitor adicional por Wi-Fi.
- **Pantalla del Android** en el equipo, por Wi-Fi o con cable, y control de la reproducción desde el teléfono.

## Requisitos

| Elemento | Detalle |
| :-- | :-- |
| Sistema operativo | Windows 10 u 11. La lectura de texto requiere la edición de 64 bits. |
| Componentes | Microsoft Edge WebView2 y .NET Framework 4.8, ya incluidos en Windows 11 y en la mayoría de los equipos con Windows 10. |
| Acceso | Correo electrónico habilitado por el administrador de Umbral. |
| Conexión | Internet, para verificar el acceso y utilizar los servicios en línea. |
| Cuentas opcionales | Gmail, Claude, ChatGPT, Gemini y los servicios de contenido, según las funciones que se utilicen. |

## Instalación

> **Importante.** Umbral exige un correo habilitado por su administrador. Solicite el acceso antes de instalar la aplicación.

1. Descargue [Umbral-Setup.exe](https://github.com/codezxmax/Umbral/releases/latest/download/Umbral-Setup.exe) (50 MB) y ábralo. La instalación es por usuario y no requiere permisos de administrador.
2. Si Windows muestra el mensaje «Windows protegió su PC», seleccione *Más información* y luego *Ejecutar de todas formas*. El aviso aparece porque el instalador no cuenta con firma digital.
3. Abra Umbral desde el menú Inicio, escriba su correo e ingrese el código que recibirá.

<details>
<summary><strong>Verificar la integridad del instalador</strong></summary>

<br>

Cada versión se publica junto con el archivo `SHA256SUMS.txt`. Para comprobar la descarga, ejecute en PowerShell:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Umbral-Setup.exe" -Algorithm SHA256
```

El valor obtenido debe coincidir con el que figura en [la última versión publicada](https://github.com/codezxmax/Umbral/releases/latest).

</details>

## Actualizaciones

Umbral busca versiones nuevas de forma automática, comprueba la suma SHA-256 de cada descarga y la instala por su cuenta. Espera si hay contenido en reproducción, un asistente trabajando o texto a medio escribir. Las novedades de cada versión pueden consultarse en la sección *Novedades* de la aplicación y en [Releases](https://github.com/codezxmax/Umbral/releases).

## Privacidad y seguridad

| Información | Tratamiento |
| :-- | :-- |
| Correo electrónico | Viaja directamente entre el proveedor y el equipo. No pasa por servidores de Umbral. |
| Permiso de Google | Queda en el equipo, cifrado por Windows para el usuario. No se sincroniza ni se incluye en los respaldos. |
| Datos sincronizados | Se cifran en el equipo antes de enviarse. Solo los equipos del usuario poseen la clave. |
| Reconocimiento de texto | Se realiza en el equipo. La revisión con un asistente es configurable y puede desactivarse. |
| Asistentes | Reciben lo que el usuario comparte con ellos y, si están activos, los datos que requieren los mensajes del día y la revisión de textos. Cada función puede desactivarse. |
| Estadísticas y publicidad | Umbral no recopila estadísticas de uso, no incorpora publicidad y no vende datos. |

La sincronización puede pausarse en *Preferencias › Nube*, y los datos locales pueden cifrarse en *Preferencias › General*. El detalle completo se encuentra en la [Política de privacidad](https://codezxmax.github.io/Umbral/privacidad.html) y en las [Condiciones de uso](https://codezxmax.github.io/Umbral/condiciones.html).

## Atajos de teclado

| Atajo | Acción |
| :-- | :-- |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>U</kbd> | Abrir Umbral |
| <kbd>Ctrl</kbd> + <kbd>Mayús</kbd> + <kbd>Espacio</kbd> | Abrir Light Terminal |
| <kbd>Alt</kbd> + <kbd>Espacio</kbd> | Consultar a un asistente o traducir desde cualquier ventana |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>R</kbd> | Recortar la pantalla |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>O</kbd> | Copiar el texto de una parte de la pantalla |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>H</kbd> | Mostrar u ocultar la miniventana |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Espacio</kbd> | Reproducir o pausar |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>T</kbd> | Mantener la ventana activa sobre las demás |

Todos pueden modificarse en *Preferencias › Atajos*.

## Preguntas frecuentes

<details>
<summary><strong>¿Umbral tiene costo?</strong></summary>

<br>

No. Puede instalarse y utilizarse de forma gratuita. Los asistentes y los servicios de contenido requieren una cuenta propia, que puede tener costo según el proveedor.

</details>

<details>
<summary><strong>¿Por qué Google indica que la aplicación no está verificada?</strong></summary>

<br>

Umbral no ha pasado por la revisión de Google. Si usted inició la conexión desde Umbral, seleccione *Configuración avanzada* y luego *Ir a Umbral*. También puede conectarse con una contraseña de aplicación.

</details>

<details>
<summary><strong>¿Es posible utilizar Umbral sin conexión a Internet?</strong></summary>

<br>

No. Se requiere conexión para verificar el acceso al iniciar la aplicación y durante su uso.

</details>

<details>
<summary><strong>¿Puede instalarse en más de un equipo?</strong></summary>

<br>

Sí. Al ingresar con la misma cuenta en un equipo nuevo, este debe aceptarse desde uno ya vinculado o mediante el código de vinculación. A partir de ese momento los cambios se reflejan en todos los equipos.

</details>

<details>
<summary><strong>¿Qué ocurre si Netflix no se reproduce?</strong></summary>

<br>

Netflix exige un navegador certificado y puede no reproducirse dentro de Umbral. En ese caso, utilice *Más opciones › Abrir en mi navegador, fijado encima*.

</details>

<details>
<summary><strong>¿Dónde se guardan los datos y cómo se desinstala la aplicación?</strong></summary>

<br>

Los datos se almacenan en `%LOCALAPPDATA%\CodezxMax\Umbral`. Para desinstalar, abra *Configuración › Aplicaciones › Umbral › Desinstalar*. Al finalizar, Umbral pregunta si también se deben eliminar los datos.

</details>

## Soporte

Para informar un problema o formular una consulta, abra un registro en [Issues](https://github.com/codezxmax/Umbral/issues) e indique la versión instalada y los pasos para reproducir la situación. El espacio es público: no incluya contraseñas, códigos ni datos personales.

## Licencia

© 2026 CodezxMax. Todos los derechos reservados. Umbral puede instalarse y utilizarse de forma gratuita, según los términos de la [licencia](LICENSE). Las versiones hasta la 2.15.0 se publicaron bajo la [GPL-3](https://www.gnu.org/licenses/gpl-3.0.html) y conservan esa licencia.

<details>
<summary><strong>Componentes de terceros</strong></summary>

<br>

| Componente | Uso en Umbral | Licencia |
| :-- | :-- | :-- |
| [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) | Presentación de las páginas internas | Microsoft |
| [RapidOCR](https://github.com/RapidAI/RapidOCR) y modelos [PP-OCRv6](https://github.com/PaddlePaddle/PaddleOCR) | Reconocimiento de texto | Apache 2.0 |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | Ejecución de los modelos de reconocimiento | MIT |
| [Tesseract](https://github.com/tesseract-ocr/tesseract) | Reconocimiento de texto | Apache 2.0 |
| [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver) | Pantalla extra | MIT |
| [scrcpy](https://github.com/Genymobile/scrcpy) | Pantalla del Android. Se descarga por separado | Apache 2.0 |
| [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) | Códigos QR | MIT |
| [Nunito](https://github.com/googlefonts/nunito) | Tipografía | OFL 1.1 |
| [SponsorBlock](https://sponsor.ajay.app) | Datos para omitir patrocinios | CC BY-NC-SA 4.0 |

La lista completa y los textos de cada licencia se instalan junto con la aplicación.

</details>

<sub>Los nombres y marcas mencionados pertenecen a sus respectivos titulares. Umbral es un producto independiente, sin afiliación ni patrocinio de Google, Microsoft, Anthropic, OpenAI ni de los servicios de contenido compatibles.</sub>
