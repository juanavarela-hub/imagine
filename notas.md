# Notas de conversión HTML → Elementor Pro

## Archivos generados

| Archivo | Tipo Elementor | Descripción |
|---|---|---|
| `header.json` | Theme Builder → Header | Navbar sticky con logo, Nav Menu (Pro) y botón CTA |
| `footer.json` | Theme Builder → Footer | Columnas de links, redes sociales, copyright y menú legal |
| `imagine-software-gestion-empresarial.json` | Page | Landing page completa (10 secciones) |

---

## Configuración manual requerida en WordPress

### 1. Menus de navegación (OBLIGATORIO)
Los widgets Nav Menu requieren que existan menús creados en **Apariencia → Menús** de WordPress con los siguientes slugs:

| Slug usado en JSON | Contenido |
|---|---|
| `menu-principal` | Soluciones (con dropdown de 9 items), Soporte técnico, Kit Digital, Quiénes somos, Blog |
| `menu-soluciones-footer` | ERP Servicios, ERP Industria, iDOC, iCont, iScanCert, CRM, iWork, iWhatsApp Firmas, iPublisher |
| `menu-empresa-footer` | Quiénes somos, Blog, Soporte técnico, Contacto |
| `menu-legal` | Política de privacidad, Aviso legal, Cookies |

**Dropdown "Soluciones" en menú principal:**
- Cada ítem del dropdown tiene icono SVG + nombre + subtítulo
- En Elementor Pro Nav Menu, los sub-items son ítems hijo del menú en WordPress
- Los iconos de Lucide SVG no son nativos de Elementor; se pueden añadir con CSS custom o usando Font Awesome (ver sección de efectos)

### 2. Fuente tipográfica
El CSS original carga fuentes desde Google Fonts pero el archivo `css2` no está disponible en el repositorio. **Asumo Inter** (fuente común en SaaS B2B modernos).

**Acción:** Confirmar qué fuente usa el sitio real (inspeccionar https://www.imagine-cs.com/) y reemplazar `"Inter"` en todos los widgets tipográficos por la fuente correcta. Configurar en **Elementor → Ajustes → Tipografía predeterminada**.

### 3. Variables CSS originales
El CSS usa variables (`--blue`, `--gray-500`, `--off-white`) cuyos valores exactos no están en el repositorio. He usado los equivalentes más probables:

| Variable original | Valor usado | Justificación |
|---|---|---|
| `--blue` | `#2563eb` | Tailwind blue-600, estándar en SaaS B2B |
| `--gray-500` | `#6b7280` | Tailwind gray-500 estándar |
| `--off-white` | `#f8fafc` | Equivalente Tailwind slate-50 |

**Acción:** Inspeccionar el sitio en producción y corregir si los valores son diferentes. Actualizar en **Elementor → Ajustes → Color predeterminado**.

### 4. Rutas de imágenes
Las imágenes en el JSON apuntan a `https://www.imagine-cs.com/OLD/wp-content/uploads/` (inferida). Las rutas reales deben verificarse y las imágenes subirse a la **Biblioteca de medios de WordPress**. Actualizar las URLs en cada widget Image.

### 5. Cookie Banner
El banner de cookies (con localStorage) requiere configuración manual. Opciones:
- Plugin: **GDPR Cookie Consent** o **Complianz**
- Custom: Widget HTML con el código original del banner
- Popup de Elementor Pro con trigger de primera visita

No está incluido en el JSON porque requiere configuración backend.

### 6. Vídeo Hero de fondo
El vídeo MP4 está alojado en `https://www.imagine-cs.com/OLD/wp-content/uploads/2019/07/Building-7279-1.mp4`. En Elementor, la sección Hero usa CSS custom para insertar el `<video>`. **Alternativa recomendada:** Usar el widget **Background Video** nativo de Elementor en los ajustes de sección (más fiable y con fallback automático).

**Pasos:** En la sección Hero → Estilo → Fondo → Vídeo → pegar URL del MP4.

### 7. Anchor IDs de secciones
Las secciones con `"attributes": {"id": "soluciones"}` etc. requieren que en Elementor se configure el **ID de CSS** de la sección (panel → Avanzado → ID CSS).

---

## Efectos y animaciones

### 1. Reveal al scroll (fadeInUp)
- **Original:** Clases `.reveal` + `.visible` gestionadas por `main.js` con IntersectionObserver
- **Solución:** CSS `animation: fadeInUp 0.6s ease both` con `@keyframes` inline en `custom_css` de cada widget
- **Limitación:** Las animaciones se ejecutan al cargar la página, no al hacer scroll. Para scroll-triggered nativo:
  - Usar **Elementor Pro → Motion Effects → Entrance Animation** (opción recomendada, sin JS externo)
  - Configurar en cada sección/widget: `Animate on scroll: Fade In Up`

### 2. Stagger de tarjetas (reveal-d1, reveal-d2)
- **Original:** Clases `.reveal-d1`, `.reveal-d2` con `animation-delay` de 150ms y 300ms
- **Solución:** CSS `animation-delay: 0.15s` y `0.30s` en `custom_css` respectivo
- Las tarjetas de problemas (pg_prob08, pg_prob10, pg_prob12) tienen delays escalonados

### 3. Navbar scroll (transparent → white + shadow)
- **Original:** JS togglea clase `.scrolled` al hacer scroll
- **Solución:** Elementor sticky header genera automáticamente `.e-sticky--active` que se puede usar en CSS
- El `custom_css` del header ya incluye la transición de sombra

### 4. Carrusel de logos (infinite scroll)
- **Original:** CSS `animation: logos-scroll` en `.logos-track` con `translateX` infinito
- **Solución:** Widget Image Carousel de Elementor con `autoplay`, 5 slides visibles, velocidad 800ms, sin arrows ni dots
- Los logos incluyen `filter: grayscale(100%)` con hover en color (en `custom_css`)
- **Nota:** El carrusel de Elementor usa Slick.js internamente y puede no replicar exactamente el efecto de scroll continuo del original. Para scroll continuo perfecto: usar widget HTML con el CSS/HTML original

### 5. Carrusel de testimonios (paginado)
- **Original:** 3 "páginas" con 3 testimonios cada una, navegación prev/next con `translateX`
- **Solución:** Widget Testimonial Carousel de Elementor Pro con 3 slides visibles (desktop), 2 (tablet), 1 (móvil), sin autoplay
- **Diferencia:** El layout original tiene 1 card grande (dark) + 2 cards pequeñas. El widget de Elementor usa cards uniformes
- Para replicar el layout exacto: requiere HTML widget o Flexbox Container manual con CSS

### 6. Contadores animados (Counter widget)
- **Original:** `data-count` attributes gestionados por `main.js` con animación de número
- **Solución:** Widget Counter nativo de Elementor Pro (duración 2000ms)
- Valores: 30+, 70+, 20+ con labels correspondientes

### 7. Hover en tarjetas de soluciones y blog
- **Original:** Probablemente `transform: translateY(-3px)` + `box-shadow` en hover
- **Solución:** CSS en `custom_css` de cada sección con `:hover` nativo
- No requiere JS

### 8. Hover en imágenes de blog (zoom)
- **Original:** `transform: scale(1.04)` en thumbnail al hover
- **Solución:** CSS `transition: transform 0.4s ease` + `:hover { transform: scale(1.04) }` con `overflow: hidden` en el contenedor
- Implementado en `custom_css` de los widgets Image del blog

---

## Elementos que requieren Popup de Elementor (configuración manual)

- **Cookie Banner:** Crear Popup en Elementor → Templates → Popups con trigger "After X seconds" (1 segundo) y condición "Primera visita". Usar localStorage para no mostrar si ya fue aceptado (requiere Custom JS o plugin).

---

## Widgets utilizados

| Sección | Widget Elementor |
|---|---|
| Header: logo | Image |
| Header: navegación | Nav Menu (Pro) |
| Header: CTA | Button |
| Footer: logo | Image |
| Footer: descripción | Text Editor |
| Footer: redes sociales | Social Icons |
| Footer: links Soluciones | Nav Menu (Pro) |
| Footer: links Empresa | Nav Menu (Pro) |
| Footer: contacto | Icon List |
| Footer: copyright | Text Editor |
| Footer: links legales | Nav Menu (Pro) |
| Hero: eyebrow/subtítulo | Text Editor |
| Hero: h1 | Heading |
| Hero: botones | Button (×2) |
| Soluciones: header | Heading + Text Editor |
| Soluciones: grid 9 cards | Text Editor (HTML inline) |
| Statement | Heading + Text Editor + Button |
| Problemas: header | Heading + Text Editor |
| Problemas: 3 cards | Text Editor (HTML inline, ×3 columnas) |
| Stats | Counter (Pro) ×3 |
| Clientes carousel | Image Carousel |
| Testimonios | Testimonial Carousel (Pro) |
| Blog: header | Heading + Text Editor |
| Blog: cards | Image + Text Editor (×3 columnas) |
| Kit Digital | Image |
| CTA final | Heading + Text Editor + Button (×2) |

---

## Diferencias de estilo no replicables exactamente

1. **Dropdown del menú con iconos SVG Lucide:** Elementor Pro Nav Menu no soporta iconos SVG custom en sub-items nativamente. Alternativa: usar Font Awesome iconos equivalentes o CSS para añadir iconos vía `::before`.

2. **Layout testimonios original (1 dark card grande + 2 small):** El Testimonial Carousel usa cards uniformes. Para replicar exactamente, crear sección con Flexbox Container con HTML widget.

3. **Tipografía exacta:** Sin acceso al CSS original, la fuente usada (Inter) puede diferir. Verificar en producción.

4. **Vídeo hero con overlay:** Implementado via CSS custom. Elementor tiene soporte nativo de vídeo de fondo en sección (más recomendado).

5. **Navbar transparente en hero → blanca en scroll:** El header de Elementor siempre tiene fondo. Para la versión transparente inicial sobre el hero: usar Template Condition para que el header no se aplique en el hero, o usar CSS con `.e-sticky--active`.
