# Módulo 6: Organización y Flujo ‐ Calendario Visual Unificado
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