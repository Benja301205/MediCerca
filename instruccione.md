Construí una aplicación web completa de telemedicina llamada MEDICERCA para América Latina. 
Es un MVP funcional de una sola página (SPA) en español rioplatense. A continuación el 
detalle completo de funcionalidades:

---

## IDENTIDAD VISUAL
- Nombre: MEDICERCA (MEDI en cyan #0891B2, CERCA en azul oscuro #1a3a5c)
- Logo: cuadrado redondeado cyan con "M" blanca
- Paleta: cyan principal #0891B2, hover #0e7490, fondo claro e0f7f4, texto oscuro #1a3a5c
- Tipografía limpia, sans-serif, estilo sistema de salud moderno y confiable
- Modo claro/oscuro compatible (usar variables CSS --color-background-primary, 
  --color-text-primary, --color-border-tertiary, etc.)

---

## NAVEGACIÓN
Barra superior fija con:
- Logo clickeable → Home
- Links: Inicio | Especialistas | Triage IA | Dashboard
- Link activo resaltado en cyan con fondo suave
- Estado NO autenticado: botones "Iniciar sesión" y "Registrarse"
- Estado autenticado: avatar con iniciales, saludo "Hola, {nombre}", botón "Salir"
- Avatar clickeable → navega al Perfil

---

## VISTAS (SPA, una activa a la vez)

### 1. HOME
- Badge: "Telemedicina inteligente para toda América Latina"
- Headline: "Atención médica de calidad, estés donde estés."
- Subtítulo con mención a IA médica y 20 países LATAM
- CTA primario: "Nueva consulta" (requiere auth → redirect login)
- CTA secundario: "Hacer triage IA"
- Barra de estadísticas: +500K Pacientes | 12.400 Médicos | <10 min Espera | 4.8★ | 20 países
- Sección "¿Cómo funciona?" con 4 pasos en cards:
  1. Hacés el triage IA
  2. Elegís especialista
  3. Consulta médica (video/chat/voz)
  4. Historial automático con receta IA
- Sección de países disponibles: tags de los 20 países LATAM

### 2. REGISTRO (4 pasos con barra de progreso)
Paso 1 — Datos personales:
- Nombre, Apellido, Fecha de nacimiento, Sexo biológico (select)
- Validación: todos los campos requeridos
- Link "¿Ya tenés cuenta? Iniciá sesión"

Paso 2 — Ubicación y cobertura:
- País (select dinámico con 20 países LATAM)
- Ciudad (input texto)
- Cobertura/seguro médico (select dinámico según país seleccionado)
  - AR: OSDE, Swiss Medical, Galeno, IOMA, PAMI, Medifé, Accord Salud, Particular
  - BR: SUS, Bradesco Saúde, Amil, SulAmérica, Hapvida, Unimed, Particular
  - MX: IMSS, ISSSTE, INSABI, AXA Salud, BUPA México, Particular
  - (y así para los 20 países con sus seguros locales reales)
- Número de afiliado (opcional, aparece si hay país seleccionado)

Paso 3 — Información de salud (opcional):
- Grupo sanguíneo (A+/A-/B+/B-/AB+/AB-/O+/O-)
- Altura en cm
- Alergias conocidas (texto libre)
- Condiciones crónicas (texto libre)
- Medicación actual (texto libre)

Paso 4 — Credenciales:
- Email, Contraseña (mín. 8 caracteres), Confirmar contraseña
- Checkbox términos y política de privacidad
- Validaciones: campos completos, contraseñas iguales, términos aceptados

### 3. LOGIN
- Email y contraseña
- Mensaje de error inline
- Botón "Entrar como Ana (demo)" → login rápido con usuario demo preconfigurado
- Link "¿No tenés cuenta? Registrate gratis"
- Demo user: Ana García, Buenos Aires AR, OSDE, A+, alergia penicilina

### 4. PERFIL
- Avatar con iniciales en círculo cyan
- Nombre completo, email, badge "Plan Gratis"
- Grid info: País | Ciudad | Cobertura | Grupo sanguíneo
- Historial clínico: Alergias | Condiciones | Medicación
- Botones: "Nueva consulta" | "Ver historial"

### 5. ESPECIALISTAS
- Filtros por especialidad (pills): Todos | Clínica médica | Pediatría | Cardiología | 
  Dermatología | Psicología
- Grid de cards de médicos con:
  - Avatar con iniciales y color único por especialidad
  - Nombre, especialidad, rating con estrellas y cantidad de reseñas
  - Badge disponibilidad: "Disponible" (verde) o "Ocupado" (amarillo)
  - Botón "Consultar ahora" (activo si disponible) o "No disponible" (gris)
- 6 médicos demo:
  - Dra. María González — Clínica médica — 4.9★ — Disponible
  - Dr. Carlos Méndez — Cardiología — 4.8★ — Disponible
  - Dra. Sofía Ramírez — Pediatría — 4.9★ — Disponible
  - Dr. Andrés López — Dermatología — 4.7★ — Ocupado
  - Dra. Valentina Cruz — Psicología — 4.9★ — Disponible
  - Dr. Martín Ríos — Clínica médica — 4.8★ — Disponible

### 6. TRIAGE IA (3 pasos + resultado, con stepper visual)

Paso 1 — Síntomas:
- Botones toggle de síntomas predefinidos (selección múltiple):
  Dolor de cabeza | Fiebre | Tos | Dolor de pecho | Dificultad para respirar |
  Náuseas/vómitos | Dolor abdominal | Mareos | Erupciones en la piel |
  Dolor de garganta | Pérdida de conciencia
- Textarea libre: "O describí lo que sentís..."
- Validación: al menos un síntoma seleccionado o texto escrito

Paso 2 — Duración:
- Radio buttons: <24 horas | 1-3 días | >1 semana | Crónico/recurrente

Paso 3 — Intensidad:
- Escala 1-5 con botones circulares toggle
- Label descriptivo: Muy leve | Leve | Moderado | Intenso | Muy intenso

Resultado (con animación de "procesando" 1.8s):
- Score de urgencia 1-5 con color semafórico:
  1=verde #16a34a (No urgente)
  2=lima #65a30d (Baja urgencia)
  3=amarillo #ca8a04 (Urgencia moderada)
  4=naranja #ea580c (Urgencia alta)
  5=rojo #dc2626 (Urgencia crítica)
- Barra de progreso visual del score
- Especialista sugerido según síntoma principal:
  Dolor de pecho→Cardiología | Dificultad respirar→Neumonología |
  Pérdida consciencia→Neurología | Erupciones→Dermatología |
  Dolor abdominal/náuseas→Gastroenterología | Mareos/Dolor cabeza→Neurología |
  Resto→Clínica médica
- Síntomas con urgencia inherente (dolor pecho, dificultad respirar, pérdida consciencia) 
  elevan score a mínimo 4
- Si <24h e intensidad ≥3, score sube 1 punto (máximo 5)
- Evaluación en texto según score
- Disclaimer médico obligatorio
- CTA: "Buscar especialista" | "Nuevo triage"

### 7. RESERVA DE CONSULTA
- Card del médico seleccionado (avatar, nombre, especialidad, rating)
- Selector tipo de consulta: Video | Chat | Voz (toggle pills)
- Textarea motivo de consulta
- Botón "Iniciar consulta"

### 8. EN CONSULTA (vista sala de espera/consulta)
- Header: "Consulta en curso" + timer rojo mm:ss en tiempo real
- Panel oscuro (#1a1a2e) con avatar del médico y nombre
- Controles: micrófono, video, colgar (rojo, cierra consulta)
- Chat en tiempo real:
  - Mensaje inicial automático del médico: "Hola {nombre}, soy {médico}. ¿Cómo puedo 
    ayudarte hoy?"
  - Input + botón enviar (también Enter)
  - Respuestas automáticas del médico (random de 5 respuestas predefinidas, delay 900ms)
- Al colgar → guarda consulta en historial → navega a historial

### 9. HISTORIAL CLÍNICO
- Lista de consultas pasadas (guardadas en ßsesión)
- Cada entrada: especialidad, fecha, médico, duración, tipo de consulta
- Badges: "Resumen IA generado" + "Finalizada"
- Si no hay consultas: mensaje vacío + CTA "Hacer mi primera consulta"

### 10. DASHBOARD (solo accesible navegando directo, no requiere auth)
4 tabs: Resumen | Consultas | Médicos | Triage IA

Tab Resumen (métricas en tiempo real simuladas):
- Métricas: Consultas hoy (847, incrementa +1/2 cada 4s) | Médicos activos 142/189 |
  Espera prom. 6.2min | NPS 72 | Urgencias altas 23
- Reloj en tiempo real
- Gráfico de barras de consultas por hora (24 horas, barra actual resaltada)
- Distribución de urgencias (barras horizontales con %)
- Tabla de consultas activas: Paciente | Especialidad | Canal (badge) | Urgencia (badge color)

Tab Consultas:
- Métricas: Finalizadas 784 | En curso 63 | Canceladas 28 | Duración prom 14min
- Barras de canal: Video 68% | Chat 22% | Voz 10%
- Barras de especialidades top 5

Tab Médicos:
- Métricas: Certificados 12.400 | Online ahora 142 | Rating prom 4.7 | Nuevos/mes +318
- Tabla top médicos del día: Médico | Especialidad | País | Consultas | Estado (badge)

Tab Triage IA:
- Métricas: Triages hoy 1.203 | Precisión 94.2% | Tiempo prom 1.8s | Versión v2.4.1
- Distribución completa de scores con conteo absoluto
- Alertas del modelo (confianza <70%) con tabla de casos

---

## LÓGICA DE NEGOCIO

- Estado de usuario en memoria (var user = null)
- Rutas protegidas (perfil, historial, especialistas) redirigen a login si no hay sesión
- Login con cualquier email+contraseña válidos crea sesión como "Ana García" (demo)
- Registro completo crea usuario con los datos ingresados
- Historial de consultas persiste en objeto user durante la sesión
- Dashboard accesible sin auth (vista admin/analítica)

---

## REQUISITOS TÉCNICOS

- Single HTML file (sin dependencias externas, sin frameworks)
- CSS inline o en <style> tag — sistema de variables CSS para theming
- JavaScript vanilla en <script> tag al final
- Responsive: funciona en móvil y desktop
- Sin requests HTTP reales — todo simulado con datos en memoria
- Animaciones suaves con CSS transitions
- No usar emojis en la UI — iconos SVG inline donde sea necesario