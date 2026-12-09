# Pack A — Auditoría y Optimización Web

Un conjunto de habilidades (skills) para Claude que convierten auditorías web repetitivas en informes claros y accionables: SEO on-page, datos estructurados, rendimiento y conversión.

| | Gratis | Paquete completo |
|---|:---:|:---:|
| Auditoría SEO on-page (`onpage-seo-auditor`) | ✅ | ✅ |
| Generador de Schema JSON-LD | — | ✅ |
| Auditoría de rendimiento y Core Web Vitals | — | ✅ |
| Reescritura de landing pages para conversión | — | ✅ |

---

## Versión gratuita: `onpage-seo-auditor`

Audita el SEO on-page de **una página** y entrega un informe priorizado (Crítico / Importante / Mejora) con textos listos para pegar: title, meta description y H1.

**Qué revisa:** title, meta description, encabezados, URL, contenido e intención de búsqueda, imágenes y alt, enlaces internos y externos, canonical y robots, Open Graph y detección de datos estructurados.

### Instalación

**En Claude (web y apps):**
1. Comprime la carpeta `skills/onpage-seo-auditor` en un `.zip` (la carpeta debe quedar en la raíz del zip).
2. Ve a **Configuración → Capacidades → Habilidades** y sube el archivo. Activa la habilidad.

**En Claude Code:**
```bash
# Para todos tus proyectos
cp -r skills/onpage-seo-auditor ~/.claude/skills/

# Solo para un proyecto
cp -r skills/onpage-seo-auditor /ruta/a/tu/proyecto/.claude/skills/
```

### Cómo usarla

No necesitas invocarla por nombre: Claude la activa cuando detecta una petición de auditoría SEO. Ejemplos:

```text
Audita el SEO on-page de https://ejemplo.com/servicios/diseno-web
Palabra clave objetivo: "diseño web en Piura"
```

```text
Revisa este HTML y dime por qué no posiciona. [pega el HTML]
```

```text
Reescribe el title y la meta description de esta página: https://ejemplo.com/blog/guia-seo
```

**Consejos para mejores resultados**
- Indica la palabra clave objetivo, el país/idioma y el tipo de página.
- Si la URL no se puede leer, pega el HTML.
- Pide un plan de acción ordenado por impacto y esfuerzo.

### Límites

Analiza lo que se ve en el HTML de una página. No mide velocidad real, backlinks, indexación ni datos de Search Console, y no inventa métricas de búsqueda.

---

## Paquete completo

Amplía la auditoría gratuita con tres habilidades adicionales:

### 1. `schema-jsonld-generator`
Genera datos estructurados Schema.org en JSON-LD listos para pegar (Organization, LocalBusiness, Article, Product, FAQPage, HowTo, BreadcrumbList y más), con reglas para marcar solo contenido visible y una lista de datos por completar.

### 2. `core-web-vitals-audit`
Convierte informes de Lighthouse, PageSpeed Insights o CrUX en un plan de optimización priorizado para LCP, INP y CLS, con cambios concretos de código y cómo verificar cada mejora.

### 3. `landing-page-conversion-rewriter`
Diagnostica y reescribe landing pages sección por sección (hero, beneficios, prueba social, objeciones, CTA), con variantes de titular y CTA para pruebas A/B y sin inventar testimonios ni urgencia falsa.

**Obtener el paquete completo:** `[AÑADIR ENLACE DE COMPRA / CONTACTO]`

---

## Estructura del repositorio

```text
.
├── README.md
└── skills/
    └── onpage-seo-auditor/
        ├── SKILL.md
        └── references/
            └── checklist.md
```

## Licencia

`[AÑADIR LICENCIA DE LA VERSIÓN GRATUITA, p. ej. MIT]`
