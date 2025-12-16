# Módulo 5: Asistencia Creativa con IA ‐ Generador de Títulos y Hooks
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
