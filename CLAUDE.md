# CLAUDE.md · formacion_parapente

Repositorio **público** `marcosgay-code/formacion_parapente`: material de la charla de las Xornadas formativas para pilotos de parapente (Quiroga). Dueño: Marcos Gay. Carpeta en Charly: `/home/meteo/Escritorio/formacion_parapente`.

## Normas de este repositorio (Marcos, 11/12/2026)

- **No inventar nada.** El contenido sale de lo que dice Marcos (sus audios y sus mensajes) y de sus transparencias.
- **No añadir información sin preguntar.** Claude puede sugerir en el chat, pero **solo modifica lo que Marcos pide**.
- Una sugerencia no se escribe en ningún fichero hasta que Marcos diga «sí».

## Cómo se crea el texto de la charla

Marcos manda audios de la charla y, a partir de ellos, se va escribiendo el texto. Se respeta lo que dice. Si Claude ve un dato dudoso, algo que no se entiende o algo que podría mejorarse, lo pregunta o lo sugiere en el chat; no lo cambia por su cuenta.

## Cómo se mejoran las transparencias (Marcos, 11/12/2026)

- **La versión buena es la de Google Drive** (`Xornadas_mejorada.pptx`). Marcos trabaja ahí directamente.
- Si Marcos pide un cambio a Claude: Marcos la descarga primero a la carpeta de Charly (Archivo → Descargar → PowerPoint), Claude la cambia ahí y Marcos la vuelve a subir a Drive con «Gestionar versiones» → «Subir nueva versión», para que el enlace no cambie.
- El archivo no está en el repositorio, y el original de Marcos no se toca.

Claude no puede modificar el archivo directamente en Drive: su acceso a Drive solo le deja leer.

## Cómo trabajar con Marcos (común a sus repositorios; viene de docu_app_meteo)

- Español sencillo, sin jerga.
- Modo didáctico:
  - por qué se hace cada paso;
  - un paso cada vez: un comando, Marcos pega el resultado y se sigue (varios juntos solo si lo pide);
  - decir en qué terminal va cada comando, por su prompt (`meteo@meteo` = Charly);
  - en cada comando, decir si **solo lee**, **crea o escribe**, **modifica** o **borra, para o reinicia**;
  - ⚠️ aviso delante de todo lo que borre o sobrescriba, y cómo deshacerlo;
  - al acabar, un resumen de 2–3 frases.
- Pedir su «sí» por escrito, en texto normal (no tarjetas ni botones), diciendo antes qué va a cambiar y por qué. **Nada se borra sin su permiso.**
- No dejar ficheros sueltos en sus ordenadores: lo temporal va a `/tmp`; lo que merezca guardarse va a este repositorio, preguntando antes.
- Los ficheros se actualizan al acabar la tarea, no a cada paso.
- Una cosa, un sitio: no repetir el mismo dato en varios ficheros.

## Cambios en GitHub

1. Antes: Marcos sube lo suyo (o confirma que no tiene cambios) y no edita mientras Claude trabaja.
2. Claude hace los cambios directamente en GitHub: rama → propuesta de cambio (PR) → fusión.
3. Después: Marcos hace `git pull` en su carpeta.

- Nunca forzar una subida ni reescribir el historial. Si hay un conflicto, parar y preguntar.
- Si Claude no llega a GitHub, escribe en la carpeta de Charly y Marcos lo sube.
- **Repositorio público:** nada de contraseñas, teléfonos ni otros datos personales.

## Ficheros

- `README.md`: presentación del repositorio.
- `Xornadas_Quiroga.pdf`: las transparencias (197 diapositivas, sin los vídeos). El .pptx original está en el Google Drive de escuelagaliciaparapente.
