# 📖 Lector PDF

**Lector PDF** es una app gratuita para Android que convierte la lectura de PDFs en algo cómodo: modo lectura tipo libro, resaltador, lectura en voz alta y OCR para documentos escaneados. Todo funciona **sin internet** y sin cuentas ni publicidad.

<p align="center">
  <img src="screenshots/01-inicio.jpg" width="230" alt="Pantalla de inicio">
  <img src="screenshots/03-resaltador.jpg" width="230" alt="Resaltador en modo Original">
  <img src="screenshots/05-lectura-voz.jpg" width="230" alt="Modo Lectura con voz">
</p>

---

## ✨ ¿Para qué sirve?

Pensada para **estudiar y leer documentos largos desde el celular o la tablet**: apuntes, apuntes de facultad, normativa, libros en PDF, etc. Con Lector PDF podés:

- Leer un PDF con **tipografía, colores y tamaño a tu gusto**, en vez de pelear con una página diminuta.
- **Subrayar** lo importante mientras estudiás.
- **Escuchar** el documento mientras hacés otra cosa.
- Abrir PDFs **escaneados** (fotos de hojas) y convertirlos en texto legible.

---

## 🧰 Qué incluye

| Función | Detalle |
|---|---|
| **Vista Original** | Muestra el PDF tal cual, con sus tablas, imágenes y formato. |
| **Zoom con los dedos** | Pellizcá para ampliar hasta el 400 %. Tocá el porcentaje para volver al 100 %. |
| **Resaltador** | Arrastrá el dedo sobre el texto para marcarlo (en línea recta marca el renglón). Incluye botón **Deshacer**. |
| **Modo Lectura** | Extrae el texto y lo muestra como un libro, párrafo por párrafo. Tocá un párrafo para subrayarlo. |
| **Colores de fondo** | Blanco, Sepia, Verde, Azul suave y Noche. |
| **Tipografías** | Serif, Sans, Mono y Cursiva. |
| **Tamaño de letra** | Ajustable con un control deslizante. |
| **Atenuador de pantalla** | Bajá el brillo dentro de la app para leer de noche. |
| **Lectura en voz alta** | Usa la voz del teléfono. Anterior / play-pausa / stop / siguiente, y **velocidad de 0,5x a 2,0x**. Mantené apretado un párrafo para que la voz empiece desde ahí. |
| **OCR integrado** | Las páginas escaneadas se procesan con Google ML Kit **dentro del teléfono**. Si la calidad es baja o parece manuscrito, avisa. |
| **Ver original** | En cada página del modo Lectura, botón para comparar con la página real del PDF (útil para tablas). |
| **Modo claro / oscuro** | Se cambia desde el ícono de sol en la barra superior. |
| **Guarda tu progreso** | Al reabrir un PDF te deja en la misma página, con el mismo zoom, en el mismo párrafo y con tus subrayados. |

<p align="center">
  <img src="screenshots/02-original-claro.jpg" width="230" alt="Modo Original claro">
  <img src="screenshots/04-original-oscuro.jpg" width="230" alt="Modo Original oscuro">
  <img src="screenshots/06-informacion.jpg" width="230" alt="Ajustes y ventana de información">
</p>

---

## 🚀 Cómo se usa

1. Abrí la app y tocá **Abrir PDF** (o el ícono de carpeta arriba a la derecha) y elegí un archivo.
2. Vas a ver dos pestañas:
   - **Original**: el PDF tal cual. Activá **Resaltador** para marcar texto con el dedo (desactivalo para volver a hacer scroll). Pellizcá para hacer zoom.
   - **Lectura**: la primera vez procesa las páginas (texto directo u OCR si están escaneadas). Podés empezar a leer mientras sigue trabajando.
3. En **Lectura**:
   - Tocá **Ajustes** para elegir color de fondo, tipografía, tamaño y brillo.
   - Tocá un párrafo para **subrayarlo** (tocalo de nuevo para sacar el subrayado).
   - Tocá **Voz** para mostrar los controles de lectura en voz alta y ajustar la velocidad.
4. Cerrá la app tranquilo: cuando vuelvas a abrir el mismo PDF, retomás donde lo dejaste.

> 💡 Si la voz no suena en español: en el teléfono andá a **Ajustes → Idioma → Salida de texto a voz** y descargá la voz en español.
>
> 💡 Los PDFs muy grandes o escaneados tardan un poco la primera vez que abrís **Lectura** (el OCR demora unos segundos por página). Es normal.

---

## 📲 Instalación

1. Descargá el APK desde la sección **[Releases](../../releases)** de este repositorio.
2. Abrilo desde el teléfono. Android te va a pedir permiso para **instalar apps de esta fuente**: aceptalo (una sola vez).
3. Si Google Play Protect muestra un aviso de "app no verificada", es porque la app **no está publicada en Play Store** ni firmada con una clave de producción (ver más abajo). Podés elegir *Instalar de todas formas*.

**Requisitos:** Android 8.0 (API 26) o superior. Tamaño aproximado: 68 MB (incluye el modelo de OCR, por eso no necesita internet).

---

## 🔒 Seguridad y privacidad

Te explico con transparencia qué hace y qué no hace la app, para que no tengas que confiar a ciegas:

- **Sin publicidad ni rastreadores propios.** No hay anuncios, cuentas, ni registro de usuarios.
- **Tus PDFs no salen del teléfono.** La lectura, el OCR y la voz se procesan localmente. La app no sube ni comparte tus documentos.
- **Pocos permisos.** No pide acceso a cámara, micrófono, contactos, ubicación, SMS ni almacenamiento general. Los archivos se abren con el selector del sistema, que da acceso solo al PDF que elegís.
- **Sobre el permiso de Internet:** el manifiesto incluye `INTERNET` y `ACCESS_NETWORK_STATE`. Los declara la librería de Google ML Kit (la que hace el OCR) y no son necesarios para usar la app: todas las funciones andan sin conexión.
- **Verificá el archivo vos mismo.** Antes de instalar, podés comprobar que el APK es el original:

  ```
  SHA-256: 205bc3a4d2df820a019baed0dd362a1d6dd8229f752c44fb3b72f367b83a08fd
  ```

  En Linux/macOS: `sha256sum LectorPDF.apk` · En Windows (PowerShell): `Get-FileHash LectorPDF.apk -Algorithm SHA256`

- **Análisis antivirus:** analizado en VirusTotal el 30/11/2026 → **0 detecciones sobre 66 motores** ([ver resultado](https://www.virustotal.com/gui/file/205bc3a4d2df820a019baed0dd362a1d6dd8229f752c44fb3b72f367b83a08fd)). Ningún proveedor lo marcó como malicioso. Ojo: un análisis limpio es una muy buena señal, pero no una garantía absoluta; por eso también te dejo el hash para que verifiques que el archivo es el original.

> ℹ️ **Sobre la firma:** este APK es una *build de depuración* (`debug`), firmada con la clave de depuración estándar de Android. Es normal en apps de distribución personal y no implica nada malo, pero por eso Android/Play Protect puede mostrar advertencias genéricas.

---

## 🛠️ Hecho con

- Kotlin + Jetpack Compose (Material 3)
- `PdfRenderer` de Android (vista Original)
- [PdfBox-Android](https://github.com/TomRoush/PdfBox-Android) (extracción de texto)
- [Google ML Kit – Text Recognition](https://developers.google.com/ml-kit/vision/text-recognition) (OCR en el dispositivo)
- Motor de texto a voz (TTS) de Android

---

## ☕ Apoyá el proyecto

La app es gratis. Si te resultó útil, dentro de la app hay un botón **“Invitame una Donsatur”** (ícono ⓘ arriba a la derecha) con los datos para colaborar de forma voluntaria.

---

## 📄 Créditos

Desarrollado por **AS** · Todos los derechos reservados · V2.0
