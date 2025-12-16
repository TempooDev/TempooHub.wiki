# Módulo 2: Gestor de Redes Sociales (El Distribuidor)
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
