# Bitácora: canal de YouTube "¿Qué pasaría si...?"

Última actualización: 1 de enero de 2027

## Instrucciones para cualquier IA
Lee todo antes de proponer algo. No cambies una decisión vigente sin decirlo y sin mi aprobación. Responde en español mexicano, directo y sin adulación; si me equivoco, corrígeme. Al terminar una sesión, actualiza "Dónde nos quedamos" y agrega al registro lo probado, lo decidido y lo que falló. No borres entradas anteriores.

## Objetivo
Publicar 10 videos largos al 31 de marzo de 2027 y decidir con datos si continúo. Tengo 2 horas diarias (unas 14 a la semana). Conseguir ingreso es la prioridad; el canal no debe quitarle tiempo.

Calendario: piloto y colchón del 1 al 17 de enero; publicar cada lunes desde el 18. Corte el 1 de marzo: sigo igual si la retención promedio es de 35% o más y algún video triplica la mediana; si no, cambio el ángulo.

## Dónde nos quedamos
Siguiente paso: probar 6 segundos con una sola imagen (cámara, paralaje, partículas y movimiento sutil del personaje separado en piezas) y medir cuánto tiempo y cuota cuesta.

## Decisiones vigentes
- Primer guion: "¿Qué pasaría si ganas 10 millones de dólares en efectivo y tienes 48 horas?" (versión 3, unos 11.5 minutos).
- Arte: muy parecido en estilo al video de referencia (personajes 2D con cel-shading, fondos con profundidad, luz cálida), con personajes y diseños propios.
- Personajes: Nova, Teo, Morse, Byte, Lia y Nilo. No tienen boca.
- Herramienta en prueba: Antigravity con HyperFrames, sin gastar.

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

## Dónde nos quedamos — actualización
La carpeta `pruebas arte` ya está respaldada en el repositorio privado de GitHub y ChatGPT pudo leer su estructura y algunos archivos. No se ha reorganizado ni modificado el proyecto original.

Siguiente paso: revisar las fichas de los seis personajes en `pruebas arte/referencias/Personajes` y compararlas con las reglas visuales y las composiciones. Confirmar con el usuario las discrepancias —en particular la regla de no dibujar bocas— antes de cambiar archivos o declarar diseños como oficiales.

Después, revisar qué archivos de estado, miniaturas y configuraciones son necesarios para reproducir el proyecto en otra computadora. Mantener intacta la estructura hasta acordar cualquier cambio.

