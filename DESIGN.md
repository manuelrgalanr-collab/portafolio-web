# DESIGN.md — Manuel Galán

Guía de marca de Manuel Galán. Es la referencia para cualquier pieza: web, portafolio,
propuestas, posts y presentaciones.

**Fuente original:** el design system "Manuel Galán" en Claude
(https://claude.ai/artifact/URnRqeMvwA6Etc3sAoWghT). Si algo cambia allí, actualiza este archivo.
Los logos y las fuentes están en [`marca/`](marca/).

---

## La idea: la firma y el punto

- **La firma.** El monograma `mg.` está escrito a mano y representa el criterio de una persona,
  no de una agencia. Es el símbolo de la marca y no se modifica.
- **El punto.** El punto final es lo único en color, en Terracota. Representa la decisión que se
  toma *antes* de ejecutar: *"No ejecuto campañas a ciegas. Primero entiendo lo que haces, cómo
  piensas y a dónde quieres llegar."* Cierra titulares, marca la cifra clave y da su forma
  redonda a los botones.

**Regla de oro:** el blanco y el negro dominan, el terracota se dosifica y el vino solo acompaña.
Si una pieza tiene más color que negro, deja de ser esta marca.

## Voz

- Primera persona, **yo → tú**, tuteando siempre: *"Te ayudo a…"*. Nunca *"Ayudamos a…"* ni *"usted"*.
- Directa, de alguien que ejerce el oficio, con un poco de humor. Frases cortas que afirman.
- Prohibido: *"potencia tu marca"*, *"lleva tu negocio al siguiente nivel"*, *"estrategias 360 innovadoras"*.
- Titulares en sentence case que terminan en punto `acento`: *Estrategia antes que ejecución.*
  Las preguntas llevan su signo y no el punto de color.
- Labels siempre en MAYÚSCULAS con tracking amplio: `SOCIAL MEDIA · META ADS · CONTENIDO`.
- Sin emojis en piezas de marca (feed, web, portafolio, propuestas).
- Cifras siempre reales y con contexto (*"+38% de alcance en 90 días"*). Si no hay dato, no se inventa.

## Color

Proporción **60 / 30 / 8 / 2**: `surface` · `ink` · `acento` · `vino`. Colores siempre planos, sin degradados.

| Token | Claro | Oscuro | Uso |
|---|---|---|---|
| `surface` (Blanco Hueso) | `#f7f6f2` | `#0e0f12` | Fondo base, el 60% de cualquier pieza. |
| `surface-raised` | `#ffffff` | `#17191e` | Tarjetas y bloques. Se separan por tono o con `line`, nunca con sombra. |
| `surface-inverse` | `#0e0f12` | `#f7f6f2` | Bloques de contraste: banners, cierres, slides de impacto. |
| `on-inverse` | `#f7f6f2` | `#0e0f12` | Texto sobre `surface-inverse` (17.7:1). |
| `ink` (Negro Tinta) | `#0e0f12` | `#f7f6f2` | Titulares y texto principal (≥15:1). |
| `ink-muted` (Grafito) | `#5a5d66` | `#9ea1aa` | Texto secundario, pies de foto y labels (≥5.4:1). |
| `line` (Niebla) | `#dad8d2` | `#2a2d34` | Filetes de 1px, divisores, bordes. Decorativo, nunca único indicador de estado. |
| `acento` (Terracota) | `#b4472a` | `#e07a55` | El punto, cifras clave, botón primario y bloques de cierre. Como texto, solo titulares y frases cortas (5.0:1). |
| `acento-strong` | `#8e3720` | `#ee9a7b` | Hover y pressed del botón primario. |
| `on-acento` | `#f7f6f2` | `#0e0f12` | Texto sobre `acento`. |
| `vino` | `#7a1f2b` | `#d9808a` | Detalles: enlaces, tags, labels de categoría, íconos destacados, subrayados. Nunca a la escala del terracota. |
| `vino-bloque` | `#7a1f2b` | `#7a1f2b` | Fondo para piezas premium: portadas, lanzamientos, cierre de presentación. |
| `tinte` | `#f4e7e1` | `#2b1d1a` | Fondo cálido para tags y citas. Texto encima en `ink` o `vino`. |
| `focus` | = `acento` | = `acento` | Anillo de foco de 2px sólido con offset de 2px. |

- **No pongas terracota y vino uno sobre otro** (1.9:1 entre ellos).
- El terracota no va como texto sobre `tinte` ni sobre `vino`.

## Tipografía

**Instrument Sans** es la única familia de texto (Google Fonts, licencia OFL; archivos en
[`marca/fonts/`](marca/fonts/)). La tipografía de la firma (*Mrs Saint Delafield*) vive solo
dentro del logo y **no se usa para escribir**.

| Estilo | Tamaño / interlineado | Peso | Tracking | Uso |
|---|---|---|---|---|
| `display` | 72px / 0.98 | 700 | -0.035em | Una vez por pieza: portada, hero. Termina en punto `acento`. |
| `h1` | 48px / 1.08 | 600 | -0.025em | Titular de sección, post o carrusel. Termina en punto `acento`. |
| `h2` | 32px / 1.2 | 600 | -0.015em | Subtítulos, slides interiores. |
| `h3` | 22px / 1.35 | 600 | — | Títulos de tarjeta, servicio o caso. |
| `body-lg` | 18px / 1.6 | 400 | — | Entradillas. |
| `body` | 16px / 1.6 | 400 | — | Texto corrido, máx. 68 caracteres por línea. |
| `caption` | 13px / 1.45 | 500 | — | Pies de foto y metadatos, en `ink-muted`. |
| `label` | 12px / 1.3 | 500 | 0.32em | Siempre en MAYÚSCULAS. Eyebrows, categorías, navegación, en `ink-muted` o `vino`. |

En posts de 1080 px: display 128px, h1 92px, body 32px, label 22px.

## Espaciado, forma y layout

- Escala de 4px: `space-1` 4 · `space-2` 8 · `space-3` 12 · `space-4` 16 · `space-6` 24 ·
  `space-8` 32 · `space-12` 48 · `space-16` 64 · `space-24` 96.
- Entre secciones web, `space-24` (96px). Márgenes laterales en escritorio, `space-16` (64px).
  El aire es parte de la marca.
- `radius-0` (esquinas rectas) en imágenes, tarjetas, posts y bloques. `radius-sm` (4px) en
  campos de formulario. `radius-full` solo para lo que evoca el punto: botones, tags y avatares.
- **Sin sombras.** Los planos se separan con `surface-raised` o con un filete de 1px en `line`.
- Layout alineado a la izquierda, con mucho margen. Nada de titulares centrados.

## Logo

Archivos en [`marca/logos/`](marca/logos/). El juego completo (principal, vertical, wordmark,
monocromos, avatares y PNG) está en el design system original.

| Pieza | Cuándo |
|---|---|
| Principal (`mg.` sobre `MANUEL \| GALÁN`) | Por defecto: portafolio, propuestas, presentaciones. Mínimo 180px. |
| Horizontal `mg-horizontal.svg` | Espacios bajos y anchos: header web, firma de correo, banner. Mínimo 160px. |
| Negativo (`-negativo`) | Sobre `surface-inverse`, `vino-bloque` o foto oscura. Punto `#e07a55`. |
| Monograma `mg-monograma.svg` | Firma pequeña en posts y marca de agua. Mínimo 32px. |
| Avatar terracota | Foto de perfil principal en redes. |

- Área de respeto: la altura de la `m` del monograma, libre en todo el contorno.
- El punto va en `acento`; sobre fondo terracota pasa a hueso. **Nunca en vino.**
- No cambiar el trazo, no recomponer con otra tipografía, no mover el nombre respecto de la g,
  no poner el logo a color sobre terracota, sin sombras, contornos, giros ni deformaciones.
- Arriba a la izquierda en web y documentos; abajo a la izquierda en posts.

## Componentes

**Botón** — forma de píldora (`radius-full`), Instrument Sans 600 a 15px, padding 12 × 24px, ~44px de alto.
Texto de acción de 2 a 4 palabras con verbo y tuteo (*Agenda una llamada*, *Ver portafolio*).
- Primario: fondo `acento`, texto `on-acento`, hover `acento-strong`. Uno por pantalla o sección.
- Secundario: borde 1.5px `ink`, sin relleno; en hover borde y texto pasan a `vino`.
- Enlace: texto `vino` subrayado con offset de 4px; en hover pasa a `ink`.
- Tag: estilo `label` en `vino` sobre `tinte`.
- Deshabilitado: fondo `line`, texto `ink-muted`.
- No: degradados, sombras, esquinas rectas, dos primarios juntos, *"Click aquí"*.

**Post de Instagram** — 4:5 (1080 × 1350), margen 96px, monograma de 145px abajo a la izquierda.
Versiones: Claro (~60% del feed), Tinta (datos y frases de impacto), Terracota (cierres y CTA,
máx. 1 de cada 9) y Vino (solo anuncios importantes). Sin fotos de stock con texto encima.

**Banner de LinkedIn** — 1584 × 396 sobre `surface-inverse`, todo alineado a la derecha con margen
de 88px; los primeros ~560px de la izquierda quedan libres (los tapa la foto de perfil).

## Imagen e iconografía

- Retratos reales trabajando, luz natural cálida, fondos limpios, color ligeramente desaturado
  para que el terracota sea el único color vivo.
- Capturas de dashboards y reportes como prueba de trabajo, en `surface-raised` con filete `line`.
- Nada de stock de "gente señalando una laptop", íconos 3D ni ilustraciones genéricas.
- Íconos: Lucide, trazo 1.5px, 20–24px, en `ink`, `ink-muted` o `vino`. Sin rellenos ni mezclas de familias.

## Accesibilidad

Todo el texto supera 4.5:1 en ambos temas. El terracota sobre hueso (5.0:1) sirve para
titulares y textos cortos, no para párrafos. Foco visible siempre: anillo de 2px en `focus`.
