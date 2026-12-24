<div align="center">
  <img src="docs/assets/logo.svg" width="96" alt="Logo de VectorLab" />
  <h1>VectorLab</h1>
  <p><b>Editor de gráficos vectoriales SVG en el navegador, con historial, exportación y colaboración P2P experimental.</b></p>
  <img src="https://img.shields.io/badge/estado-prototipo-orange?style=for-the-badge" alt="Estado: prototipo" />
  <img src="https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React 19.2" />
  <img src="https://img.shields.io/badge/TypeScript-6.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 6.0" />
  <img src="https://img.shields.io/badge/Vite-8.3-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite 8.3" />
  <img src="https://img.shields.io/badge/tests-11%20pasan-brightgreen?style=for-the-badge" alt="11 tests" />
  <img src="https://github.com/Luiss2080/VectorLab/actions/workflows/ci.yml/badge.svg" alt="CI" />
  <img src="https://img.shields.io/github/license/Luiss2080/VectorLab?color=blue" alt="Licencia MIT" />
  <img src="https://img.shields.io/github/last-commit/Luiss2080/VectorLab" alt="Último commit" />
  <img src="https://img.shields.io/badge/PRs-bienvenidos-brightgreen.svg" alt="PRs bienvenidos" />
  <p>
    <a href="#-inicio-rápido">Inicio rápido</a> ·
    <a href="#-características">Características</a> ·
    <a href="#️-arquitectura">Arquitectura</a> ·
    <a href="#-pruebas">Pruebas</a> ·
    <a href="#-lo-que-todavía-no-existe">Limitaciones</a> ·
    <a href="#-contribuir">Contribuir</a>
  </p>
</div>

VectorLab es una aplicación **frontend** (React + Zustand + SVG nativo) para dibujar figuras, moverlas, editar sus propiedades y exportar el resultado. Guarda el trabajo en el `localStorage` del navegador. **No es** un servicio con cuentas ni almacenamiento en la nube: no existe backend, y el modal de inicio de sesión es solo maqueta visual.

## 🎬 Vista rápida

<p align="center">
  <img src="docs/screenshots/editor.png" alt="Editor de VectorLab con un rectángulo, un círculo, un triángulo, una línea y un texto sobre el lienzo, barra de herramientas a la izquierda y panel de propiedades a la derecha" width="820" />
</p>

<sub>Captura real de la app en ejecución local, con figuras de ejemplo cargadas.</sub>

### 📱 Más capturas

El dibujo de la casa se precargó como dato de ejemplo; el trazo se hizo con el lápiz. Pulsa una imagen para verla en grande.

<table>
  <tr>
    <td align="center" valign="top" width="100%"><a href="docs/screenshots/figura-seleccionada.png"><img src="docs/screenshots/figura-seleccionada.png" width="100%" alt="Dibujo de una casa con el círculo del árbol seleccionado y sus propiedades" /></a><br /><sub>Figura seleccionada: color, opacidad, posición, radio y capas</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top" width="50%"><a href="docs/screenshots/menu-contextual.png"><img src="docs/screenshots/menu-contextual.png" width="100%" alt="Menú contextual con Duplicar, Traer al Frente, Enviar al Fondo y Eliminar" /></a><br /><sub>Menú contextual con el botón derecho</sub></td>
    <td align="center" valign="top" width="50%"><a href="docs/screenshots/dibujo-libre.png"><img src="docs/screenshots/dibujo-libre.png" width="100%" alt="Trazo azul a mano alzada sobre el dibujo de la casa" /></a><br /><sub>Trazo libre con el lápiz</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><a href="docs/screenshots/exportar.png"><img src="docs/screenshots/exportar.png" width="100%" alt="Ventana Exportar Lienzo con SVG, PNG y JSON" /></a><br /><sub>Exportación a SVG, PNG o JSON</sub></td>
    <td align="center" valign="top" width="50%"><a href="docs/screenshots/manual-rapido.png"><img src="docs/screenshots/manual-rapido.png" width="100%" alt="Ventana Manual Rápido con las herramientas básicas" /></a><br /><sub>Manual rápido integrado</sub></td>
  </tr>
</table>

## ✨ Características

| Característica | Detalle |
| --- | --- |
| Figuras | Rectángulo, círculo, triángulo, línea, texto, trazo libre (lápiz) e imagen |
| Panel de propiedades | Color, posición, dimensiones/radio/extremo de línea, capas (al frente / al fondo) y eliminar |
| Historial | Deshacer/Rehacer con `Ctrl+Z`, `Ctrl+Shift+Z` y `Ctrl+Y` (middleware `zundo`) |
| Persistencia local | Estado guardado automáticamente en `localStorage` (`canvas-storage`) |
| Exportación | **SVG**, **JSON** y **PNG** (rasterizado desde el SVG) |
| Imágenes | Carga desde archivo, guardadas como base64 con **límite de 2 MB** (no hay compresión) |
| Snap a rejilla | Botón opcional en la barra de herramientas |
| Atajos | `Ctrl+C` / `Ctrl+V` (duplica la figura copiada), `Supr`/`Retroceso` para eliminar |
| Lienzo | Zoom con la rueda del ratón y desplazamiento con botón central, `Alt`+arrastre o `Shift`+arrastre; menú contextual (duplicar, capas, eliminar) |
| Robustez | `ErrorBoundary` que permite restablecer el estado local si los datos guardados se corrompen |
| Colaboración (experimental) | Sincronización de figuras con Yjs + WebRTC; ver limitaciones |

## 🏗️ Arquitectura

```mermaid
flowchart TD
    App["App.tsx<br/>atajos, exportar, ayuda"] --> Toolbar["Toolbar"]
    App --> Canvas["CanvasArea<br/>SVG, arrastre, lápiz, zoom"]
    App --> Props["PropertiesPanel"]
    App --> Auth["AuthModal (solo maqueta)"]
    Toolbar --> Store
    Canvas --> Store
    Props --> Store
    Store[("useCanvasStore<br/>Zustand + persist + zundo")] --> LS[("localStorage")]
    Store <--> Collab["useCollaboration<br/>Yjs + y-webrtc"]
    Collab <--> Peers(("otros navegadores"))
    App --> Export["exportService<br/>SVG / JSON"]
    App -->|"PNG"| PNG["canvas.toDataURL"]
```

<details>
<summary>Estructura de carpetas</summary>

```text
src/
├── App.tsx                    # Cabecera, atajos globales, exportación PNG, ayuda
├── components/                # Toolbar, CanvasArea, PropertiesPanel, AuthModal, ErrorBoundary
├── services/exportService.ts  # Exportar a JSON y SVG
└── store/
    ├── useCanvasStore.ts      # Estado de figuras (Zustand + persist + zundo)
    └── useCollaboration.ts    # Sincronización Yjs/WebRTC
MANUAL.md                      # Manual de usuario (versión anterior, ver limitaciones)
```

</details>

## 🚀 Inicio rápido

| Requisito | Versión |
| --- | --- |
| Node.js | 22 (la que usa el CI) |
| npm | incluido con Node |

```bash
git clone https://github.com/Luiss2080/VectorLab.git
cd VectorLab
npm ci
npm run dev      # servidor de desarrollo de Vite
```

Otros comandos:

```bash
npm run build    # tsc -b + vite build
npm run lint     # oxlint
npm run test     # vitest run
```

## 🧪 Pruebas

`npm run test` ejecuta **11 pruebas** en 3 archivos (Vitest + Testing Library, entorno jsdom): el store del lienzo (5), la barra de herramientas (3) y el `ErrorBoundary` (3). El CI (`.github/workflows/ci.yml`) corre lint, build y tests con Node 22. **No** hay pruebas de `CanvasArea`, exportación ni colaboración.

## 🔒 Seguridad

- **La colaboración usa una sala fija y pública** (`figuras-vectoriales-room`): cualquiera que abra la app a la vez puede ver y cambiar tu lienzo. No dibujes nada confidencial.
- La conexión pasa por servidores de señalización externos. No hay cuentas, permisos ni salas privadas.
- Los problemas de seguridad se informan según la [política de seguridad](SECURITY.md).

## 🚧 Lo que todavía no existe

- **No se puede volver a cargar un JSON exportado**, aunque la ventana de exportación diga que sirve «para cargarlo después»: no hay función de importar.
- **No está adaptada a móvil:** a 390 px los paneles se superponen y tapan el lienzo.
- **Sin cuentas ni nube:** `AuthModal` no envía nada a ningún servidor; "Iniciar sesión" y "Continuar con Github" no hacen nada.
- **Colaboración experimental:** usa una sala fija (`figuras-vectoriales-room`) y servidores de señalización públicos codificados en el código (`wss://signaling.yjs.dev` y uno en herokuapp, que pueden no estar disponibles). Cualquiera que abra la app en esa sala comparte el lienzo; no hay salas privadas, permisos ni cursores. Cada cambio reemplaza el arreglo completo de figuras, por lo que ediciones simultáneas pueden pisarse.
- Los identificadores de figura se generan con `Date.now()`; dos creaciones en el mismo milisegundo podrían colisionar.
- Sin selección múltiple, agrupación ni redimensionado con manejadores.
- `MANUAL.md` es anterior a varias funciones (menciona solo SVG/JSON al exportar).

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Leé la [guía de contribución](CONTRIBUTING.md) y el [código de conducta](CODE_OF_CONDUCT.md) antes de abrir un PR. Para bugs o ideas usá las [plantillas de issues](../../issues/new/choose); los problemas de seguridad se reportan según la [política de seguridad](SECURITY.md). ¿Dudas? Mirá [SUPPORT.md](SUPPORT.md). Los cambios por versión están en el [CHANGELOG](CHANGELOG.md).

## 📄 Licencia

Distribuido bajo la licencia MIT. Ver [LICENSE](LICENSE).

<div align="center">
  <sub>Hecho por Luiss2080 · React, Zustand y Yjs</sub>
</div>
