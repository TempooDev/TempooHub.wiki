### Módulo 1: Gestor de Posts del Blog (CMS Core)
El objetivo es crear una experiencia de escritura técnica fluida y gestionar el inventario de contenido de tu web.

#### 1.1. Creación y Edición (El Editor)
##### RF-CMS-01: 
Editor MDX con Vista Dividida. El sistema debe proporcionar un editor de texto que soporte sintaxis Markdown (y componentes MDX). Debe tener una vista previa en tiempo real (split-view) que renderice el contenido con estilos similares a la web pública.

##### RF-CMS-02:
 Gestión de Metadatos SEO. Cada post debe tener campos asociados editables para: Título Principal (H1), Slug (URL amigable, autogenerado del título pero editable), Descripción corta (para meta tags) y Fecha de publicación.

##### RF-CMS-03:
 Carga de Imágenes Drag & Drop. El usuario debe poder arrastrar una imagen desde su escritorio directamente al editor de Markdown. El sistema debe subirla a un almacenamiento (ej: S3, Cloudinary o local) e insertar automáticamente la sintaxis Markdown de imagen (![alt](url)) en el punto del cursor.

##### RF-CMS-04:
 Guardado de Borradores (Auto-save). El sistema debe guardar automáticamente el contenido del editor cada pocos segundos para evitar pérdida de datos. Debe existir un botón explícito de "Guardar".

#### 1.2. Gestión y Organización
##### RF-CMS-05: 
Control de Estado (Draft/Published). Todo post debe tener un estado. "Draft" (no visible en la web pública, pero editable) y "Published" (visible en la web pública). Debe ser un interruptor fácil de cambiar.

##### RF-CMS-06:
Taxonomía (Categorías y Tags). El usuario debe poder asignar una o varias categorías (de una lista predefinida) y múltiples etiquetas (creadas al vuelo) a cada post.

##### RF-CMS-07:
Listado de Contenido. El dashboard debe tener una vista de tabla que liste todos los posts, mostrando: Título, Estado, Fecha y acciones rápidas (Editar, Borrar, Ver Previa). Debe permitir filtrar por estado y buscar por título.

### Módulo 2: Gestor de Redes Sociales (El Distribuidor)
El objetivo es tomar un post del blog y adaptarlo a los formatos específicos de cada red sin copiar y pegar manualmente.

#### 2.1. Conexión y Configuración
##### RF-SOC-01:
 Conexión de Cuentas (OAuth). El sistema debe permitir al usuario autenticarse y conectar sus cuentas de X (Twitter) y LinkedIn mediante OAuth para obtener tokens de publicación. Debe mostrar el estado de la conexión (Conectado/Desconectado).

#### 2.2. Adaptación de Contenido (El "Social Adapter")
##### RF-SOC-02:
 Interfaz de Adaptación desde Fuente. El sistema debe ofrecer una vista donde se muestre el contenido del post del blog original (solo lectura) junto a los editores de las redes sociales, para usarlo como referencia.

##### RF-SOC-03:
 Adaptador de X (Twitter) - Hilos.

Debe permitir crear un "Hilo" compuesto por múltiples tweets.

Cada bloque de tweet debe tener un contador de caracteres (límite 280) que avise visualmente si se excede.

Debe permitir arrastrar imágenes del post original a un tweet específico.

##### RF-SOC-04:
 Adaptador de LinkedIn - Post Profesional.

Debe ofrecer un editor de texto plano que soporte saltos de línea y emojis.

Debe incluir automáticamente la URL canónica del post del blog al final del texto (configurable).

##### RF-SOC-05:
Vista Previa de Publicación. El sistema debe generar un mockup visual de cómo se verá el hilo de Twitter o el post de LinkedIn en un dispositivo móvil antes de publicarlo.

#### 2.3. Publicación y Programación
##### RF-SOC-06:
 Publicación Inmediata. Desde el adaptador, debe haber un botón para "Publicar Ahora" que envíe el contenido a la API de la red social correspondiente.

##### RF-SOC-07:
 Programación de Publicaciones (Scheduling). El usuario debe poder seleccionar una fecha y hora futura para que el sistema publique el contenido social automáticamente (requiere un job en backend).

##### RF-SOC-08:
Vinculación. El sistema debe guardar internamente la relación: "El Tweet ID 123 y el LinkedIn Post ID 456 son derivados del Blog Post ID 789".

### Módulo 3: Métricas Básicas (Analytics)
El objetivo es tener una "foto" rápida del rendimiento sin entrar en la complejidad de un Google Analytics completo.

##### RF-MET-01:
 Agregación de Visitas Web (Blog). El sistema debe integrarse con tu fuente de analítica web (ej: API de Google Analytics, Plausible, o un contador propio en DB) para mostrar en el dashboard el total de "Page Views" de los últimos 30 días.

##### RF-MET-02:
 Métricas por Post Individual (Web). En el listado de posts (RF-CMS-07), debe haber una columna que muestre el total histórico de visitas de cada artículo.

##### RF-MET-03:
 Métricas Sociales Básicas (Engagement).

El sistema debe consultar periódicamente (ej: una vez al día) las APIs de X y LinkedIn para los posts publicados a través de TempooHub.

Debe extraer y almacenar: Likes/Favoritos y Retweets/Shares.

##### RF-MET-04:
Visualización en Dashboard. El dashboard principal debe tener tarjetas que resuman: "Total Visitas Web (Mes)", "Total Likes Sociales (Mes)", "Post más visto (Mes)".