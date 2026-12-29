# Heimdall — Roadmap de Expansión: Atlas Cósmico 3D

Plan estratégico, arquitectónico y de producción 3D para evolucionar **Heimdall** más allá del hackathon hacia una plataforma interactiva para explorar **todo el universo en 3D**: naves, satélites, asteroides, planetas, estrellas, nebulosas, agujeros negros y galaxias.

---

## 1. Visión del Producto

Transformar Heimdall de un dashboard especializado en seguridad contra incendios en microgravedad (NASA PSI) a un **Atlas Cósmico Interactivo en 3D**:

* El módulo actual de **NASA PSI + FireHazR** (`PsiCatalogPage.jsx`, `FireHazRPage.jsx`) se conserva intacto como un **"Laboratorio de Ciencia Orbital"** anclado a la Tierra y la ISS.
* Sobre la base ya construida (React 19 + Three.js/R3F + Node/Express + MongoDB + Copiloto IA + Web Audio procedural), la plataforma se expande para cubrir múltiples escalas astronómicas, combinando **modelos `.glb` creados en Blender** (asistidos por **Claude + Blender MCP**) con **renders procedurales/shaders GLSL** para fenómenos astrofísicos masivos.

---

## 2. Inventario Actual Reutilizable

Heimdall ya cuenta con piezas clave que aceleran esta evolución sin empezar desde cero:

* **Pipeline 3D y normalización:** `frontend/src/components/three/PlanetViewer.jsx`, `PlanetModel.jsx`, `normalize-model.js` (centra cualquier `.glb` y normaliza su dimensión máxima a `2` unidades), `LowPolySpace.jsx`, `SolarSystemScene.jsx`.
* **Catálogo base de modelos (`assets3d/`):**
  * `assets3d/planetas/` (10 cuerpos del Sistema Solar)
  * `assets3d/asteroides/` (13 asteroides: `Apophis`, `Bennu`, `Ceres`, `Didymos`, `Dimorphos`, `Eros`, `Hygiea`, `Itokawa`, `Juno`, `Pallas`, `Psyche`, `Ryugu`, `Vesta`)
  * `assets3d/nuevasNaves/` y `assets3d/naves/` (naves exploradoras, lander, OVNI)
  * `assets3d/ISS/` (`issNuevo.glb`), `assets3d/millenium/`, `assets3d/trajesEspaciales/`
* **Superficies y entornos conceptuales:** `EnvironmentLandscape.jsx` y `surface-preview.js`.
* **Audio procedural sin archivos externos:** `frontend/src/audio/sound-engine.js` (Web Audio API).
* **Copiloto IA con tool-calling y streaming SSE:** `api/src/services/devin.service.js` y `api/src/services/agent-tools.js`.
* **Comparador de entidades:** `frontend/src/pages/ComparePage.jsx`.

---

## 3. Arquitectura por Escalas: "Scale Realms"

El principal reto técnico al unir una nave espacial (metros) con una galaxia (cientos de miles de años luz) es la **precisión numérica y de cámara en Three.js** (evitar *z-fighting*, temblores de cámara y distancias imposibles).

### Solución: Escenas aisladas por reino de escala
Cada reino vive centrado en `(0, 0, 0)` con su propia escala relativa, iluminación y transición visual (efecto *hyperjump* / zoom cósmico) desde el `MissionHub`:

| Reino | Qué contiene | Técnica principal |
|---|---|---|
| **1. Órbita y Hardware** | ISS, telescopios (JWST, Hubble), sondas (Voyager), trajes EVA, naves, asteroides cercanos | `.glb` desde Blender + Blender MCP |
| **2. Sistema Solar** | Sol, 8 planetas, lunas principales (Luna, Europa, Titán, Ío, Encélado), cinturón de asteroides | `.glb` + órbitas en `SolarSystemScene` |
| **3. Vecindario Estelar** | Tipos de estrellas (enanas rojas, gigantes azules, enanas blancas, púlsares), exoplanetas, sistemas múltiples (TRAPPIST-1) | Shaders de plasma/superficie + `.glb` base |
| **4. Escala Galáctica y Relativista** | Agujeros negros (Sagitario A*, M87*), nebulosas, cúmulos globulares, Vía Láctea, Andrómeda | Shaders GLSL + `THREE.Points` / `InstancedMesh` + geometría híbrida |
| **5. Escala Cosmológica** *(largo plazo)* | Grupos locales, supercúmulos, red cósmica de filamentos | Nubes de partículas y nodos interactivos |

---

## 4. Estrategia Híbrida de Renderizado 3D

No todo lo del espacio se debe modelar de la misma forma. La regla general será: **objetos sólidos/estructurales en Blender (`.glb`)** y **fenómenos luminosos, gaseosos o de millones de partículas en shaders/procedural en Three.js**.

### 4.1. Qué modelar en Blender (`.glb`)
* Naves espaciales, rovers, estaciones modulares, satélites y telescopios (JWST, Hubble, Voyager, módulos lunares/marcianos).
* Asteroides, cometas (cuerpo sólido) y lunas irregulares.
* Planetas estilizados / low-poly, sistemas de anillos y cortes transversales (ej. interior de un planeta o módulo espacial).
* Accesorios o hitos icónicos de superficie (cráteres, bases lunares, antenas).

### 4.2. Qué renderizar con Shaders / Procedural en Three.js
* **Agujeros Negros (`BlackHoleModel.jsx`):**
  * Esfera negra absoluta (horizonte de eventos) + anillo de fotones.
  * Disco de acreción con *Custom Shader GLSL* (ruido animado girando, gradiente térmico y efecto Doppler simulado) + halo superior/inferior simulando lente gravitacional.
  * *Opcional híbrido:* usar mallas base de disco/chorros exportadas desde Blender y aplicarles shaders animados en R3F.
* **Galaxias (`GalaxyModel.jsx`):**
  * `THREE.Points` (50,000–150,000 partículas) generadas matemáticamente (brazos en espiral logarítmica, bulbo central cálido, estrellas azules jóvenes en brazos, variantes elípticas e irregulares).
  * Peso casi nulo en red (~0 MB en assets) y 60 FPS fluidos.
* **Nebulosas y Supernovas (`NebulaModel.jsx`):**
  * Capas de *billboards*/sprites aditivos o volúmenes ligeros con ruido procedural y colores por emisión espectral (H-alfa, O-III).
* **Púlsares / Estrellas:**
  * Esfera con shader de plasma turbulento + conos de chorros relativistas (*jets*) rotando sobre el eje magnético.

---

## 5. Pipeline de Producción 3D: Blender + Blender MCP + Claude

Dado que los modelos 3D se crearán con **Blender** conectado mediante **Blender MCP** a **Claude**, conviene estandarizar un flujo de trabajo para que cada `.glb` generado funcione a la primera dentro de Heimdall.

### 5.1. Flujo de trabajo
1. **Brief / Prompt a Claude vía Blender MCP:** describir el objeto, estilo visual (low-poly facetado coherente con `assets3d/` o estilizado PBR ligero), proporciones y partes móviles esperadas.
2. **Construcción asistida en Blender:** Claude genera/ajusta mallas, materiales, UV básicos y jerarquía de objetos en escena mediante el MCP.
3. **Archivo fuente:** guardar el `.blend` original en `assets3d/blender/` (o subcarpeta por categoría) para futuras ediciones.
4. **Exportación a `.glb`:** exportar únicamente el asset final a `assets3d/<categoria>/<nombre>.glb`.
5. **Integración en Frontend:** importar el `.glb` como módulo URL en Vite (sin duplicar en `frontend/public/`). `normalizeModel()` centrará y escalará el modelo automáticamente al renderizarlo.

### 5.2. Reglas de oro para prompts y exportación en Blender MCP
Cuando le pidas a Claude construir modelos en Blender, incluir siempre estas restricciones técnicas:

* **Origen y orientación:**
  * Centrar el objeto en `(0, 0, 0)` con transformaciones aplicadas (`Ctrl+A` → Scale & Rotation).
  * Frente del objeto apuntando a `+Z` o eje consistente (crítico para naves y telescopios que siguen trayectorias).
* **Presupuesto de polígonos (Web 60 FPS):**
  * Asteroides y objetos pequeños: **300 – 1,500 triángulos**.
  * Planetas / lunas: **1,000 – 4,000 triángulos**.
  * Naves, telescopios, estaciones detalladas: **3,000 – 15,000 triángulos**.
* **Jerarquía y nombres de mallas (para animar en Three.js):**
  * Nombrar sub-objetos de forma semántica (ej. `solar_panel_left`, `solar_panel_right`, `dish_antenna`, `thruster_glow`, `ring_system`) en lugar de `Cube.001`. Así Three.js puede rotar paneles o encender propulsores sin modificar el modelo.
* **Materiales ligeros:**
  * Usar materiales `Principled BSDF` simples (colores sólidos, `Roughness`, `Metallic`, `Emission`) en vez de texturas pesadas de 2K/4K siempre que encaje con el estilo low-poly.
  * Evitar nodos de shader exclusivos de Cycles que no se exportan a glTF/GLB.
* **Sin objetos fantasma en escena:**
  * No exportar cámaras ni luces de Blender dentro del `.glb` (solo mallas y, si aplica, empties de anclaje).
* **Tamaño objetivo por archivo:**
  * Idealmente **< 200 KB** por modelo normal (y < 1 MB para estaciones complejas). Si algún modelo crece, aplicar compresión **Draco** o **Meshopt** al exportar.

---

## 6. Evolución del Código en Heimdall

### 6.1. De `PlanetViewer` a `CosmicViewer`
Generalizar `frontend/src/components/three/PlanetViewer.jsx` para soportar un despachador por tipo de render:
```text
renderType:
  - 'glb'        → PlanetModel / GlbModel (usa normalizeModel)
  - 'black-hole' → BlackHoleModel (shader horizonte + disco acreción)
  - 'galaxy'     → GalaxyModel (Points espiral/elíptica parametrizada)
  - 'nebula'     → NebulaModel (nube procedural)
  - 'star'       → StarModel (plasma + corona/jets)
```

### 6.2. Carga Lazy de `.glb`
Actualmente `SolarSystemScene.jsx` usa `import.meta.glob(..., { eager: true })`. Al crecer a decenas o cientos de modelos (naves, telescopios, asteroides, lunas), conviene migrar a **carga dinámica bajo demanda** (`eager: false` / `preload` al hacer hover o abrir ficha) para mantener rápido el arranque de la aplicación.

### 6.3. Catálogo Universal (`cosmic-catalog` + MongoDB)
Evolucionar `frontend/src/components/three/planet-catalog.js` hacia un esquema unificado (y respaldado en MongoDB vía `api/`):

* **Campos base por objeto:**
  * `id`, `name`, `category` (`planet`, `moon`, `asteroid`, `spacecraft`, `star`, `black-hole`, `galaxy`, `nebula`)
  * `scaleRealm` (`orbital`, `solar-system`, `interstellar`, `galactic`, `cosmological`)
  * `renderType` + `assetPath` o `proceduralConfig`
  * `metrics` (masa, radio/diámetro, distancia, temperatura, periodo orbital/rotación, gravedad)
  * `audioProfile` (firma sonora en `sound-engine.js`)
  * `highlights`, `description`, `realMissionLinks`

---

## 7. Datos Reales + IA Navegante + Audio

### 7.1. APIs astronómicas gratuitas (desde `api/`)
Conectar endpoints con caché en MongoDB para enriquecer los modelos 3D con ciencia real:
* **NASA Exoplanet Archive (TAP API):** miles de exoplanetas reales mapeados a modelos procedurales según temperatura, masa y radio.
* **NASA JPL SBDB / NeoWs:** datos reales de asteroides (incluyendo los 13 que ya viven en `assets3d/asteroides/`).
* **NASA Image and Video Library / APOD:** galería de fotografías reales (JWST, Hubble) junto al modelo 3D interactivo.

### 7.2. Copiloto IA como "Piloto y Guía Astronómico"
Aprovechar `api/src/services/agent-tools.js` para añadir herramientas que disparen acciones en el visor 3D mediante el stream SSE:
* `navigate_to_body(bodyId)` → cambia de escala si es necesario y vuela la cámara al objeto.
* `compare_scales(idA, idB)` → abre el comparador 3D lado a lado.
* `search_cosmic_catalog(query, category)` → busca planetas, agujeros negros, galaxias o naves.
* `start_guided_tour(theme)` → tour narrado por la IA (ej. *"Ciclo de vida de una estrella"* o *"Objetos más extremos del universo"*).

### 7.3. Sonificación Espacial (`sound-engine.js`)
Añadir recetas de síntesis Web Audio por tipo de fenómeno:
* **Agujeros negros:** drones sub-graves y modulaciones gravitacionales al acercar la cámara.
* **Púlsares:** pulsos rítmicos en milisegundos según la frecuencia real de rotación.
* **Gigantes gaseosos / magnetosferas:** ruido filtrado inspirado en emisiones de radio planetarias.

---

## 8. Roadmap por Fases

### Fase 1 — Activar todo el inventario actual (Corto plazo)
- [ ] Habilitar visor 3D y fichas técnicas completas para los **13 asteroides** de `assets3d/asteroides/`, las **naves** (`assets3d/nuevasNaves/`) y la **ISS** (`assets3d/ISS/`).
- [ ] Crear una vista de **Enciclopedia / Explorador Cósmico** con filtros por categoría y búsqueda.
- [ ] Pasar la carga de `.glb` pesados a carga lazy bajo demanda.

### Fase 2 — Blender MCP + Primeros fenómenos profundos (Mediano plazo)
- [ ] Configurar flujo **Claude + Blender MCP** y crear el primer lote de nuevos `.glb`: telescopios (**JWST**, **Hubble**), sondas (**Voyager 1**), lunas clave (**Europa**, **Titán**) y cometa.
- [ ] Implementar `CosmicViewer` soportando `renderType` mixto (`glb` + procedural).
- [ ] Programar los dos primeros shaders/procedurales estrella: **`BlackHoleModel`** (Sagitario A*, M87*) y **`GalaxyModel`** (Vía Láctea, Andrómeda).
- [ ] Añadir selector de **Reinos de Escala** en `MissionHub`.

### Fase 3 — Universo vivo con datos reales e IA (Largo plazo)
- [ ] Migrar el catálogo a MongoDB (`api/`) e integrar **NASA Exoplanet Archive** + **JPL SBDB** + **NASA Image API**.
- [ ] Construir el **Comparador de Escalas 3D** (asteroide vs nave vs planeta vs estrella vs agujero negro).
- [ ] Conectar el **Copiloto IA** para pilotear la cámara, cambiar de escala y narrar tours interactivos con sonificación en `sound-engine.js`.
