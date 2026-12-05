# Lenin Moncada · Portafolio profesional

Página web profesional (landing page estática) para **Lenin Josue Moncada Oseguera**, Licenciado en Contaduría Pública y Finanzas, Supervisor Contable, Tegucigalpa, Honduras.

Marca personal: **Lenin Moncada · Contabilidad · Finanzas · Gestión**.

- **Sin frameworks ni backend.** HTML5 semántico + CSS3 + JavaScript vanilla. No requiere Node.js, compilación ni instalación para producción.
- **Sin dependencias externas en runtime.** Fuentes, iconografía (SVG), ilustraciones y código QR se sirven localmente. No hay peticiones a terceros, ni rastreadores, ni formularios que almacenen datos.
- **Accesible** (objetivo WCAG 2.2 AA), **responsive** (360–1920 px), con `prefers-reduced-motion`, navegación por teclado, `focus-visible`, `skip-link`, y contenido visible sin JavaScript.
- **SEO**: `lang="es-HN"`, meta tags, Open Graph, Twitter Card, favicon SVG, theme-color, JSON-LD `Person`, robots.txt. Título: *Lenin Moncada | Contabilidad y Finanzas en Honduras*.

---

## Estructura

```
lenin-moncada/
├── referencias/                 ← material original y referencias PRIVADAS (no se publica ni se versiona)
│   ├── HOJA DE VIDA LENIN MONCADA 2026.pdf
│   ├── Lenin_Josue_Moncada_Oseguera_CV3.pdf
│   ├── mmg-referencia.md
│   ├── mmg-referencia-img.png
│   └── extraidos/               ← activos extraídos para revisión (no producción)
│       └── lenin-moncada-foto-original.png
├── public/                      ← ÚNICO contenido destinado a producción
│   ├── index.html
│   ├── favicon.svg
│   ├── robots.txt
│   └── assets/
│       ├── css/styles.css       ← sistema de diseño (variables CSS, grid, responsive, animaciones)
│       ├── js/main.js           ← menú accesible, scroll, IntersectionObserver, contadores, progreso
│       ├── images/
│       │   ├── lenin-moncada.webp      ← foto profesional optimizada (ver nota de verificación)
│       │   ├── lenin-moncada.png       ← fallback PNG
│       │   ├── logo-lm.svg             ← monograma LM
│       │   ├── apple-touch-icon.png
│       │   ├── og-image.png            ← 1200×630 generada localmente
│       │   └── qr-contacto.svg         ← QR generado localmente (WhatsApp)
│       ├── fonts/               ← Lora + Inter (woff2, OFL, subsets latin/latin-ext, fuentes variables)
│       └── documents/           ← reservado para currículum público aprobado (.gitkeep); no contiene PDFs
├── .gitignore                   ← excluye referencias/, node_modules, etc.
└── README.md
```

`referencias/` está excluido del repositorio Git mediante `.gitignore` para evitar publicar documentos privados. `public/` contiene exclusivamente archivos listos para producción.

---

## Contenido

Fuente principal: **`referencias/Lenin_Josue_Moncada_Oseguera_CV3.pdf`** (versión actualizada Sep 2026), complementada por `HOJA DE VIDA LENIN MONCADA 2026.pdf`. El sitio de **MMG Consultor** (`mmg-referencia.md` + `mmg-referencia-img.png`) se usó **solo como referencia de diseño, estructura y UX**; no se reutilizan sus datos, textos, logotipos, código ni recursos, ni información de su propietario (Mariano Madrid).

### Datos verificados publicados

- Nombre: Lenin Josue Moncada Oseguera · marca Lenin Moncada
- Título: Licenciado en Contaduría Pública y Finanzas · Supervisor Contable
- COHPUCP activo · Tegucigalpa, Honduras
- Contacto: +504 9902-1528 (principal) · +504 8826-4785 (secundario) · lenin.moncadahn@gmail.com · LinkedIn `josue-moncada-73b35a16b`
- HONDUTEL, Supervisor Contable, jun-2018–actualidad (telecomunicaciones): ingresos, costos, gastos, SAP FI + AS/400, cierres, conciliaciones, CxP, SAR, control interno, liderazgo
- ZINETH S. DE R.L., Consultor Contable Independiente, ene-2024–feb-2025 (desarrollo de software): estructura contable inicial, catálogo, estados financieros, base para obligaciones fiscales
- UNAH: Licenciatura 2018 · Pasante de Maestría en Administración de Empresas (**no** MBA obtenido)
- 4 diplomados: Tributación Hondureña (UNITEC 2025) · Reformas al Régimen de Facturación (SAR) · NIIF para PYMES (Deloitte) · SAP FI Módulo Financiero (Udemy)
- Competencias técnicas y profesionales del CV3; **SAP FI, AS/400, Excel intermedio-avanzado, NIIF para PYMES, ISR, ISV, retenciones, SAR, AMDC, IA aplicada a las finanzas**; español nativo, inglés básico

### NO inventado

Sin clientes adicionales, testimonios, recomendaciones, certificaciones, cifras, porcentajes de rendimiento, resultados económicos, auditoría externa, ni reclamos de desarrollo de software. Los mockups visuales están etiquetados **"Ejemplo ilustrativo"** y no contienen datos reales. No se publican **datos de recomendaciones personales** ni los PDFs originales sin autorización. Lenin no se presenta como desarrollador de software.

---

## Identidad visual (refinamiento: dirección artística propia)

**Evolución visual sobre la misma base**, sin cambiar estructura, secciones, copy ni funcionalidad. MMG Consultor sigue siendo **solo referencia** de estructura/UX; la identidad ahora es **propia, neutral y ejecutiva**, alejada de la paleta azul/turquesa, la estética fintech, la cuadrícula técnica del hero y la sensación de plantilla.

**Carácter:** elegante · profesional · sobria · editorial · ejecutiva · atemporal · clara · muy legible. Como una **firma profesional contable/financiera**, no una consultoría tecnológica. Neutral; **sin colores políticos**. Más protagonismo del nombre **Lenin Moncada**. Menos look tecnológico; cuadrícula técnica disminuida a textura sutil; no fintech-dashboard.

### Monograma LM

SVG `LM` más fino y editorial (`favicon.svg`, `assets/images/logo-lm.svg`); grafito + champagne; funciona sobre claro y oscuro; sirve de favicon; `apple-touch-icon.png` y `og-image.png` regenerados con la nueva paleta. Descriptor: **Contabilidad · Finanzas · Gestión**.

### Paleta cromática (nueva)

Variables CSS en `:root`. **Champagne = acento, no dominante.** Sin degradados llamativos fintech. Fondos claros cálidos + secciones oscuras grafito. Sin turquesas, verdes brillantes ni azules cercanos a la referencia.

| Rol | Variable | Hex |
|---|---|---|
| Grafito profundo | `--c-graphite` | `#21262C` |
| Grafito suave | `--c-graphite-soft` | `#2C333B` |
| Champagne | `--c-champagne` | `#C0A26C` |
| Champagne oscuro | `--c-champagne-dark` | `#9D7C4C` |
| Marfil cálido | `--c-ivory` | `#F7F3ED` |
| Piedra clara | `--c-stone` | `#ECE6DD` |
| Blanco cálido | `--c-paper` | `#FFFCF8` |
| Texto secundario | `--c-muted` | `#4F5863` |

- Roles derivados: `--c-ink` texto, `--c-on-dark`, `--c-on-dark-muted`, `--c-line`, `--c-accent-text` (pequeño texto champagne sobre claro, contraste AA), `--c-accent-light` (champagne sobre grafito), `--c-accent-dark`.
- `theme-color` `#24292F`. Botón primario champagne + texto grafito (sin degradado).
- **Compatibilidad:** se conservan alias `--color-*` remapeados a la nueva paleta.
- **Contraste WCAG 2.2 AA** re-verificado (cálculo + axe-core + muestreo de píxeles): 0 violaciones. `#4F5863` sobre fondos claros ≥4.5; champagne sobre grafito ≥4.5; texto grafito sobre champagne ~6.3. `#C0A26C`/`#9D7C4C` se usan para acento/no-texto donde no alcanza 4.5 en texto pequeño; `--c-accent-text` para pequeño texto.

### Tipografía

- **Títulos:** **Lora** (400/600/700; sin pesos finos) · **Cuerpo / navegación / botones / etiquetas:** **Inter** (400/500/600).
- Fuentes **locales** woff2 (OFL), subsets latin/latin-ext, `font-display: swap`, **sin peticiones externas**. (JetBrains Mono retirado.)
- **Legibilidad:** base mínima **16px**; párrafos importantes **17–18px**; **nada <13px** (verificado en DOM); `clamp()` fluido; interlineado ~1.65; contraste excelente. Tamaños mínimos respetados en escritorio y móvil.

### Microdetalles contables discretos + animación sutil

Sin saturar. **Elementos permitidos** presentes de forma sobria: etiquetas flotantes (SAP FI, NIIF para PYMES, Control interno + normativa), **números/referencias de fondo con opacidad baja** (marcas de agua `01…08`, `LM`, y referencias en ilustraciones) y **chips flotantes decorativos** vía pseudo-elementos CSS `::before/::after` (puramente decorativos, no texto del DOM, `pointer-events:none`, opacidad contenida; p. ej. **iconos de calculadora** (SVG, sin texto), **signos de lempira `L`/`LPS` y dólar `$`**, **valores numéricos** (`L 0.00`, `$ 0.00`, `0.00`, `1,000.00`, `34.8%`, `2026`), signos contables (`%`, `+`, `−`, `=`, `Σ`, `÷`, `×`), términos contables (`Conciliación`, `Balance general`, `Estado de Resultados`, `Cierre mensual`, `Control interno`, `NIIF`, `SAP FI`, `AS/400`); **sin nombres de instituciones** como `AMDC`, `UNAH`, `COHPUCP`, `SAR`), **líneas finas animadas** (`spark`, `flow-line`, `draw-line`, reglas champagne), **mini tarjetas documentales/financieras ilustrativas** (`.panel`, `.mini-panel`, conciliación, catálogo, Balance/Estado de Resultados, `.credentials`, `.contact-qr`), papelería contable, `Ejemplo ilustrativo`. Estilo **"Ejemplo ilustrativo"**; sin datos reales ni cifras inventadas.

**Microanimaciones (más vivas pero discretas):** fade + `translateY` corto · reveal en viewport (IntersectionObserver) · **stagger** en tarjetas · trazado progresivo SVG · flotación ligera continua en chips/tarjetas/marcas de agua · formas que derivan · **contadores suaves** (solo indicadores verificables) · hover sutil · barra de progreso · nav activa. Nada distrayente, sin parpadeo ni exageración. **`prefers-reduced-motion`** elimina/reduce lo no esencial (chips + formas + marcas de agua + marquee). **Formas decorativas sin texto** (puntos, anillos, barras, cuadrados champagne, líneas finas, **iconos de calculadora**, símbolos `$`/`L`; `aria-hidden`, sin contraste requerido, deriva lenta).

**Evitado:** lluvia de números, bolsa agresiva, parpadeo, partículas invasivas, calculadoras caricaturescas/ilustraciones infantiles, glassmorphism pesado, brillos neón, fondos cargados, exceso de flotantes, movimiento infinito cansino, plantillas genéricas.

**Sigue aplicando:** `prefers-reduced-motion`, contenido visible sin JS, `focus-visible`, WCAG 2.2 AA, sin dependencias externas, sin cambios de contenido.

### Fotografía profesional

- La foto se **extrajo del PDF** `HOJA DE VIDA LENIN MONCADA 2026.pdf` (página 1, recurso JPEG 314×314 embebido) con `pdfimages`. Es el recurso gráfico de mayor tamaño y no tiene máscara; los demás recursos de la página son iconos pequeños (55–83 px).
- **Copia original conservada**: `referencias/extraidos/lenin-moncada-foto-original.png`.
- **Versión optimizada web**: `public/assets/images/lenin-moncada.webp` + fallback `lenin-moncada.png` (480×480, sin metadatos).
- ⚠️ **Pendiente de revisión humana**: no pude inspeccionar visualmente la imagen (mi modelo no interpreta imágenes). El usuario indicó que la página 1 contiene una fotografía de Lenin; **confirma visualmente que el recurso extraído corresponde a la fotografía correcta** antes de publicar. La resolución original es baja (314×314); verifica nitidez en pantalla. No se generó ni sustituyó por ninguna foto inventada ni de otra persona. Si no se confirma, el sitio puede retirarse sustituyendo las dos `<picture>` por la composición tipográfica LM (prevista como respaldo).

### Código QR

`assets/images/qr-contacto.svg` generado **localmente** (sin servicios externos) apuntando a `https://wa.me/50499021528?text=…` con el mensaje sugerido. Regenerar si cambia el número/mensaje.

---

## Secciones de la página

1. **Navegación** sticky con monograma LM, nombre, anclas (Inicio, Perfil, Especialización, Experiencia, Formación, Contacto), CTA "Hablemos", menú hamburguesa móvil accesible (Escape, foco atrapado, `aria-expanded`).
2. **Hero** oscuro, cuadrícula técnica + iluminación azul/turquesa, dos columnas; etiqueta `CONTABILIDAD Y FINANZAS · HONDURAS`; título *Precisión contable. Confianza financiera.*; CTAs; indicadores 8+ años / 4 diplomados / COHPUCP activo (contador animado); foto + panel financiero ilustrativo + etiquetas SAP FI / Control interno / NIIF para PYMES.
3. **Franja de competencias**: Contabilidad · SAP FI · NIIF para PYMES · AS/400 · Tributación · Control interno · Excel · Análisis financiero; desplazamiento suave, versión estática con `prefers-reduced-motion`.
4. **01 Sobre mí**: composición editorial con foto, credenciales, incl. UNAH + maestría en curso.
5. **02 Especialización**: 6 tarjetas (Contabilidad y cierres; Control de ingresos y conciliaciones; Estados financieros; Tributación hondureña; Sistemas ERP y herramientas; Supervisión y control interno), iconos SVG + detalle visual. Competencias, no servicios garantizados.
6. **03 Enfoque**: sección oscura; flujo conectado **Registrar → Validar → Analizar → Informar**.
7. **04 Experiencia**: timeline moderna HONDUTEL + ZINETH con responsabilidades verificadas y etiquetas; sector telecomunicaciones / desarrollo de software.
8. **05 Experiencia aplicada**: 3 casos reales (Supervisión y control de ingresos; Estructuración contable de empresa tecnológica; Información financiera para decisiones gerenciales) con miniaturas SVG/HTML/CSS ilustrativas, sin cifras inventadas ni datos confidenciales.
9. **06 Formación**: Licenciatura UNAH 2018 + Maestría UNAH en curso/pasante + 4 diplomados con instituciones; **sin fechas ni certificaciones inventadas**.
10. **07 Herramientas**: Sistemas empresariales (SAP FI, AS/400) · Análisis financiero (Excel, estados, reportes) · Normativa (NIIF PYMES, ISR, ISV, retenciones, SAR, AMDC) · Tecnología (IA aplicada a las finanzas) + competencias profesionales. **Sin barras de %**.
11. **08 Contacto**: sección oscura; *Conversemos sobre nuevas oportunidades.*; WhatsApp (provisional `https://wa.me/50499021528` + mensaje sugerido), teléfono(s), correo, LinkedIn, ubicación; QR; **botón "Descargar currículum" preparado pero deshabilitado** (no muestra enlace roto; ver pendientes).
12. **Footer**: LM, Lenin Moncada, descriptor, enlaces rápidos, correo, LinkedIn, WhatsApp, Tegucigalpa Honduras, **año dinámico**, nota.

### Animaciones y UX

Aparición progresiva con **IntersectionObserver**, opacidad + pequeños desplazamientos, líneas SVG animadas, hover discretos, contadores **solo para indicadores verificables**, barra de progreso de lectura, navegación activa por sección, `scroll-behavior: smooth`, microinteracciones, flotación ligera, franja móvil. Todo respeta **`prefers-reduced-motion`**; el contenido permanece visible sin JavaScript (`.no-js`) y sin layout shift.

### Responsive

Diseñado y probado a **360, 390, 768, 1024, 1440, 1920 px**. `clamp()` fluido, ancho máximo 1240 px, hero a una columna en móvil, tarjetas sin comprimir, sin desbordamiento horizontal, objetivos táctiles ≥44 px, menú móvil intencional.

---

## Requisitos técnicos

- HTML5 semántico · CSS3 (Grid, Flexbox, variables, `clamp`, `mask`, `@media`) · **JavaScript Vanilla** · SVG · **IntersectionObserver**.
- Sin React/Vue/Angular/WordPress/Bootstrap/backend. Sin dependencias externas. Sin `node_modules` en producción.

---

## Ejecutar localmente

Solo necesitas servir la carpeta `public/` con cualquier servidor estático. **No hay paso de compilación.**

```bash
# Opción A — Python (sin instalar nada)
python3 -m http.server 8000 --directory public
# → http://localhost:8000

# Opción B — Python desde dentro de public
cd public && python3 -m http.server 8000

# Opción C — npx serve (Node; solo para desarrollo, no se usa en producción)
npx serve public

# Opción D — abrir el archivo directamente (funciona, aunque http.server es preferible)
#   file:// .../public/index.html
```

## Publicar en hosting convencional

1. Sube **todo el contenido de `public/`** a la raíz del hosting (o a la carpeta pública configurada). No subas `referencias/`, este README ni `.gitignore`.
2. No se requiere Node.js, PHP, compilación ni variables de entorno. Funciona en hosting estático (GitHub Pages, Netlify, Vercel, Cloudflare Pages, S3+CloudFront, cPanel, etc.). `robots.txt` está en la raíz de `public/`.
3. **Cuando se confirme el dominio definitivo**:
   - Añade `<link rel="canonical" href="https://TU-DOMINIO/">` (actualmente comentado en `index.html`).
   - Convierte `og:image`, `og:url` y `twitter:image` a **URLs absolutas** con el dominio.
   - `og:url`, canonical y `sitemap.xml`: crear `sitemap.xml` listando las URLs reales y referenciarlo en `robots.txt` (`Sitemap: https://TU-DOMINIO/sitemap.xml`).
   - Si el sitio no está en la raíz, revisa que las rutas de `assets/` sigan siendo relativas (lo son).
4. **HTTPS** recomendado. Configurar cabeceras de caché (larga para `assets/fonts`, `assets/images`, `assets/css`, `assets/js` con versionado; no-cache para `index.html`) y compresión (gzip/brotli) — opcional.
5. `og-image.png`, `favicon.svg`, `apple-touch-icon.png`, `qr-contacto.svg`, `robots.txt` ya están generados localmente.

### Currículum descargable (pendiente)

El componente "Descargar currículum" está **preparado pero deshabilitado**: no existe todavía un currículum público aprobado y **no se publica el PDF original** sin autorización. Cuando Lenin apruebe una versión pública **sin números telefónicos de referencias personales**:
1. Guardar el PDF aprobado en `public/assets/documents/lenin-moncada-cv.pdf`.
2. Descomentar el `<a class="btn btn-soft-dark" href="assets/documents/lenin-moncada-cv.pdf" download>` en `#contacto`.
3. Eliminar el `<button disabled>` temporal. Ver el comentario en `index.html`.

---

## Accesibilidad

`lang="es-HN"`, jerarquía de encabezados correcta, `skip-link`, `aria-label`/`aria-labelledby`, `aria-hidden` en decorativos, `aria-expanded`/`aria-controls`, `focus-visible`, contraste accesible, `alt` en imágenes, menú por teclado (Tab/Escape), sin dependencia de animación, objetivo WCAG 2.2 AA.

---

## Pruebas realizadas

Construcción + servidor local estático + **Playwright + Chrome** + **axe-core 4.14** + **html-validate** (scripts de prueba temporales fuera del repositorio; no requeridos para producción):

- **Carga**: HTTP 200 en `/`, `styles.css`, `main.js`, `fonts.css`, fuentes woff2, imágenes (`webp`, `png`, `svg`, `qr`), `favicon.svg`, `robots.txt`. Sin `404`, sin errores/warnings de consola, sin recursos rotos, **sin peticiones externas**.
- **Responsive**: capturas de pantalla completas generadas en 360, 390, 768, 1024, 1440 y 1920 px (escritorio + móvil + menú abierto); **sin desbordamiento horizontal** (`scrollWidth ≤ innerWidth`). (Capturas no revisables visualmente por mí; ver limitación abajo.)
- **Funcional**: menú móvil abre/cierra con `aria-expanded`, Escape cierra, enlaces internos desplazan + foco, navegación activa, barra de progreso, volver arriba, contadores, `prefers-reduced-motion`, fallback sin JS (`no-js`), año dinámico.
- **Accesibilidad**: `axe-core` WCAG 2.1/2.2 A + AA + best-practice → **0 violaciones**; 1 elemento `color-contrast` "incomplete" que no puede verificarse automáticamente por usar **degradado** (revisado manualmente por contraste calculado). `html-validate` → **0 errores**. Contraste verificado con cálculo WCAG y muestreo de píxeles renderizados.
- **SEO/a11y**: JSON-LD `Person` parseable, meta tags, OG/Twitter, estructura de encabezados, `alt`, `lang`, `robots.txt`.

> **Limitación**: mi modelo **no interpreta imágenes**, así que las capturas no pudieron revisarse visualmente por mí; la revisión visual final (tipografía, espaciado, composición) debe hacerla una persona. Tampoco está disponible Lighthouse en este entorno; los objetivos (Performance/Accessibility/Best Practices/SEO ≥95) son **orientativos a verificar** con Lighthouse/PageSpeed tras desplegar, no resultados ya medidos.

### Cómo re-ejecutar las pruebas

```bash
python3 -m http.server 8000 --directory public &
# con Playwright + Chrome: capturas + chequeos (script temporal, no requerido para producción)
```

---

## Aspectos pendientes de confirmar con Lenin

- ✅ Fuente de datos: **CV3** como principal; confirmar vigencia de cifras (p. ej. "más de 8 años", COHPUCP activo, maestría en curso).
- ⚠️ **Fotografía**: confirmar visualmente que la imagen extraída del PDF corresponde a la fotografía correcta; verificar nitidez (original 314×314). Ver `referencias/extraidos/`.
- ⚠️ **WhatsApp**: confirmar que **+504 9902-1528** está habilitado para WhatsApp antes de la publicación definitiva (enlace provisional `wa.me/50499021528`).
- ⚠️ **Teléfono secundario** +504 8826-4785 (aparece solo en el CV "HOJA DE VIDA 2026"): confirmar que debe publicarse. El principal +504 9902-1528 se muestra como preferente.
- ⚠️ **Currículum descargable**: proporcionar versión pública aprobada (sin números de referencias) o dejar el botón deshabilitado; **no se publican los PDFs originales sin autorización**. Las recomendaciones personales del CV1 no se publican.
- ⚠️ **Maestría**: confirmar estado ("pasante"/en curso). No se presenta como MBA obtenido.
- ⚠️ **IA aplicada a las finanzas**: verificar alcance exacto antes de destacarla.
- ⚠️ **Dominio**: definir dominio para canonical, Open Graph, sitemap y robots. Hoy no se inventa ninguno.
- ⚠️ Revisión final **visual** y **WCAG 2.2 AA** por una persona; medición Lighthouse post-despliegue.

---

## Git

Repositorio Git local inicializado. `referencias/` está en `.gitignore`. No se ha hecho commit/push automático; revisa `git status`, añade tu nombre/correo de Git y haz commit manualmente. No se publican documentos privados.
