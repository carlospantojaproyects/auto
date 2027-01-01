# Protocolo de conocimiento compartido

## Propósito

Este repositorio es la fuente central de conocimiento del proyecto **Primer-canal-auto**. Su objetivo es que el trabajo realizado en distintos chats pueda continuar sin perder decisiones, contexto ni avances.

Repositorio: https://github.com/carlospantojaproyects/Primer-canal-auto

## Reglas para todos los chats y agentes

1. **Consultar antes de proponer.** Antes de recomendar cambios importantes, revisar la información vigente del repositorio. Si no se puede acceder al repositorio, decirlo claramente y no fingir que se consultó.
2. **Respetar lo aprobado.** No cambiar decisiones vigentes ni reinterpretar propuestas como decisiones aprobadas. Si hay contradicciones, señalarlas y pedir resolución antes de modificar el conocimiento.
3. **Distinguir estados.** Identificar explícitamente qué es:
   - **Aprobado:** decisión confirmada por el usuario.
   - **En prueba:** experimento en curso, todavía sin validación definitiva.
   - **Pendiente:** pregunta o decisión que falta resolver.
   - **Descartado:** opción que se decidió no utilizar, conservando el motivo cuando sea útil.
4. **Registrar lo que aporta valor.** No guardar cada mensaje ni ideas pasajeras. Registrar decisiones, aprendizajes verificables, resultados de pruebas, cambios de proceso y pendientes que afecten el proyecto.
5. **No modificar sin autorización.** Los chats deben preparar instrucciones de actualización. El usuario decide cuándo entregarlas al agente y cuándo aceptar y subir los cambios. No realizar cambios directos en GitHub sin autorización explícita.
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

Modificar estos archivos únicamente cuando el cambio sea parte del trabajo técnico y esté justificado. No usar la bitácora como sustituto de documentación técnica.

## Cierre obligatorio de cada sesión

Cuando el usuario solicite **«Prepara la actualización para GitHub de esta sesión»**, o una instrucción equivalente:

1. Revisar la conversación completa y separar hechos, decisiones aprobadas, pruebas, propuestas y pendientes.
2. Comparar los hallazgos con el conocimiento vigente del repositorio, si está disponible.
3. Determinar qué archivos deben actualizarse o crearse y explicar por qué.
4. Entregar un bloque titulado **ACTUALIZACIÓN PARA GITHUB** con:
   - Resumen de la información nueva.
   - Decisiones aprobadas.
   - Pruebas y resultados.
   - Propuestas pendientes o descartadas.
   - Lista exacta de archivos que deben modificarse o crearse.
   - Instrucciones completas para el agente de VS Code.
   - Verificaciones que el agente debe realizar antes de dar por terminado el cambio.
5. Si no hay nada que merezca incorporarse, decirlo expresamente.

## Instrucción para el agente de VS Code

Cuando el usuario entregue una actualización:

- Leer este protocolo y los documentos relacionados antes de editar.
- Inspeccionar el estado actual de la rama y los archivos; no asumir que las instrucciones siguen vigentes si el repositorio cambió.
- Modificar únicamente los archivos necesarios para la actualización solicitada.
- Mantener el estilo, estructura y convenciones existentes.
- No convertir propuestas o hipótesis en decisiones aprobadas.
- No borrar historial ni sobrescribir contenido ajeno a la tarea.
- Revisar enlaces, consistencia y posibles contradicciones.
- Mostrar al usuario un resumen de archivos modificados y cambios realizados.
- No hacer commit ni push salvo que el usuario lo solicite expresamente.

## Flujo de trabajo acordado

1. Los chats consultan el repositorio y trabajan respetando este protocolo.
2. Al cerrar una sesión, el chat prepara las instrucciones de actualización.
3. El usuario revisa y entrega esas instrucciones al agente de VS Code.
4. El agente modifica los archivos localmente y reporta los cambios.
5. El usuario revisa los cambios y decide si hace commit y push.
6. Los chats consultan la versión actualizada del repositorio en futuras sesiones.

**Principio central:** GitHub conserva el conocimiento compartido; los chats desarrollan el trabajo; el usuario conserva el control de las decisiones y de las actualizaciones.
