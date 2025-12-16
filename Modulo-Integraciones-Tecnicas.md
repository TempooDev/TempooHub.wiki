# Módulo 4: Integraciones Técnicas ‐ Webhooks de Despliegue
Este módulo es crítico si tu web pública usa tecnología SSG (Static Site Generation) como Astro, Next.js (app router static) o Jekyll, alojada en plataformas como Vercel, Netlify o Cloudflare Pages. Conecta el "Guardar" de tu CMS con el "Publicar" de tu web real.

Objetivo: Automatizar o facilitar la reconstrucción (rebuild) del sitio web estático cuando hay cambios en el contenido.

##### RF-HOOK-01: Configuración de URL del Webhook.

El sistema debe tener una sección en "Ajustes" donde el usuario pueda pegar una URL segura proporcionada por su proveedor de hosting (ej: https://api.vercel.com/v1/integrations/deploy/xyz...).

Esta URL debe guardarse de forma cifrada o protegida en la base de datos.

##### RF-HOOK-02: Disparador Automático por Estado "Published".

Cuando un usuario cambia el estado de un Post o Proyecto de "Draft" a "Published" y guarda los cambios, el sistema debe, automáticamente y en segundo plano, realizar una petición POST a la URL del webhook configurada.

##### RF-HOOK-03: Disparador Manual.

Debe existir un botón prominente en el Dashboard principal o en la barra de navegación superior (ej: icono de "nube con flecha" o texto "Desplegar Web").

Al pulsarlo, se debe forzar la petición POST al webhook, independientemente de si ha habido cambios recientes o no.

##### RF-HOOK-04: Feedback Visual de Ejecución ("Toast").

Tras disparar el webhook (manual o automáticamente), la interfaz debe mostrar una notificación no intrusiva (tipo "toast" en una esquina).

Estados: "Iniciando despliegue...", "Despliegue solicitado con éxito" (si la API devuelve 200 OK), o "Error al solicitar despliegue" (si falla).