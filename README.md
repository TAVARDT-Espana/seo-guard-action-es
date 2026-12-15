# TAVARDT España SEO Guard Action: Prevención de Regresiones SEO en CI/CD

[![TAVARDT](https://img.shields.io/badge/TAVARDT-Diagn%C3%B3stico%20T%C3%A9cnico-5b3cf5.svg)](https://tools.tavardt.com/es/meta-tags/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

***

Auditor estático de HTML y sistema automatizado de prevención de regresiones SEO en pipelines CI/CD desarrollado por **TAVARDT España**, diseñado para proteger despliegues en producción (Next.js SSG, Astro, Hugo, Gatsby, Nuxt, Vite) frente a pérdidas silenciosas de tráfico orgánico.

En flujos de despliegue continuo, etiquetas `noindex` de entorno de pruebas, canonicals rotos o meta descripciones omitidas llegan con frecuencia a producción sin previo aviso. SEO Guard inspecciona cada archivo HTML exportado antes del lanzamiento y detiene el build ante regresiones críticas.

***

## Capacidades Principales y Controles de Auditoría

* **Defensa frente a Noindex Accidental**: Detiene el despliegue de inmediato si `<meta name="robots" content="noindex">` se filtra al HTML de producción.
* **Integridad de la Etiqueta Canonical**: Comprueba la presencia y validez del atributo `href` en `<link rel="canonical">`.
* **Control de Title y Meta Description**: Valida los rangos recomendados (10 a 70 caracteres en `<title>`, 40 a 165 en descripciones) y bloquea etiquetas vacías.
* **Validación OpenGraph y Redes Sociales**: Audita `og:title` y `og:image` para asegurar vistas previas correctas en LinkedIn, WhatsApp y X.
* **Accesibilidad de Imágenes y Datos Estructurados**: Señala etiquetas `<img>` sin atributo `alt` y valida la sintaxis JSON de bloques Schema.org (`application/ld+json`).

***

## Guía de Implementación y Uso en CI/CD

### 1. Workflow en GitHub Actions (`.github/workflows/deploy.yml`)

```yaml
name: Production Build & SEO Audit

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run TAVARDT SEO Guard
        uses: TAVARDT-Espana/seo-guard-action-es@v1
        with:
          html-dir: './out'
          fail-on-error: 'true'
```

### 2. Ejecución Local por CLI

```bash
node guard.js ./out
node --test test.js
```

***

[Mantenido por Ingeniería de TAVARDT España.](https://ag.tavardt.com/es/)
