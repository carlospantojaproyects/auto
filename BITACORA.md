# Bitácora: canal de YouTube "¿Qué pasaría si...?"

Última actualización: 2 de enero de 2027

## Instrucciones para cualquier IA
Lee todo antes de proponer algo. No cambies una decisión vigente sin decirlo y sin mi aprobación. Responde en español mexicano, directo y sin adulación; si me equivoco, corrígeme. Al terminar una sesión, actualiza "Dónde nos quedamos" y agrega al registro lo probado, lo decidido y lo que falló. No borres entradas anteriores.

## Objetivo
Publicar 10 videos largos al 31 de marzo de 2027 y decidir con datos si continúo. Tengo 2 horas diarias (unas 14 a la semana). Conseguir ingreso es la prioridad; el canal no debe quitarle tiempo.

Calendario: piloto y colchón del 1 al 17 de enero; publicar cada lunes desde el 18. Corte el 1 de marzo: sigo igual si la retención promedio es de 35% o más y algún video triplica la mediana; si no, cambio el ángulo.

## Dónde nos quedamos
Estado vigente (2 ene 2027): el protagonista azul conserva su cuerpo 3/4 v5 y hoja PNG de variantes aprobados; está pendiente adaptar el SVG de entrega 2 y validar el piloto de 6 segundos. Se retomó el diseño visual para cinco secundarios (Sr. Rex, Papá, Mamá, Conserje y Dueño del almacén): cuerpos aprobados y hojas de variantes desarrolladas; vectorización y rigs pendientes. Se aplica una dirección de secundarios económicos y simples (ver [guía visual general](GUIA_VISUAL_PERSONAJES.md)). Carlos prepara y sube las fichas individuales y los recursos; ChatGPT solo registra reglas generales y estado de desarrollo. Ver [guía de creación](guia_creacion_personajes/README.md). Las secciones históricas de abajo conservan los estados anteriores y no sustituyen este estado.

## Decisiones vigentes
- Primer guion: "¿Qué pasaría si ganas 10 millones de dólares en efectivo y tienes 48 horas?" (versión 3, unos 11.5 minutos).
- Arte y personajes: nueva dirección visual aprobada el 2 ene 2027. Ver [guía visual general](GUIA_VISUAL_PERSONAJES.md) y [personaje base](PERSONAJE_BASE.md). El material anterior de `pruebas arte` sigue siendo experimental/histórico; no mover ni borrar.
- Los nombres y reglas visuales de la etapa anterior quedan superados como dirección vigente. El nombre del nuevo personaje está pendiente.
- Herramientas de producción: Antigravity/HyperFrames fueron probados anteriormente; la configuración local Cline + Ollama se abandonó el 1 ene 2027.

## En evaluación (no decidido)
- Formato de cómic animado: ilustraciones con cámara, capas y movimiento sutil, más 4 o 5 clips de video generado en momentos fuertes.

## Registro de intentos
| Fecha | Qué probamos | Resultado | Aprendizaje |
|---|---|---|---|
| 1 ene | Generadores de video gratuitos | Solo 1 a 2 videos por día | No alcanza para animar todo |
| 1 ene | Instalar Antigravity y HyperFrames (carpeta "pruebas arte") | Funcionó | |
| 1 ene | Analizar el clip de referencia (22.7 s) | Buen desglose | No dijo qué no se puede replicar |
| 1 ene | Primera imagen fija con personaje propio | "Más o menos" | |
| 1 ene | Recrear del segundo 5 al 10 (acción) | Se vio horrible | La acción fluida no sale bien con código |

## Dudas abiertas
- ¿Caben 11.5 minutos con este estilo en 14 horas semanales? Falta medirlo.
- El plan original era de 8 minutos.
- Había decidido automatizar hasta después de 3 videos hechos a mano.

## Registro de sesión: centralización y primera revisión del repositorio

### 1 ene 2027 — Carga inicial a GitHub
- Se creó el repositorio privado `Primer-canal-auto` y se incorporó la carpeta completa `pruebas arte`, conservando su estructura original.
- La carga quedó confirmada en GitHub. El repositorio contiene `README.md`, esta bitácora y la carpeta `pruebas arte`.
- La carpeta incluye recursos en `assets`, composiciones HTML en `compositions`, referencias visuales en `referencias`, renders en `renders`, además de configuraciones e instrucciones de Antigravity/HyperFrames.
- Se conservaron los videos de referencia y de prueba; el usuario confirmó que son necesarios y no deben excluirse.
- Revisión de los 15 archivos más grandes: el mayor es `referencias/escenas/refencia.mp4` con 6.09 MB. No se identificaron archivos cercanos al límite de 100 MB de GitHub; no se requiere Git LFS por los tamaños revisados.
- Búsqueda de carpetas con nombres `node_modules`, `.cache`, `cache`, `temp` y `tmp`: no devolvió resultados.
- Búsqueda de nombres de archivo que incluyeran `.env`, `secret`, `credential`, `token`, `password` o `api.key`: no devolvió resultados. Esta comprobación fue solo por nombre y no garantiza que no haya secretos dentro de otros archivos; revisar antes de ampliar el repositorio o compartirlo.

### 1 ene 2027 — Primera inspección del contenido
- Se identificaron `AGENTS.md`, `CLAUDE.md`, `package.json`, `hyperframes.json` y `skills-lock.json` dentro de `pruebas arte`.
- `AGENTS.md` y `CLAUDE.md` parecen contener instrucciones muy similares. Conviene mantenerlos sincronizados si ambos se necesitan para distintos agentes; todavía no se modificaron.
- La configuración revisada indica uso de HyperFrames 0.10.85 y composiciones HTML con GSAP, en formato 1920 × 1080.
- Se observó una posible contradicción que requiere validación del usuario: la bitácora dice que los personajes no tienen boca, pero en la composición `shot5-chariot.html` aparece una boca dibujada en Teo. No cambiar diseños hasta confirmar cuál regla/diseño es el aprobado.
- `.hyperframes/video-state.json` contiene rutas locales de Windows asociadas al entorno de trabajo. No se modificó; evaluar si ese estado debe permanecer versionado o documentarse de forma portable.
- La carpeta `.thumbnails` y otros archivos auxiliares también requieren revisión para distinguir recursos útiles de archivos regenerables. No se eliminó nada.

## Dónde nos quedamos — actualización histórica (1 ene 2027)

El repositorio está respaldado en GitHub y sincronizado con la computadora local del usuario. Se creó `PROTOCOLO.md` para establecer cómo colaboran los chats, el usuario y los agentes.

La dirección artística y los personajes de la carpeta `pruebas arte` corresponden a una etapa anterior que el usuario no quiere conservar como dirección definitiva. El usuario prevé reestructurar el arte y los personajes. Por ahora, tratar ese material como experimental/histórico: no corregir fichas, no declarar diseños vigentes y no mover ni eliminar archivos.

Pendiente de organización general del repositorio: definir qué documentación hace falta (README, estrategia, guiones, producción, herramientas y arquitectura técnica), inventariar el contenido existente y proponer una estructura antes de mover archivos. No crear carpetas ni reorganizar hasta que el usuario apruebe el plan.

## Registro de sesión: prueba de agente local y retorno al flujo GitHub

### 1 ene 2027 — Cline, Ollama y modelos locales
- Se intentó configurar Cline en VS Code con Ollama para que un agente local pudiera leer y actualizar los archivos del repositorio sin pagar servicios de IA.
- Se instaló y probó `qwen2.5-coder:7b`; el modelo respondió en Ollama, pero no consiguió utilizar correctamente las herramientas de Cline para leer los archivos del espacio de trabajo.
- Se probó después `qwen3:8b`. Tampoco se logró que Cline leyera `PROTOCOLO.md` y `BITACORA.md`, aunque el usuario confirmó que ambos archivos existían en la carpeta local correcta.
- Se comprobó que el repositorio local estaba limpio. Se ejecutó `git pull origin main` y Git descargó correctamente las actualizaciones de `BITACORA.md` y la creación de `PROTOCOLO.md` (avance de `8116c95` a `326e148`).
- El usuario decidió abandonar esta configuración para no seguir invirtiendo tiempo. Se desinstaló Ollama y se eliminaron los modelos descargados; el usuario confirmó haber terminado la limpieza. Cline puede permanecer instalado, pero no forma parte del flujo acordado por ahora.
- Decisión operativa: volver al flujo directo con GitHub. Las IA preparan y, cuando el usuario lo autorice, actualizan los archivos del repositorio; el usuario sincroniza su copia local con `git pull`. No volver a recomendar instalaciones o agentes locales de pago.
La carpeta `pruebas arte` ya está respaldada en el repositorio privado de GitHub y ChatGPT pudo leer su estructura y algunos archivos. No se ha reorganizado ni modificado el proyecto original.

Siguiente paso: revisar las fichas de los seis personajes en `pruebas arte/referencias/Personajes` y compararlas con las reglas visuales y las composiciones. Confirmar con el usuario las discrepancias —en particular la regla de no dibujar bocas— antes de cambiar archivos o declarar diseños como oficiales.

Después, revisar qué archivos de estado, miniaturas y configuraciones son necesarios para reproducir el proyecto en otra computadora. Mantener intacta la estructura hasta acordar cualquier cambio.


## Registro de sesión: 2 ene 2027 — Nueva identidad visual y flujo GitHub

- Se iteró el personaje base: cabeza flotante, manos esféricas, vestimenta simplificada, expresiones extremas y neutro coqueto. Se diferenció enojo (grito) de determinación (concentración con boca cerrada).
- Se descartaron el saco, el cinturón, el halo y los logotipos de tenis. Se eligió la corbata como elemento dinámico principal.
- A partir de una sugerencia de Claude se probó la mordida con luz ámbar. El usuario aprobó el diseño con luz contenida, sin lava ni material saliente. Se aprobó la camisa oscura, los pantalones gris claro y la corbata ámbar. El rig anterior no queda aprobado.
- Se definió una guía general de diseño aplicable a todos los personajes, separada de la ficha del personaje azul. La mordida no es requisito general.
- **Pendientes:** nombre, historia, referencia visual limpia, nuevo rig y prueba de animación 2.5D; medir tiempo y cuota. Las reacciones de la luz son propuestas a explorar.
- Nuevo flujo autorizado por el usuario: ChatGPT prepara y realiza las actualizaciones de GitHub; cualquier publicación requiere su autorización explícita previa. El resto de las IA pueden aportar propuestas, pero no actualizar el repositorio. Ver [PROTOCOLO.md](PROTOCOLO.md).

Nota de estado del repositorio: el proyecto se encuentra actualmente en `carlospantojaproyects/auto`, rama `main`. La conexión de GitHub lo reporta público; no incorporar material sensible ni publicar recursos visuales adicionales sin aprobación expresa.


## Registro de sesión: 2 ene 2027 — Rig 3/4, variantes y cierre visual

- Claude pidió piezas vectoriales separadas con nombres claros, geometría completa, controles encadenados y pivotes. Se probó cabeza + brazo derecho; se corrigió la doble línea de la mordida y las uniones de codo y muñeca. Se conservó la estructura de prueba_34_v3.svg.
- Entrega 1: cuerpo 3/4 v5 con cabeza flotante, torso delgado, acabado de contorno/sombras/brillo vectorial, detalle de puño doblado, cadera, piernas y tenis articulados; corbata de tres segmentos y sombra de piso separada. El usuario validó el cuerpo. Se generaron pruebas de articulación y corbata, sin declarar aún una escena de producción validada.
- Entrega 2: SVG inicial con estados de ojos, pupilas, párpados, nueve bocas, manos, estados de luz y poses. Después se pasó a trabajar exclusivamente variantes visuales PNG; se exageraron las expresiones en lenguaje anime para diferenciarlas. Se añadió despistado gracioso, distinto de sarcasmo. Carlos validó la guía completa guia_variantes_personaje.png: 13 expresiones + 2 estados de párpados, siete manos por lado, tres estados de luz, pensando y brazos cruzados.
- La lámina visual final aún no está completamente trasladada a los grupos vectoriales; no equiparar aprobación de PNG con la de la adaptación SVG de las nuevas caras. Se aplazan otras vistas hasta indicación expresa. Nombre e historia siguen pendientes; no hay aro flotante.
- Se creó [guía de creación de personajes](guia_creacion_personajes/README.md) con los datos técnicos del rig, convenciones, paleta, variantes y protocolo de animación; carpetas reservadas para referencias visuales, SVG y pruebas. No se subieron recursos gráficos ni multimedia y se mantuvo intacto el material histórico.
- Nueva regla autorizada por Carlos: ChatGPT es el único asistente que escribe en GitHub, solo texto y con aprobación explícita previa. Carlos sube imágenes, SVG, videos, fuentes y demás archivos de recursos; no enviar ZIP. Ver [PROTOCOLO.md](PROTOCOLO.md).
- Siguiente paso cuando Carlos lo indique: cargar los recursos manualmente, ajustar las variantes vectoriales según la última guía, realizar prueba de animación de 6 s y medir tiempo/cuota; no avanzar a vistas restantes antes de validación.


## Registro de sesión: 2 ene 2027 — Diseño de secundarios

- Se aprobó reducir la complejidad de los secundarios respecto al protagonista: expresiones moderadas con ojos de punto, manos y zapatos flotantes, cabeza completa sin mordida, cuello sin piel visible (interior oscuro), y variantes en función del peso narrativo. Se permiten diferentes complexiones y tonos de piel.
- Se aprobó una excepción anatómica para el dueño del almacén: cabeza apoyada directamente sobre la ropa, sin cuello visible. Los demás secundarios conservan la separación cabeza-torso.
- Estado de desarrollo visual (no equivale a un rig terminado ni a recursos ya publicados):

| Personaje | Diseño corporal | Variantes visuales | SVG por capas / rig |
|---|---|---|---|
| Sr. Rex | Aprobado | Desarrolladas | Pendiente |
| Papá | Aprobado | Desarrolladas | Pendiente |
| Mamá | Aprobado | Desarrolladas | Pendiente |
| Conserje | Aprobado | Desarrolladas | Pendiente |
| Dueño del almacén | Aprobado | Desarrolladas | Pendiente |

- Se actualizó únicamente la [guía visual general](GUIA_VISUAL_PERSONAJES.md) y esta bitácora; Carlos conserva la creación y carga de fichas individuales e imágenes, SVG y demás recursos. No se alteró la ficha del protagonista ni el material histórico.
- Siguiente paso: continuar diseñando secundarios cuando Carlos lo indique y, posteriormente, preparar vectores y rigs según las referencias visuales aprobadas.
