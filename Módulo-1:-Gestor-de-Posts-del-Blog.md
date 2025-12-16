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
