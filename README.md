# Edwin Steven Niño Torres

**Ingeniero de Sistemas y Computación — UPTC, Colombia.**

Desarrollo full-stack, entre plataformas institucionales, infraestructura de radiodifusión y software de escritorio y móvil.

<div align="center">
  <img src="raaa.png" alt="RAAA" width="140"/>
</div>

---

## Proyectos

### GELI — Gestión de equipos de laboratorio
> Sistema institucional para el INCITEMA (UPTC), construido bajo los requisitos de la acreditación ISO/IEC 17025:2017.

Partí de un prototipo académico desarrollado en equipo y lo llevé, en solitario, a una solución entregada y adecuada a la infraestructura técnica de la universidad. Esquema Oracle de 50 tablas con 45 disparadores de auditoría sobre 36 tablas de historial; 71 puntos de acceso REST sobre Spring Boot; SPA en Angular con 51 vistas y conformidad WCAG 2.1 AA; autenticación federada contra el Keycloak institucional mediante OIDC con PKCE.

`Angular 21` · `TypeScript` · `Spring Boot` · `Java 21` · `Oracle` · `Keycloak` · `GitLab` · `Jenkins` · `SonarQube`

<sub>Repositorio institucional privado.</sub>

---

### [RAAADIO](https://github.com/juanitomanoplateada/raaadio) — Automatización radial
> Software de escritorio para Windows que automatiza emisoras comunitarias. ~37.000 líneas de C++17, más ~10.000 de pruebas.

Surgió de un año operando la infraestructura digital de una emisora comunitaria. La automatización comercial exige licencias fuera del alcance de una estación de ese tamaño. RAAADIO reúne en una sola aplicación dos decks, AutoDJ, pauta publicitaria, transmisión a Icecast, registro de emisión y respaldos verificados, y funciona sin internet.

El hilo de audio nunca espera por E/S de disco: los decks leen por adelantado en otro hilo, y la grabación, el registro de emisión y la transmisión pasan por búferes FIFO lock-free con hilos dedicados, de modo que un disco lento no produce cortes en emisión.

`C++17` · `JUCE 8` · `SQLite` · `CMake` · `Icecast`

---

### [Lanceros Stereo 94.1 FM](https://github.com/juanitomanoplateada/lancerosfm) — De FM a internet, extremo a extremo
> Cadena completa de transmisión y sitio web para una emisora comunitaria de Tuta, Boyacá. En operación desde 2025.

Desde la captura del audio en consola hasta la reproducción en el navegador, con los metadatos de la canción sincronizados a lo largo de todo el recorrido. Un servicio en Flask procesa los registros diarios de emisión y expone la canción al aire por HTTP; el codificador inyecta el título en el momento de codificar, de modo que audio y metadato lleguen alineados pese a viajar por rutas distintas y con latencias distintas.

El sitio es una aplicación Angular prerenderizada y sin backend propio: recibe el audio y el título directamente de Zeno Media, se reconecta sola si se cae la red y se instala como aplicación.

`Python` · `Flask` · `Angular 22` · `TypeScript` · `Server-Sent Events` · `PWA` · `Icecast` · `BUTT` · `Zeno Media`

**[lancerosfm.com](https://www.lancerosfm.com/)**

---

### [LancerosFM App](https://github.com/juanitomanoplateada/lancerosfm-app) — La emisora en el teléfono
> App móvil de Lanceros Stereo, compañera del sitio web. En beta para Android; la versión para iPhone está pendiente de pruebas en un equipo real.

Suma lo que un navegador no puede hacer: sigue sonando con la pantalla apagada, se detiene durante una llamada y vuelve al directo al colgar. En Android añade despertador, widget, Android Auto y Google Cast. El despertador pone la emisora aunque la app esté cerrada y, si no carga en 40 segundos, suena la alarma del teléfono.

Tampoco tiene backend: el teléfono, las redes y las URL del stream se leen de un archivo que publica el sitio, así que cambiarlos no exige lanzar otra versión.

`Flutter` · `Dart` · `Kotlin` · `just_audio` · `audio_service` · `Android Auto` · `Google Cast`

**[Descargar la beta para Android](https://github.com/juanitomanoplateada/lancerosfm-app/releases)**

---

### [ytaPDF](https://github.com/juanitomanoplateada/ytaPDF) — Editor de PDF en el navegador
> Unir, organizar, rellenar, firmar, censurar y anotar documentos PDF, y editar el texto que ya traen, sin que el archivo salga del equipo.

Sin backend: el despliegue sirve archivos estáticos y todo el procesamiento, incluido el OCR, ocurre del lado del cliente. Instalada como PWA, funciona sin conexión.

La parte difícil es editar el texto original, porque un PDF no guarda párrafos sino órdenes para dibujar glifos en posiciones fijas. El editor interpreta esas órdenes, reconstruye los párrafos, retira los glifos anteriores y escribe los nuevos con la fuente incrustada del documento, en lugar de tapar el texto con rectángulos blancos.

`Svelte 5` · `TypeScript` · `Vite` · `PDF.js` · `pdf-lib` · `Fabric.js` · `Tesseract.js`

**[ytapdf.vercel.app](https://ytapdf.vercel.app/)**

---

## Tecnologías

- **Backend** — Java · Spring Boot · Python · Flask · APIs REST
- **Frontend** — Angular · TypeScript · Svelte · JavaScript · HTML · CSS · SCSS
- **Móvil** — Flutter · Dart · Kotlin
- **Datos** — Oracle · SQL · SQLite · MongoDB
- **Sistemas** — C++17 · JUCE · programación multihilo
- **Infraestructura** — Keycloak · OAuth 2.0 / OIDC · Docker · Git · GitLab · Jenkins · SonarQube · Icecast

---

## Portafolio

**[edwinnino-service-portfolio.vercel.app](https://edwinnino-service-portfolio.vercel.app/)** · [Hoja de vida (PDF)](https://edwinnino-service-portfolio.vercel.app/cv/Edwin-Nino-Torres-CV.pdf)

---

## Contacto

- **Correo** — [edwinnino.dev@gmail.com](mailto:edwinnino.dev@gmail.com)
- **LinkedIn** — [Edwin Steven Niño Torres](https://www.linkedin.com/in/edwin-steven-ni%C3%B1o-torres-292b01282)

Español (nativo) · Inglés (B1)
