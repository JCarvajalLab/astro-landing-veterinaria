# Historial del proyecto

> **Para la IA:** lee primero la sección **1. Estado actual** y solo si hace falta la **2. Decisiones importantes**. No necesitas revisar todo el repositorio. Las secciones 3 y 4 son consulta puntual.
>
> **Regla de actualización:** este archivo se actualiza antes de cada push o merge a GitHub mediante un commit atómico (`docs(historial): registra <cambio>`). Si el cambio no está aquí, para la IA no existe.

---

## 1. Estado actual

_Máximo ~15 líneas. Se reescribe en cada actualización, no se acumula._

- **Proyecto:** landing (veterinaria) — Landing page de una veterinaria
- **Repositorio:** https://github.com/JCarvajalLab/astro-landing-veterinaria
- **Última actualización:** 2026-11-12
- **Fase activa:** `phase/05-launch` (Proyecto 1 completado al 100% y actualizado a `v1.0.1`)
- **Rama de trabajo:** `develop` (rama de integración)
- **Último commit relevante:** `fix(schedule): unifica criterio de horarios de fin de semana con portal de agendamiento`
- **Despliegue:** servidor local activo en `http://localhost:4321/`; producción en Cloudflare Pages en `https://huellitas-vet.pages.dev` (vinculado a GitHub con CI/CD automático).
- **Qué funciona:** Landing page veterinaria completa con portal de agendamiento clínico `/agendar` en 4 pasos con fechas dinámicas en tiempo real, página 404 personalizada con ilustración vectorial y animaciones CSS nativas fluidas, cabeceras HTTP de seguridad (`_headers`), SEO integral con dominio real `https://huellitas-vet.pages.dev`, imagen Open Graph oficial (`og-image.jpg`), navegación limpia en Navbar y Footer sin hashes, consistencia de horarios dominicales, modo nocturno integral, Schema.org JSON-LD `VeterinaryCare`, robots.txt, README profesional y 0 vulnerabilidades.
- **Qué está en progreso:** Cierre final de `v1.0.1` y transición al Proyecto 2.
- **Bloqueos o problemas conocidos:** ninguno.
- **Siguiente paso concreto:** Proyecto 1 cerrado al 100% con éxito. Iniciar Proyecto 2 (Portafolio con casos de estudio) en una nueva conversación.

## 2. Decisiones importantes

_Una línea por decisión. Evita que la IA proponga de nuevo algo ya descartado._

| Fecha | Decisión | Motivo | Alternativas descartadas |
|-------|----------|--------|--------------------------|
| 2026-11-12 | Configurar `public/_headers` para Cloudflare Pages | Endurecimiento HTTP (`X-Frame-Options`, `nosniff`, `strict-origin`) en CDN sin servidor | Dejar cabeceras por defecto sin protección |
| 2026-11-12 | Cálculo dinámico de fechas hábiles en `/agendar` | Evita fechas pasadas estáticas en el portafolio y sincroniza min/value con el día actual | Fechas fijas en el HTML |
| 2026-11-12 | Unificar dominio real en SEO a `https://huellitas-vet.pages.dev` | Garantiza canonical URLs, JSON-LD, robots.txt y Open Graph absolutos funcionales en producción | Usar dominio ficticio o URLs relativas |
| 2026-11-11 | Usar Astro 5+ con JavaScript y Tailwind CSS v4 | Sitios rápidos, costo cero de despliegue y menor complejidad sin TypeScript ni frameworks extra | React/Next.js, Vue/Nuxt, Django |
| 2026-11-11 | Adaptar especialistas a `.agents/skills/*/SKILL.md` | Descubrimiento automático y carga bajo demanda (Progressive Disclosure) en Gemini / Antigravity | Archivos planos sin autodescubrimiento |
| 2026-11-11 | Fijar ESLint v9 LTS con flat config y plugins oficiales | Garantiza estabilidad, 0 vulnerabilidades en audit y soporte de linting para componentes `.astro` | ESLint v10-alpha |
| 2026-11-11 | Generar preview local interactivo antes de consolidar cambios | Permite revisión visual y feedback temprano del usuario antes de commits/push | Avanzar sin feedback visual previo |
| 2026-11-11 | Menú móvil accesible con JavaScript nativo sin dependencias | Cero sobrecarga de bundle, control de `aria-expanded` y cierre con tecla Escape | Librerías pesadas o frameworks de UI |
| 2026-11-11 | Incorporar soporte de modo nocturno (Dark Mode) en Fase 5 | Requerimiento de usuario para mejorar accesibilidad y experiencia visual | No contemplar modo nocturno |
| 2026-11-11 | Usar `<details>` y `<summary>` nativos para sección FAQ | Máxima accesibilidad WCAG y cero JavaScript de cliente para interacción | Acordeones pesados basados en JS/React |
| 2026-11-11 | Protección antispam silenciosa con honeypot | Bloquea bots sin fricción para el usuario tutor evitando CAPTCHAs invasivos | ReCaptcha / hCaptcha |
| 2026-11-11 | Separar contacto general de agendamiento en ruta dedicada `/agendar` | Mayor claridad de UX, evita sobrecargar la landing y replica el flujo real de portales clínicos modernos | Formulario largo incrustado en el pie de página |
| 2026-11-11 | Impresión aislada con `@media print` y QR vectorial SVG | El comprobante imprime únicamente la ficha clínica oficial sin headers ni footers y sin dependencias externas pesadas | Captura completa del sitio o librerías pesadas de PDF |
| 2026-11-11 | Sincronización y bloqueo estricto de especie según el servicio | En Peluquería Canina solo permite Perro y en Felina solo Gato; evita reservas absurdas como conejos en peluquería canina | Permitir que el usuario elija cualquier especie |
| 2026-11-11 | Filtrar profesionales por especialidad en vez de bloquearlos | Experiencia limpia y enfocada: en Peluquería solo aparece el peluquero, en Cirugía solo la cirujana, etc. | Mostrar los 4 médicos con 3 deshabilitados |
| 2026-11-11 | Bloqueo absoluto de horas en domingos sin auto-reubicar | Si se elige domingo, se mantiene la fecha pero se ocultan las horas y se bloquea el avance con aviso de urgencias | Auto-reubicar al lunes más próximo |
| 2026-11-11 | Modal de abandono de reserva contextual en `/agendar` | Solo advierte si el usuario ya avanzó en la reserva y cliquea la Navbar para salir; no interrumpe en la landing | Modal invasivo al entrar o en la landing |
| 2026-11-11 | Script anti-FOUC síncrono y variante Tailwind v4 `.dark` | Evita parpadeo de pantalla blanca y sincroniza preferencia de OS con `localStorage` | Clases de tema en cliente asíncrono |
| 2026-11-12 | Eliminar banner redundante en Contacto y añadir Mapa Interactivo | Mayor utilidad para ubicar la clínica en Providencia y menor saturación de CTAs repetitivos | Mantener banner verde redundante |
| 2026-11-12 | Unificar fondo superior del Hero a `dark:bg-slate-950` | Elimina la franja horizontal azulada en los laterales de la Navbar flotante en modo nocturno | Forzar bordes o fondos artificiales al header |
| 2026-11-11 | Marcado estructurado Schema.org tipo `VeterinaryCare` | Habilita Google Rich Results para dirección, teléfono, catálogo de especialidades y atención 24/7 | Sin datos estructurados |

## 3. Registro de cambios (más reciente arriba)

_Una entrada por cada push o cierre de tarea._

### 2026-12-03 · `docs/stack-diagram` · diagrama de arquitectura del stack en `README.md`
- **Qué:** Se generó el diagrama de arquitectura del stack (`stack-diagram`) en variantes claro y oscuro (`docs/stack-diagram.png` y `docs/stack-diagram-dark.png`) con logos oficiales (Astro 5, Tailwind CSS v4, JavaScript, OpenStreetMap, Cloudflare Pages, GitHub y GitHub Actions) y se integró en `README.md` con `<picture>`.
- **Archivos clave:** `README.md`, `docs/stack-diagram.png`, `docs/stack-diagram-dark.png`, `docs/HISTORIAL.md`
- **Agente(s):** orquestador, docs-seo
- **Notas:** Validado con `npm run lint`, `npm run format:check` y `npm run build`.

### 2026-11-12 · `phase/05-launch` · auditoria y hardening tecnico v1.0.1
- **Qué:** Implementación de las 5 tareas de pulido técnico post-auditoría: (1) cabeceras HTTP de seguridad para Cloudflare Pages en `public/_headers`, (2) dominio real `https://huellitas-vet.pages.dev` en `astro.config.mjs`, `Layout.astro` (canonical, Schema.org JSON-LD), `robots.txt` e incorporación de `public/og-image.jpg` con URL absoluta, (3) cálculo dinámico de la fecha actual y los próximos 5 días hábiles en `/agendar` saltando domingos y sincronizando min/value, (4) corrección de anclajes relativos en `Footer.astro` a `/#...` y exclusión de enlaces `target="_blank"` o descargas en el modal de salida de `BookingModal.astro`, (5) unificación de consistencia del horario dominical en `Schedule.astro` (domingos exclusivo urgencias 24/7).
- **Archivos clave:** `public/_headers`, `public/og-image.jpg`, `public/robots.txt`, `astro.config.mjs`, `src/layouts/Layout.astro`, `src/pages/agendar.astro`, `src/components/Footer.astro`, `src/components/BookingModal.astro`, `src/components/Schedule.astro`, `docs/HISTORIAL.md`
- **Agente(s):** orquestador, seguridad, desarrollo, qa, docs-seo

### 2026-11-12 · `phase/05-launch` · ajustes visuales de navbar, hero y mapa de contacto
- **Qué:** Unificación del fondo nocturno en `Hero.astro` (`dark:bg-slate-950`) para eliminar la franja azul horizontal en los laterales de la Navbar flotante. En `Contact.astro`, remoción del banner redundante de agendamiento y creación de tarjeta dedicada con mapa interactivo de Providencia (OpenStreetMap), badges de llegada (Metro Los Leones, Estacionamiento) y enlaces directos de navegación con Google Maps y Waze.
- **Archivos clave:** `src/components/Hero.astro`, `src/components/Contact.astro`, `src/components/Navbar.astro`, `docs/HISTORIAL.md`
- **Agente(s):** orquestador, ux-ui, desarrollo, qa, docs-seo
- **Notas:** Se cumplió con las directrices de costo cero, accesibilidad iframe y estética moderna.

### 2026-11-11 · `phase/05-launch` · modo nocturno, seo técnico y lanzamiento (fase 5)
- **Qué:** Implementación integral de Modo Nocturno (Dark Mode) con toggle accesible Sol/Luna en Navbar (versiones desktop y móvil), persistencia en `localStorage`, script inline anti-FOUC en `<head>`, directiva `@custom-variant dark` en Tailwind CSS v4 y adaptación visual exhaustiva en todas las secciones de la landing y en el portal `/agendar`. Incorporación de SEO técnico completo (Open Graph, Twitter Cards, `canonical` URL, `theme-color` dual para móviles), marcado estructurado Schema.org JSON-LD de tipo `VeterinaryCare`, `public/robots.txt` y auditoría de calidad con 0 errores de ESLint y 0 vulnerabilidades.
- **Archivos clave:** `src/styles/global.css`, `src/layouts/Layout.astro`, `src/components/Navbar.astro`, `src/components/Hero.astro`, `src/components/Services.astro`, `src/components/Team.astro`, `src/components/Testimonials.astro`, `src/components/Schedule.astro`, `src/components/Faq.astro`, `src/components/Contact.astro`, `src/components/Footer.astro`, `src/components/BookingModal.astro`, `src/pages/agendar.astro`, `public/robots.txt`, `docs/HISTORIAL.md`
- **Agente(s):** orquestador, ux-ui, desarrollo, seguridad, qa, docs-seo
- **Notas:** `npm run build` genera 100% estático en 800ms con optimización de imágenes WebP; ESLint y Prettier limpios.

### 2026-11-11 · `phase/04-contact` · modal de confirmación de salida contextual en agendar
- **Qué:** Reubicación y enfoque del modal: navegación directa en la landing page principal (`/`) al pulsar "Agendar Cita", y activación contextual del modal de advertencia únicamente cuando el tutor está en `/agendar` con un servicio y paso en curso e intenta salir hacia otra sección de la web (`/#servicios`, `/#nosotros`, `/`, etc.), previniendo la pérdida accidental de su hora médica.
- **Archivos clave:** `src/components/BookingModal.astro`, `docs/HISTORIAL.md`
- **Agente(s):** orquestador, ux-ui, desarrollo, qa, docs-seo
- **Notas:** Validado localmente con Prettier, ESLint y compilación de producción.

### 2026-11-11 · `phase/04-contact` · modal de confirmación y bloqueo estricto de horas en domingos
- **Qué:** Creación del componente `BookingModal.astro` para confirmar el ingreso al portal de agendamiento clínico al hacer clic en cualquier botón o llamada a la acción; y actualización de la regla dominical en `/agendar` manteniendo la fecha seleccionada por el usuario pero ocultando todos los horarios y bloqueando rotundamente el botón de continuar con aviso de urgencias 24/7.
- **Archivos clave:** `src/components/BookingModal.astro`, `src/layouts/Layout.astro`, `src/pages/agendar.astro`, `docs/HISTORIAL.md`
- **Agente(s):** orquestador, ux-ui, desarrollo, qa, docs-seo
- **Notas:** Validado en navegador local, sin TypeScript, 100% JavaScript nativo y accesible WCAG.

### 2026-11-11 · `phase/04-contact` · filtrado de especialistas, rechazo de domingos y bloqueo estricto de especie
- **Qué:** Filtrado reactivo de profesionales en Paso 2 según la especialidad seleccionada (Peluquería Canina muestra únicamente a Rodrigo Lagos; Medicina Felina únicamente a Dr. Carlos; Cirugía a Dra. Valentina; etc.); bloqueo estricto del selector de especie (inmutable en servicios exclusivos de perro o gato con candado e indicador visual); y detección y sanitización automática de domingos en el calendario trasladando la cita al lunes hábil más próximo con alerta de guardia.
- **Archivos clave:** `src/pages/agendar.astro`, `docs/HISTORIAL.md`
- **Agente(s):** orquestador, ux-ui, desarrollo, qa, docs-seo
- **Notas:** Validado con 0 errores de compilación (`npm run build`), ESLint y Prettier.

### 2026-11-11 · `phase/04-contact` · refinamiento ux/ui y validaciones avanzadas de agendamiento
- **Qué:** Navbar adaptada con rutas absolutas para funcionar desde cualquier subpágina; sincronización de especie en paso 3 según especialidad seleccionada; selector de fecha con bloqueo estricto de días pasados y domingos; validación obligatoria de hora y profesional antes de avanzar; código QR vectorial interactivo e impresión con `@media print` focalizada exclusivamente en la ficha del comprobante.
- **Archivos clave:** `src/pages/agendar.astro`, `src/components/Navbar.astro`, `src/components/Contact.astro`, `docs/HISTORIAL.md`
- **Agente(s):** orquestador, ux-ui, desarrollo, qa, docs-seo
- **Notas:** Se resolvió cada punto del feedback del usuario manteniendo cero dependencias externas y JS nativo reactivo.

### 2026-11-11 · `phase/04-contact` · fase 4 completada y rediseñada
- **Qué:** Desacoplamiento de contacto y agendamiento: `Contact.astro` para atención y canales directos en inicio, creación de ruta dedicada `/agendar` con Stepper moderno de 4 pasos (Especialidad, Médico con horarios, Identificación y Comprobante) y actualización de enlaces CTA.
- **Archivos clave:** `src/components/Contact.astro`, `src/pages/agendar.astro`, `src/components/Navbar.astro`, `src/components/Hero.astro`, `src/components/Services.astro`, `src/components/Schedule.astro`, `src/components/Footer.astro`, `docs/PLAN.md`, `docs/HISTORIAL.md`
- **Agente(s):** orquestador, ux-ui, desarrollo, seguridad, qa, docs-seo
- **Notas:** Se reemplazó el formulario clásico monolítico por un portal interactivo fluido en JavaScript nativo.

### 2026-11-11 · `phase/03-sections` · fase 3 completada
- **Qué:** Implementación completa de componentes modulares para todas las secciones: Hero, Services, Team con fotos optimizadas, Testimonials con carrusel interactivo de 6 tutores, Schedule con diseño asimétrico y Faq.
- **Archivos clave:** `src/components/*.astro`, `src/assets/team/*`, `src/assets/testimonials/*`, `src/pages/index.astro`
- **Agente(s):** orquestador, desarrollo, ux-ui, qa, docs-seo
- **Notas:** Se incorporaron fotos reales optimizadas con `astro:assets` a WebP ligero (< 7kB) y carrusel accesible con scroll-snap.

### 2026-11-11 · `phase/02-layout` · fase 2 completada
- **Qué:** Implementación del sistema de diseño base, Navbar sticky responsive con menú móvil nativo, Footer clínico con horarios y contacto, skip-link de accesibilidad e integración en Layout.
- **Archivos clave:** `src/styles/global.css`, `src/components/Navbar.astro`, `src/components/Footer.astro`, `src/layouts/Layout.astro`
- **Agente(s):** orquestador, ux-ui, desarrollo, qa, docs-seo
- **Notas:** Verificado en servidor de desarrollo local y listo para inspección visual del usuario.

### 2026-11-11 · `phase/01-setup` · fase 1 completada
- **Qué:** Inicialización de proyecto Astro 5+, Tailwind CSS v4 (@tailwindcss/vite), ESLint v9, Prettier con plugins de Astro y Tailwind, scripts de calidad y estructura de carpetas.
- **Archivos clave:** `package.json`, `astro.config.mjs`, `eslint.config.mjs`, `.prettierrc.mjs`, `.prettierignore`, `src/styles/global.css`, `src/layouts/Layout.astro`, `src/pages/index.astro`, `README.md`
- **Agente(s):** orquestador, desarrollo, qa, docs-seo
- **Notas:** Todos los chequeos de calidad (`lint`, `format:check`, `build`, `test`, `audit`) pasan al 100% con 0 vulnerabilidades.

<!-- Copiar el bloque anterior para cada nueva entrada, encima de las existentes. -->

## 4. Mapa del código

_Dónde está cada cosa. Se actualiza solo cuando cambia la estructura._

| Ruta | Qué contiene |
|------|--------------|
| `src/pages/` | Rutas del sitio: `index.astro` (landing principal) y `agendar.astro` (portal de reserva de horas) |
| `src/components/` | Componentes (`Navbar`, `Footer`, `Hero`, `Services`, `Team`, `Testimonials`, `Schedule`, `Faq`, `Contact`) |
| `src/layouts/` | Layouts base (`Layout.astro`) |
| `src/assets/` | Imágenes descargadas localmente y optimizadas con `astro:assets` |
| `src/styles/` | Estilos globales y Tailwind CSS v4 (`global.css`) |
| `src/content.config.js` | Configuración de Content Collections (Astro 5+) |
| `src/content/` | Datos y contenido de las colecciones |
| `public/` | Archivos públicos estáticos (`favicon.svg`) |
| `.agents/skills/` | Skills de especialistas para Gemini |
| `docs/PLAN.md` | Plan general y checklist de fases |
| `docs/HISTORIAL.md` | Memoria del proyecto para la IA |
| `AGENTS.md` | Instrucciones del orquestador |
