# 📋 Visión General de Requisitos Funcionales

> Esta sección define el "qué" hace el sistema. Desglosa las capacidades de TempooHub en módulos funcionales diseñados para cubrir el ciclo de vida completo del contenido: desde la ideación hasta la publicación y el análisis.

## 🎯 Estrategia Modular

La arquitectura funcional de TempooHub sigue el principio de **"Write Once, Adapt Everywhere"** (Escribe una vez, adapta en todas partes).

Para lograr esto sin crear un monolito inmanejable, el sistema se divide en módulos independientes pero interconectados. Esto nos permite:
* **Desacoplar el Core:** El CMS del blog funciona independientemente de si la API de Twitter está caída.
* **Desarrollo por Fases:** Podemos priorizar el MVP (los primeros tres módulos) y luego añadir capas de complejidad (IA, Calendario, Webhooks).
* **Mantenimiento Escalable:** Es más fácil actualizar la lógica de adaptación de LinkedIn sin romper el editor de Markdown.

---

## 📦 Índice de Módulos

A continuación se detallan los requisitos específicos de cada componente del sistema, organizados por su fase de implementación.

### 🔹 Fase 1: Core MVP (Cimientos)
Estos módulos constituyen la funcionalidad mínima viable para que TempooHub sea útil desde el primer día.

#### [Módulo 1: Gestor de Posts del Blog](Modulo-Gestor-Posts)
**El motor de contenidos.** Define el editor MDX, la gestión de metadatos SEO, el sistema de taxonomía (categorías/tags) y el control de estado (Borrador/Publicado) para los artículos principales.

#### [Módulo 2: Gestor de Redes Sociales (El Distribuidor)](Modulo-Gestor-Redes-Sociales)
**La capa de adaptación.** Especifica cómo se conectan las cuentas sociales (OAuth) y, lo más importante, cómo funciona la interfaz de "Adaptador Social" para transformar un post largo en hilos de Twitter o publicaciones profesionales de LinkedIn sin copiar y pegar manualmente.

#### [Módulo 3: Métricas Básicas (Analytics)](Modulo-Metricas-Basicas)
**El cierre del ciclo.** Define la agregación de datos de tráfico web y engagement social (likes/shares) para ofrecer una visión unificada del rendimiento del contenido directamente en el dashboard.

---

### 🔸 Fase 2: Multiplicadores de Productividad
Estos módulos añaden capas de automatización e inteligencia para optimizar el flujo de trabajo una vez que el core está estable.

#### [Módulo 4: Integraciones Técnicas - Webhooks de Despliegue](Modulo-Integraciones-Tecnicas)
**El puente con la web pública.** Esencial para arquitecturas SSG (como Astro o Next.js). Define cómo el CMS dispara automáticamente la reconstrucción del sitio estático en plataformas como Vercel o Netlify cuando se publica contenido.

#### [Módulo 5: Asistencia Creativa con IA](Modulo-Asistencia-Creativa-IA)
**Reducción de fricción.** Especifica la integración con LLMs (como GPT-4) para asistir en tareas creativas bloqueantes, como la generación de variantes de títulos SEO o "hooks" (ganchos) iniciales para redes sociales.

#### [Módulo 6: Organización y Flujo - Calendario Visual Unificado](Modulo-Organizacion-Flujo)
**Visión estratégica.** Define una interfaz visual tipo calendario que combina las fechas de publicación del blog con la programación de redes sociales, permitiendo una planificación de contenidos a vista de pájaro y reprogramación "drag & drop".

---
> *Nota: Haz clic en el título de cada módulo para acceder al desglose detallado de sus requisitos funcionales (RF).*