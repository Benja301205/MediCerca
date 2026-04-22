# MEDICERCA — Guía de desarrollo para Claude Code

## Contexto del proyecto

Aplicación web de telemedicina para América Latina. MVP funcional como **Single Page Application en un único archivo HTML** (sin frameworks, sin dependencias externas, sin requests HTTP reales). Todo el estado vive en memoria durante la sesión. Lenguaje de la UI: español rioplatense.

Ver `instruccione.md` para la especificación completa de vistas, lógica y diseño.

---

## Stack técnico

- **Un solo archivo**: `index.html` con `<style>` y `<script>` inline
- **Vanilla JS**: sin React, Vue, ni ningún framework
- **CSS Variables**: sistema de theming con `--color-*` para modo claro/oscuro
- **Sin íconos externos**: SVG inline únicamente
- **Sin emojis** en la UI
- **Responsive**: mobile-first, funciona en móvil y desktop

---

## Skills a usar (en orden de prioridad)

### 1. Estructura y arquitectura de la SPA
Invocar: `/frontend-developer` y `/senior-frontend`

- Organizar el HTML en secciones `<section id="view-*">` ocultadas con CSS
- Router en JS puro: función `navigate(view)` que muestra/oculta secciones
- Estado global: objeto `AppState = { user: null, consultations: [], triageResult: null }`
- Separar concerns: estado → render → eventos (sin mezclar lógica con DOM)

### 2. JavaScript moderno y patrones de SPA
Invocar: `/javascript-pro` y `/modern-javascript-patterns`

- Usar ES6+ (const/let, arrow functions, template literals, destructuring)
- Módulos lógicos como IIFEs o namespaces en el mismo `<script>`
- Event delegation donde sea posible (evitar listeners en cada card)
- Datos demo hardcodeados como constantes al tope del script

### 3. Sistema de diseño y CSS
Invocar: `/frontend-dev-guidelines` y `/web-design-guidelines`

Variables CSS obligatorias:
```css
:root {
  --color-primary: #0891B2;
  --color-primary-hover: #0e7490;
  --color-primary-bg: #e0f7f4;
  --color-dark: #1a3a5c;
  --color-background-primary: #ffffff;
  --color-text-primary: #1a3a5c;
  --color-border-tertiary: #e2e8f0;
}
```
- Modo oscuro via `[data-theme="dark"]` en el `<html>`
- Animaciones con `transition: all 0.2s ease`
- Grid y Flexbox; sin librerías CSS

### 4. UX y diseño de componentes
Invocar: `/ui-ux-designer`

- Navbar fija con estado activo resaltado en cyan
- Stepper visual para registro (4 pasos) y triage (3 pasos + resultado)
- Cards de médicos con badge de disponibilidad semafórico
- Score de urgencia con color semafórico (verde → rojo)
- Feedback inline para errores de formulario (no alerts nativos del browser)
- Loading state de 1.8s simulado en el resultado de triage (CSS spinner)

### 5. Responsive y mobile
Invocar: `/mobile-developer`

- Navbar colapsa en móvil (hamburger o stack vertical)
- Grid de cards: `auto-fill, minmax(280px, 1fr)`
- Touch targets mínimo 44px
- Inputs con `font-size: 16px` para evitar zoom en iOS

### 6. Accesibilidad
Invocar: `/accessibility-compliance-accessibility-audit`

- `aria-label` en botones sin texto visible (íconos)
- `role="navigation"`, `role="main"`, `role="dialog"` donde corresponde
- Foco visible en todos los elementos interactivos
- Contraste mínimo WCAG AA

### 7. Revisión y simplificación del código
Invocar: `/simplify` al finalizar cada vista

- Eliminar CSS duplicado
- Consolidar handlers similares
- Verificar que no haya `querySelector` innecesarios dentro de loops

### 8. Performance web
Invocar: `/web-performance-optimization` si el archivo supera 200KB

- CSS crítico primero, JS al final del `<body>`
- Evitar reflows innecesarios (leer layout, luego escribir)
- `requestAnimationFrame` para el timer de consulta y métricas del dashboard

---

## Orden de construcción recomendado

1. **Scaffolding base**: HTML boilerplate + variables CSS + router JS + navbar
2. **Vista Home**: estática, hero + stats + pasos + países
3. **Login + Registro** (4 pasos): lógica de auth en memoria
4. **Perfil**: muestra datos del usuario logueado
5. **Especialistas**: filtros + grid de cards
6. **Triage IA**: stepper + lógica de score
7. **Reserva + En Consulta**: chat simulado + timer
8. **Historial clínico**: lectura del estado
9. **Dashboard**: tabs + métricas simuladas + auto-incremento

---

## Convenciones de código

- Funciones con nombres descriptivos en camelCase: `renderSpecialists()`, `navigateTo()`
- IDs de vistas en kebab-case: `view-home`, `view-login`, `view-specialists`
- Constantes de datos en UPPER_SNAKE_CASE: `DEMO_DOCTORS`, `LATAM_COUNTRIES`
- Cero comentarios decorativos — solo comentarios que explican invariantes no obvios
- No usar `innerHTML` con datos de usuario sin sanitizar (aunque sea demo, buena práctica)

---

## Datos demo requeridos

- **Usuario demo**: Ana García | Buenos Aires, AR | OSDE | A+ | Alergia a penicilina
- **6 médicos**: ver spec en `instruccione.md` § ESPECIALISTAS
- **20 países LATAM** con sus coberturas locales (ver spec § Paso 2 de Registro)
- **Dashboard**: métricas hardcodeadas que se auto-incrementan con `setInterval`

---

## Lo que NO hacer

- No usar `alert()`, `confirm()`, `prompt()` — todo feedback es inline en la UI
- No importar ninguna librería externa (ni CDN)
- No crear archivos separados — todo en `index.html`
- No agregar features fuera de la spec sin preguntar
- No usar emojis como íconos — SVG inline únicamente
- No dejar `console.log` en el código final
