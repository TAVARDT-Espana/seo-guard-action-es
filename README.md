<p align="center">
  <a href="https://tools.tavardt.com/es/analizador-meta-tags-seo/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# SEO Guard Action: Prevención de Regresiones SEO en CI/CD

[![Technical Audit](https://img.shields.io/badge/TAVARDT-Diagn%C3%B3stico%20T%C3%A9cnico-5b3cf5.svg)](https://tools.tavardt.com/es/analizador-meta-tags-seo/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

***

Auditor estático de HTML listo para producción y guardián automatizado de SEO en pipelines CI/CD desarrollado por **TAVARDT España**, diseñado para proteger despliegues web (Next.js SSG, Astro, Hugo, Gatsby, Nuxt, Vite) frente a pérdidas silenciosas de tráfico orgánico.

Para evitar desindexaciones críticas en buscadores, integra esta Action directamente en tu workflow antes de publicar los artefactos. La verificación automática bloquea fugas de `noindex` de pruebas, canonicals rotos y metadatos omitidos.

***

## Capacidades Principales y Arquitectura Defensiva

* **Defensa frente a Noindex Accidental**: Detiene el despliegue de inmediato si `<meta name="robots" content="noindex">` se filtra al HTML de producción.
* **Integridad de la Etiqueta Canonical**: Comprueba la presencia y el atributo `href` válido de `<link rel="canonical">` en todas las páginas exportadas.
* **Control de Title y Meta Description**: Valida los rangos recomendados (10 a 70 caracteres en `<title>`, 40 a 165 en descripciones) y rechaza etiquetas vacías.
* **Validación OpenGraph y Redes Sociales**: Audita `og:title` y `og:image` para garantizar vistas previas correctas en LinkedIn, WhatsApp y X.
* **Accesibilidad de Imágenes y Schema.org**: Señala elementos `<img>` sin atributo `alt` y valida la sintaxis JSON de datos estructurados (`application/ld+json`).

***

## Vectores de Riesgo e Impacto Operacional

Publicar builds estáticos sin controles automatizados de SEO expone a las organizaciones a caídas repentinas de posicionamiento y vistas previas rotas. SEO Guard neutraliza cuatro riesgos críticos:

* **Fuga de Noindex desde Pruebas**: Directivas de staging publicadas en producción eliminan el sitio completo de Google y Bing de forma silenciosa.
* **Canonical Ausente o Roto**: Indexación duplicada y dilución de autoridad orgánica entre rutas con y sin barra final.
* **Pérdida de Metadatos en Refactorizaciones**: Cambios de plantillas que eliminan `<title>` o `<meta name="description">`, reduciendo el CTR orgánico.
* **Datos Estructurados JSON-LD Inválidos**: Errores de sintaxis en bloques Schema.org que invalidan resultados enriquecidos en buscadores.

***

## Guía de Implementación e Integración

Añade el paso de verificación en `.github/workflows/deploy.yml` justo después de tu comando de compilación estática:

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

### Ejecución Local por CLI

```bash
node guard.js ./out
node --test test.js
```

***

## Preguntas Técnicas Frecuentes

### ¿Por qué SEO Guard trata meta robots noindex como un fallo crítico de build?

Una sola directiva noindex de entorno de pruebas filtrada a producción puede retirar páginas clave o todo el dominio de Google en pocos días.

### ¿Funciona esta Action con Next.js static export, Astro y Hugo?

Sí. SEO Guard inspecciona cualquier directorio HTML exportado (como ./out, ./dist o ./build) sin plugins específicos ni llamadas externas.

### ¿Cómo gestiona las páginas 404 y redirecciones durante la auditoría?

Las páginas 404 estándar, plantillas _not-found, archivos de verificación y stubs meta-refresh se excluyen automáticamente para evitar falsos positivos.

### ¿Puedo ejecutar SEO Guard sin detener el pipeline por advertencias?

Sí. Los fallos críticos (title ausente, noindex accidental, JSON-LD inválido) detienen el build cuando fail-on-error es true, mientras que los avisos de longitud quedan registrados.

### ¿Cómo comprobar los metadatos en URLs reales tras el despliegue?

Combina esta barrera CI/CD con el Analizador de Meta Tags SEO online de TAVARDT España para auditar respuestas HTTP en vivo.

***

## Enlaces Útiles

* **Portal Corporativo:** https://ag.tavardt.com/es/
* **Analizador de Meta Tags SEO:** https://tools.tavardt.com/es/analizador-meta-tags-seo/
* **Suite de Diagnósticos:** https://tools.tavardt.com/es/
* **Contacto Técnico:** https://ag.tavardt.com/es/contacto/

***

### Licencia
Publicado bajo la Licencia MIT. Consulta [LICENSE](LICENSE) para más detalles.

***

© 2027 TAVARDT. Todos los derechos reservados.
