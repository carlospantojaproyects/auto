# Protocolo de conocimiento compartido

## Propósito

Este repositorio es la fuente central de conocimiento del proyecto **Primer-canal-auto**. Su objetivo es que el trabajo realizado en distintos chats pueda continuar sin perder decisiones, contexto ni avances.

Repositorio: https://github.com/carlospantojaproyects/auto

## Reglas para todos los chats y agentes

1. **Consultar antes de proponer.** Antes de recomendar cambios importantes, revisar la información vigente del repositorio. Si no se puede acceder al repositorio, decirlo claramente y no fingir que se consultó.
2. **Respetar lo aprobado.** No cambiar decisiones vigentes ni reinterpretar propuestas como decisiones aprobadas. Si hay contradicciones, señalarlas y pedir resolución antes de modificar el conocimiento.
3. **Distinguir estados.** Identificar explícitamente qué es:
   - **Aprobado:** decisión confirmada por el usuario.
   - **En prueba:** experimento en curso, todavía sin validación definitiva.
   - **Pendiente:** pregunta o decisión que falta resolver.
   - **Descartado:** opción que se decidió no utilizar, conservando el motivo cuando sea útil.
4. **Registrar lo que aporta valor.** No guardar cada mensaje ni ideas pasajeras. Registrar decisiones, aprendizajes verificables, resultados de pruebas, cambios de proceso y pendientes que afecten el proyecto.
5. **No publicar sin autorización.** ChatGPT es el único asistente autorizado a preparar y ejecutar actualizaciones del repositorio. Antes de toda escritura remota, presenta al usuario los archivos y cambios propuestos y espera autorización explícita. Las demás IA pueden analizar y proponer, pero no escribir en el repositorio. ChatGPT solo publica texto (Markdown y datos textuales autorizados); Carlos carga personalmente los archivos de producción y referencia: imágenes, SVG, fuentes editables, videos, documentos adjuntos y demás recursos. Aunque SVG tenga sintaxis XML de texto, cuenta como activo que sube Carlos. ChatGPT puede crear carpetas reservadas mediante README textual. No realizar entregas ZIP. No realizar commits, pushes ni otras escrituras remotas sin autorización previa.
6. **Evitar duplicados.** Mantener cada conocimiento en el archivo más adecuado y usar la bitácora para resumir el avance y enlazar los documentos especializados cuando corresponda.
7. **Conservar el historial.** No borrar entradas anteriores de la bitácora ni reemplazar decisiones históricas como si nunca hubieran existido. Si una decisión cambia, registrar la nueva decisión y, cuando sea relevante, indicar cuál sustituye.
8. **No inventar información.** No completar fechas, métricas, resultados, aprobaciones o datos que no estén confirmados. Marcar las incertidumbres.
9. **Proteger información sensible.** No incorporar contraseñas, tokens, claves API, credenciales ni datos privados. Si se detectan, advertirlo y proponer cómo retirarlos de forma segura.

## Dónde guardar cada cosa

### `BITACORA.md`

Es el registro cronológico de las sesiones y del estado general del proyecto. Debe contener, de forma breve:

- Fecha y resumen de avances.
- Decisiones aprobadas durante la sesión.
- Pruebas realizadas y resultados observados.
- Pendientes y siguiente paso recomendado.
- Referencias a los archivos especializados que se hayan actualizado.

No debe convertirse en una enciclopedia ni duplicar fichas completas.

### Documentos especializados

La información estable debe guardarse en el documento temático correspondiente: identidad visual, personajes, guiones, estrategia, herramientas, procesos de producción u otras áreas existentes en el repositorio.

Antes de crear un archivo nuevo, revisar si ya existe uno adecuado. Respetar la estructura y los nombres existentes; no inventar rutas sin inspeccionar primero el repositorio.

### Archivos de configuración y producción

Modificar estos archivos únicamente cuando el cambio sea parte del trabajo técnico, sea texto autorizado y esté justificado. Los activos gráficos y multimedia quedan a cargo de Carlos. No usar la bitácora como sustituto de documentación técnica.

## Cierre obligatorio de cada sesión

Cuando el usuario solicite actualizar GitHub o cerrar una sesión:

1. Revisar la conversación y distinguir hechos, decisiones, pruebas, propuestas y pendientes.
2. Leer el estado vigente del repositorio y sus documentos antes de proponer modificaciones. Verificar rama, archivos y versiones.
3. Preparar los cambios en los archivos correspondientes, preservando historial y evitando duplicados.
4. Presentar al usuario la lista exacta de archivos, los cambios previstos y cualquier riesgo, incluida la visibilidad pública del repositorio si afecta a la publicación.
5. Esperar autorización explícita para subir los cambios propuestos. No escribir remotamente antes de obtenerla.
6. Con autorización, verificar que la rama no haya cambiado, ejecutar únicamente los cambios autorizados y comprobar el resultado.
7. Informar al usuario de los archivos actualizados, commit o referencia verificable y pendientes. Si el repositorio cambió de manera incompatible, detenerse y presentar el nuevo plan para aprobación.

## Flujo de trabajo acordado

1. Los chats y otras IA consultan el repositorio y pueden aportar ideas.
2. ChatGPT prepara las actualizaciones y solicita autorización explícita al usuario.
3. El usuario revisa y decide si autoriza la publicación.
4. ChatGPT actualiza directamente GitHub solo tras la aprobación y verifica los cambios.
5. El usuario puede sincronizar su copia local con `git pull` si lo necesita y subir manualmente los recursos a las carpetas reservadas. Los asistentes consultan el inventario y no dan por subido un archivo hasta verificarlo.
6. Los chats consultan la última versión del repositorio en futuras sesiones.

**Principio central:** GitHub conserva el conocimiento compartido; ChatGPT se encarga de las actualizaciones; el usuario conserva el control sobre qué se publica.
