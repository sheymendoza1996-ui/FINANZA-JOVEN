# FINANZA JOVEN — Infografía Pitch para Inversores

> Educación financiera personalizada, accesible y práctica para jóvenes que nunca aprendieron a manejar su dinero.

---

## Autoría

| Campo | Detalle |
|---|---|
| **Estudiante** | Sheyla Brigeit Barrazueta Mendoza |
| **Correo** | u20223712@utp.edu.pe |
| **Curso** | Infografía — Semana 14 |
| **Metodología** | AIDA+Close |
| **Audiencia** | Inversores |

---

## Descripción del proyecto

**FINANZA JOVEN** es una plataforma digital de asesoría financiera dirigida a jóvenes peruanos de 18 a 30 años. Combina diagnóstico financiero personalizado, presupuesto automático con seguimiento de gastos y asesoría virtual con asesores certificados — todo adaptado al contexto peruano (soles, informalidad, hábitos locales).

### El problema que resuelve

- 72% de jóvenes peruanos sin metas financieras definidas
- 41% endeudados de forma informal
- Solo 28% lleva algún registro de ingresos y gastos

### Mercado

| Segmento | Valor estimado |
|---|---|
| TAM (total Perú 18-29 años) | ~S/ 1,000M anuales |
| SAM (digitalizados + bancarizados) | ~S/ 400M anuales |
| SOM (1% del SAM en 2 años) | ~S/ 4M anuales · ~22,000 usuarios |

---

## Estructura de archivos

```
finanza-joven/
├── finanza-joven-pitch-v2.html   # Infografía principal (entregable)
├── finanza-joven-pitch.html      # Versión 1 (impacto persuasivo)
└── README.md                     # Este archivo
```

---

## Cómo visualizar la infografía

1. Descarga `finanza-joven-pitch-v2.html`
2. Ábrelo en cualquier navegador moderno (Chrome, Firefox, Edge, Safari)
3. Navega con scroll o usando los puntos del panel lateral izquierdo

No requiere servidor, instalación ni dependencias locales. Solo necesita conexión a internet para cargar las fuentes tipográficas (Google Fonts: Fraunces + DM Sans).

### Publicación en línea (opcional)

| Plataforma | Pasos |
|---|---|
| **GitHub Pages** | Sube el `.html` como `index.html` y activa Pages en Settings |
| **Netlify** | Arrastra el archivo a [netlify.com/drop](https://netlify.com/drop) |
| **CodePen** | Pega el contenido en el panel HTML de un nuevo Pen |

---

## Estructura de la infografía (AIDA+Close)

| # | Fase | Peso | Duración | Efecto interactivo |
|---|---|---|---|---|
| 1 | **Hook** | 8% | ~14 seg | All-but-me blur en estadísticas |
| 2 | **Interés** | 17% | ~30 seg | Tarjeta-libro con slide reveal |
| 3 | **Deseo** | 33% | ~60 seg | Flip cards + glow radial |
| 4 | **Acción** | 25% | ~45 seg | Pila de cartas TAM/SAM/SOM barajable |
| 5 | **Cierre** | 17% | ~30 seg | Simulador de ahorro + dissolve automático |
| 6 | **Guion** | — | referencia | Tarjetas con 4 esquinas separadas |

---

## Marco metodológico

- **AIDA+Close** (Lewis, 1898; Strong, 1925) — secuencia persuasiva de 5 fases
- **Reducción de carga cognitiva** (Tufte, 1990; Mayer, 2009) — un mensaje por bloque, reveal progresivo, datos accionables
- **Narrativa espejo** (Duarte, 2010) — el Hook y el Cierre comparten la misma pregunta: *"¿Cuánto gastaste esta semana?"*

---

## Stack tecnológico de la plataforma

| Capa | Tecnología |
|---|---|
| Frontend móvil | React Native (iOS/Android) |
| Frontend web | React.js |
| Backend | Node.js + Express / Python FastAPI |
| Base de datos | PostgreSQL + Redis |
| Infraestructura | AWS / Google Cloud + Docker |
| Videollamadas | Twilio Video / Daily.co |
| Notificaciones | Firebase Cloud Messaging |
| Seguridad | JWT + AES-256 · Ley N.° 29733 (Perú) |
| Analytics | Mixpanel / Amplitude |

---

*Generado con Claude · Infografía Semana 14 · UTP 2026*
