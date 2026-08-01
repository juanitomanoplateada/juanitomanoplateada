# Edwin Steven Niño Torres

**Ingeniero de Sistemas y Computación — UPTC, Colombia.**

Desarrollo full-stack, entre plataformas institucionales, infraestructura de radiodifusión y software de escritorio.

<div align="center">
  <img src="raaa.png" alt="RAAA" width="140"/>
</div>

---

## Proyectos

### GELI — Gestión de equipos de laboratorio
> Sistema institucional para el INCITEMA (UPTC), construido bajo los requisitos de la acreditación ISO/IEC 17025:2017.

Partí de un prototipo académico desarrollado en equipo y lo llevé, en solitario, a una solución adecuada a la infraestructura técnica de la universidad. Esquema Oracle de 50 tablas con 45 disparadores de auditoría sobre 36 tablas de historial; 71 puntos de acceso REST sobre Spring Boot; SPA en Angular con 51 vistas y conformidad WCAG 2.1 AA; autenticación federada contra el Keycloak institucional mediante OIDC con PKCE.

`Angular` · `TypeScript` · `Spring Boot` · `Java 21` · `Oracle` · `Keycloak` · `Jenkins` · `SonarQube`

<sub>Repositorio institucional privado.</sub>

---

### [RAAADIO](https://github.com/juanitomanoplateada/raaadio) — Automatización radial
> Software de escritorio para automatización de emisoras comunitarias. ~10.400 líneas de C++17.

Surgió de un año operando la infraestructura digital de una emisora comunitaria. La automatización comercial exige licencias fuera del alcance de una estación de ese tamaño, y las alternativas gratuitas están descontinuadas. El hilo de audio nunca espera por E/S de disco: la grabación y la pre-escucha pasan por búferes FIFO lock-free en hilos dedicados, de modo que un pico de carga del sistema no produce cortes en emisión.

`C++17` · `JUCE 8` · `SQLite` · `CMake`

---

### [Lanceros Stereo 94.1 FM](https://github.com/juanitomanoplateada/lanceros-stereo) — De FM a internet, extremo a extremo
> Cadena completa de transmisión para una emisora comunitaria de Tuta, Boyacá. En operación desde hace más de un año.

Desde la captura del audio en consola hasta la reproducción en el navegador, con los metadatos de la canción sincronizados a lo largo de todo el recorrido. Un servicio en Flask procesa los registros diarios de emisión y expone la canción al aire por HTTP; el codificador inyecta el título en el momento de codificar, de modo que audio y metadato lleguen alineados pese a viajar por rutas distintas y con latencias distintas.

`Python` · `Flask` · `Angular` · `TypeScript` · `Icecast` · `BUTT` · `Zeno Media`

**[lancerosfm.online](https://lancerosfm.online/)**

---

### [ytaPDF](https://github.com/juanitomanoplateada/ytaPDF) — Editor de PDF en el navegador
> Unir, reorganizar y anotar documentos PDF sin que el archivo salga del equipo.

Sin backend: el despliegue sirve archivos estáticos y todo el procesamiento ocurre del lado del cliente. La parte difícil es la fidelidad de la exportación, porque el lienzo de edición y el documento PDF usan sistemas de coordenadas incompatibles: situar el texto exige leer las métricas de ascendente y descendente de la fuente incrustada para derivar el desplazamiento real de la línea base.

`Svelte 5` · `TypeScript` · `Vite` · `PDF.js` · `pdf-lib` · `Fabric.js`

**[ytapdf.vercel.app](https://ytapdf.vercel.app/)**

---

## Tecnologías

**Backend** — Java · Spring Boot · Python · Flask · APIs REST
**Frontend** — Angular · TypeScript · Svelte · JavaScript · HTML · CSS
**Datos** — Oracle · SQL · SQLite
**Sistemas** — C++17 · JUCE · programación multihilo
**Infraestructura** — Keycloak · OAuth 2.0 / OIDC · Docker · Git · Jenkins · SonarQube · Icecast

---

## Portafolio

**[service-portfolio-raaa.vercel.app](https://service-portfolio-raaa.vercel.app/)**

---

## Contacto

**Correo** — [edwinnino2404@gmail.com](mailto:edwinnino2404@gmail.com)
**LinkedIn** — [Edwin Steven Niño Torres](https://www.linkedin.com/in/edwin-steven-ni%C3%B1o-torres-292b01282)

Español (nativo) · Inglés (B1)

---
