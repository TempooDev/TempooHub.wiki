### Módulo 1: Gestor de Posts del Blog (CMS Core)
El objetivo es crear una experiencia de escritura técnica fluida y gestionar el inventario de contenido de tu web.

#### 1.1. Creación y Edición (El Editor)
##### RF-CMS-01: Editor MDX con Vista Dividida.
 El sistema debe proporcionar un editor de texto que soporte sintaxis Markdown (y componentes MDX). Debe tener una vista previa en tiempo real (split-view) que renderice el contenido con estilos similares a la web pública.

##### RF-CMS-02: Gestión de Metadatos SEO. 
Cada post debe tener campos asociados editables para: Título Principal (H1), Slug (URL amigable, autogenerado del título pero editable), Descripción corta (para meta tags) y Fecha de publicación.

##### RF-CMS-03: Carga de Imágenes Drag & Drop. 
El usuario debe poder arrastrar una imagen desde su escritorio directamente al editor de Markdown. El sistema debe subirla a un almacenamiento (ej: S3, Cloudinary o local) e insertar automáticamente la sintaxis Markdown de imagen en el punto del cursor.

##### RF-CMS-04:Guardado de Borradores (Auto-save).
 El sistema debe guardar automáticamente el contenido del editor cada pocos segundos para evitar pérdida de datos. Debe existir un botón explícito de "Guardar".

#### 1.2. Gestión y Organización
##### RF-CMS-05: Control de Estado (Draft/Published). 
Todo post debe tener un estado. "Draft" (no visible en la web pública, pero editable) y "Published" (visible en la web pública). Debe ser un interruptor fácil de cambiar.

##### RF-CMS-06: Taxonomía (Categorías y Tags).
 El usuario debe poder asignar una o varias categorías (de una lista predefinida) y múltiples etiquetas (creadas al vuelo) a cada post.

##### RF-CMS-07: Listado de Contenido. 
El dashboard debe tener una vista de tabla que liste todos los posts, mostrando: Título, Estado, Fecha y acciones rápidas (Editar, Borrar, Ver Previa). Debe permitir filtrar por estado y buscar por título.

### Módulo 2: Gestor de Redes Sociales (El Distribuidor)
El objetivo es tomar un post del blog y adaptarlo a los formatos específicos de cada red sin copiar y pegar manualmente.

#### 2.1. Conexión y Configuración
##### RF-SOC-01:Conexión de Cuentas (OAuth). 
El sistema debe permitir al usuario autenticarse y conectar sus cuentas de X (Twitter) y LinkedIn mediante OAuth para obtener tokens de publicación. Debe mostrar el estado de la conexión (Conectado/Desconectado).

#### 2.2. Adaptación de Contenido (El "Social Adapter")
##### RF-SOC-02: Interfaz de Adaptación desde Fuente.
 El sistema debe ofrecer una vista donde se muestre el contenido del post del blog original (solo lectura) junto a los editores de las redes sociales, para usarlo como referencia.

##### RF-SOC-03: Adaptador de X (Twitter) - Hilos.

Debe permitir crear un "Hilo" compuesto por múltiples tweets.

Cada bloque de tweet debe tener un contador de caracteres (límite 280) que avise visualmente si se excede.

Debe permitir arrastrar imágenes del post original a un tweet específico.

##### RF-SOC-04:Adaptador de LinkedIn - Post Profesional.

Debe ofrecer un editor de texto plano que soporte saltos de línea y emojis.

Debe incluir automáticamente la URL canónica del post del blog al final del texto (configurable).

##### RF-SOC-05: Vista Previa de Publicación.
 El sistema debe generar un mockup visual de cómo se verá el hilo de Twitter o el post de LinkedIn en un dispositivo móvil antes de publicarlo.

#### 2.3. Publicación y Programación
##### RF-SOC-06: Publicación Inmediata.
 Desde el adaptador, debe haber un botón para "Publicar Ahora" que envíe el contenido a la API de la red social correspondiente.

##### RF-SOC-07: Programación de Publicaciones (Scheduling).
 El usuario debe poder seleccionar una fecha y hora futura para que el sistema publique el contenido social automáticamente (requiere un job en backend).

##### RF-SOC-08: Vinculación.
 El sistema debe guardar internamente la relación: "El Tweet ID 123 y el LinkedIn Post ID 456 son derivados del Blog Post ID 789".

### Módulo 3: Métricas Básicas (Analytics)
El objetivo es tener una "foto" rápida del rendimiento sin entrar en la complejidad de un Google Analytics completo.

##### RF-MET-01: Agregación de Visitas Web (Blog).
 El sistema debe integrarse con tu fuente de analítica web (ej: API de Google Analytics, Plausible, o un contador propio en DB) para mostrar en el dashboard el total de "Page Views" de los últimos 30 días.

##### RF-MET-02: Métricas por Post Individual (Web).
En el listado de posts (RF-CMS-07), debe haber una columna que muestre el total histórico de visitas de cada artículo.

##### RF-MET-03: Métricas Sociales Básicas (Engagement).

El sistema debe consultar periódicamente (ej: una vez al día) las APIs de X y LinkedIn para los posts publicados a través de TempooHub.

Debe extraer y almacenar: Likes/Favoritos y Retweets/Shares.

##### RF-MET-04: Visualización en Dashboard.
El dashboard principal debe tener tarjetas que resuman: "Total Visitas Web (Mes)", "Total Likes Sociales (Mes)", "Post más visto (Mes)".

### Módulo 4: Integraciones Técnicas - Webhooks de Despliegue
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

### Módulo 5: Asistencia Creativa con IA - Generador de Títulos y Hooks
Este módulo utiliza una API de LLM (como OpenAI GPT-4o-mini o Claude Haiku) para eliminar el bloqueo del escritor.

Objetivo: Acelerar la creación de variantes de títulos y textos introductorios atractivos basándose en el contenido que ya has escrito.

##### RF-AI-01: Acceso Contextual en Editores.

Debe existir un botón " ✨ Generar con IA" (o icono similar) accesible tanto en la barra lateral del Editor MDX (cerca del campo Título) como en el Social Adapter (cerca de los campos de texto de los tweets/posts).

##### RF-AI-02: Envío de Contexto al Prompt.

Al pulsar el botón, el sistema debe recoger el cuerpo del texto principal del artículo (el contenido MDX) y enviarlo como contexto a la API del LLM junto con un prompt predefinido.

##### RF-AI-03: Generación de Variantes Específicas (Prompts diferenciados).

Si se invoca desde el Editor MDX, el sistema debe solicitar "5 opciones de títulos SEO, atractivos para desarrolladores, de menos de 60 caracteres".

Si se invoca desde el Social Adapter (Twitter), debe solicitar "3 opciones de 'Hooks' o frases iniciales para un hilo de Twitter, provocativas o curiosas, de menos de 140 caracteres".

##### RF-AI-04: Interfaz de Selección e Inserción Rápida.

El sistema debe mostrar las opciones generadas en un modal o popover.

Al hacer clic en una de las opciones sugeridas, el texto debe insertarse automáticamente en el campo de entrada correspondiente (reemplazando el título actual o añadiéndose al inicio del tweet).

### Módulo 6: Organización y Flujo - Calendario Visual Unificado
Este módulo proporciona la "vista de pájaro" de tu estrategia de contenidos.

Objetivo: Visualizar y gestionar en una sola pantalla cuándo se publica todo el contenido (blog y redes) para detectar huecos o saturación.

##### RF-CAL-01: Vista de Calendario Mensual/Semanal.

El sistema debe tener una nueva sección principal en la navegación llamada "Calendario".

Debe mostrar una cuadrícula de calendario estándar (vista mensual por defecto) con los días del mes.

##### RF-CAL-02: Visualización de Elementos Heterogéneos.

El calendario debe poblarse con datos de dos fuentes:

Posts del Blog con fecha de publicación futura.

Publicaciones Sociales programadas (Tweets, LinkedIn posts).

##### RF-CAL-03: Diferenciación Visual (Código de Color/Iconos).

Cada elemento en el calendario debe ser una pequeña "tarjeta" o "chip".

Deben distinguirse visualmente:

Posts de Blog: (ej. color verde, icono de documento).

Posts Sociales: (ej. color azul, icono de la red social correspondiente, X o IN).

##### RF-CAL-04: Reprogramación Drag & Drop.

El usuario debe poder hacer clic y arrastrar una tarjeta de una publicación social de un día a otro.

##### RF-CAL-05: Sincronización de Fecha en Backend.

Al soltar una tarjeta en un nuevo día, el sistema debe actualizar automáticamente la fecha y hora programada de ese elemento en la base de datos. Si es un post social ya programado en la API externa, debe intentar actualizar esa programación si la API lo permite.
