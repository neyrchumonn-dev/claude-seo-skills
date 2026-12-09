---
name: onpage-seo-auditor
description: Audita el SEO on-page de una página web (URL, HTML pegado o archivo) y entrega un informe priorizado con hallazgos y correcciones concretas. Revisa title, meta description, encabezados H1-H6, estructura de URL, enlaces internos y externos, imágenes y atributos alt, canonical, robots, Open Graph, contenido y señales de intención de búsqueda. Úsala siempre que el usuario mencione auditoría SEO, SEO on-page, revisar una página, optimizar title o meta description, mejorar posicionamiento, "por qué no rankea mi página" o pida una revisión de HTML desde la óptica de buscadores, aunque no diga explícitamente "auditoría".
---

# Auditor SEO On-Page

Produce una auditoría SEO on-page accionable de una sola página. El objetivo no es listar todo lo imperfecto, sino decir **qué corregir primero y cómo**.

## Entradas aceptadas

- Una URL (usa `web_fetch` si está disponible)
- HTML pegado o un archivo subido
- Opcional: palabra clave objetivo, país/idioma, tipo de página (blog, producto, servicio, home)

Si falta la palabra clave objetivo, infiérela del contenido y **decláralo como suposición** en el informe. No detengas el trabajo para preguntar.

## Flujo de trabajo

1. **Obtener la página.** Si falla la descarga, dilo y pide el HTML.
2. **Extraer los elementos clave** (title, meta description, canonical, robots, H1-H6, imágenes, enlaces, OG/Twitter, schema detectado, longitud aproximada del contenido).
3. **Evaluar cada área** con la lista de `references/checklist.md` (léela antes de puntuar).
4. **Priorizar** cada hallazgo como Crítico, Importante o Mejora.
5. **Redactar el informe** con el formato de abajo.

## Formato del informe

```
# Auditoría SEO on-page: {URL o nombre de página}
Palabra clave objetivo: {keyword} (dada / inferida)
Puntuación general: {0-100}

## Resumen ejecutivo
3-4 líneas: estado general y las 3 acciones de mayor impacto.

## Hallazgos priorizados
### Críticos
- **{Problema}** — Evidencia: {lo encontrado}. Corrección: {acción concreta, con texto sugerido si aplica}.
### Importantes
...
### Mejoras
...

## Lo que ya está bien
Lista breve (refuerza lo que no hay que tocar).

## Textos propuestos
- Title (≤60 caracteres): ...
- Meta description (≤155 caracteres): ...
- H1: ...

## Plan de acción
Tabla: acción | impacto | esfuerzo | orden.
```

## Reglas de calidad

- **Cita la evidencia.** Cada hallazgo muestra lo que realmente encontraste (el title actual, el número de H1, etc.), nunca afirmaciones genéricas.
- **Entrega el texto listo para pegar** cuando propongas title, meta description o alt.
- **No inventes métricas** (volumen de búsqueda, dificultad, tráfico). Si no tienes datos, no los des.
- **No audites lo que no puedes ver.** Velocidad, backlinks, indexación real y datos de Search Console quedan fuera: indícalo en una línea al final del informe.
- Los límites de longitud de title y description son orientativos (los buscadores truncan por píxeles, no por caracteres). Dilo si un caso está al borde.
- Responde en el idioma del usuario.

## Cómo calcular la puntuación

Parte de 100 y resta: Crítico −10 a −15, Importante −4 a −7, Mejora −1 a −2. Mínimo 0. Explica en una línea qué pesó más.

## Alcance y límites

Esta habilidad cubre **una página**. Para auditar un sitio completo, el Schema JSON-LD, Core Web Vitals o reescritura para conversión, consulta el Paquete completo descrito en el `README.md` del repositorio.
