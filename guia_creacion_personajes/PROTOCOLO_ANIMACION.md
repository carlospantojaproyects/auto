# Protocolo de animación 2.5D

Guía para Claude y cualquier agente de producción. Aplicar la dirección visual y los activos vigentes; no rediseñar por conveniencia técnica. Está pendiente validar el rendimiento del flujo con una escena real.

## Preparación

Leer el SVG y su metadata real, identificar las capas y transformaciones, cargar la referencia armada y la hoja de variantes. Si falta un archivo, pedirlo; no sustituirlo por el material histórico de pruebas arte. Mantener vectorial el personaje, usar la vista aprobada y trabajar con una copia del SVG, sin modificar la fuente sin autorización. La herramienta final se elige según el piloto; HTML/SVG con transformaciones y GSAP es una opción compatible con pruebas previas, no una obligación ni una plataforma ya validada para este personaje.

## Movimiento del cuerpo

- Desplazar el grupo personaje para traslación global. Rotar torso y pelvis de manera coordinada cuando camina; sostener apoyo de pies y sombra independiente (no adherir sombra a la pierna).
- Hombro → codo → muñeca; cadera → rodilla → tobillo. Rotar controles en pivotes locales, mantener herencia, evitar saltos de posición. No reconstruir brazos con rectángulos o líneas. Si se usa IK, convertir sus resultados a transformaciones de los controles.
- Cabeza siempre flotante. Rotación sobre cuello virtual, ligero retraso y oscilación expresiva, pero nunca tocar el cuello ni dibujar conexión. La mordida se mueve con ella y permanece en su lado.
- Para pose pensando: cambiar a mano barbilla (lado derecho en esta vista). El preset actual especifica hombro der −94.010°, codo der −2.352°, muñeca der 77° sobre sus pivotes; es un punto de partida de pose absoluta. Colocar la cabeza antes de contorno_brazo_der en el orden de dibujo, solo durante la pose, para que la mano quede delante de la cara. Restaurar orden base al salir.
- Para brazos cruzados: ocultar brazo_der, contorno_brazo_der, brazo_izq y contorno_brazo_izq; mostrar brazos_cruzados. No superponer la pose especial sobre las mangas ordinarias.

## Movimiento secundario

La corbata ámbar es el elemento dinámico principal del azul. Nudo firme al cuello de la camisa, tres segmentos encadenados independientes. Al arrancar o girar, retrasar el extremo respecto de torso y primer segmento; al detenerse, un pequeño sobrepaso y amortiguación. Un ligero pliegue de tela y las mangas dobladas aportan detalle, no accesorios nuevos. El balanceo debe verse natural, con sombras y bordes acompañando la pieza, sin huecos ni solapar excesivamente la camisa o cabeza.

Como punto de partida no aprobado, usar amplitud sutil y mayor retraso en la punta; reducir si distrae en diálogo. La luz puede variar en intensidad y parpadear con intención narrativa; nunca convertirla en lava, fuego, líquido o partículas salientes. Las posibles reglas emocionales de la luz aún son propuestas.

## Actuación facial

En reposo ojos diminutos como puntos y boca línea. Neutro verdadero distinto de coqueto. Durante diálogo preferir cejas, mirada, inclinación de cabeza, pausas y poses; usar aberturas mínimas de boca cuando haga falta. No hacer lip sync hiperrealista permanente: reservar boca grande y blanco ocular para emociones expresivas, con excepciones intencionales de sarcasmo o despiste.

Anticipación → cambio visible de expresión → sostener el gesto lo necesario → regreso a reposo; usar cortes o transiciones rápidas cuando el humor lo requiera. Las expresiones intensas deben ser exageradas, claras y distintas entre sí, inspiradas en el lenguaje anime sin copiar personajes. Usar [variantes aprobadas](personaje_azul/VARIANTES.md) para dibujar la meta y los presets del SVG para operar el rig. No considerar que las expresiones de los presets antiguos ya cumplen la meta reciente.

## Pruebas antes de producción

1. Confirmar XML válido, IDs únicos, referencias/clipPaths resueltos, capas editables, fondo transparente y lienzo suficiente. Revisar PNG armado con referencia.
2. Probar hombros, codos casi rectos y doblados, muñecas, caderas, rodillas y tobillos; inspeccionar extremos y fotogramas intermedios al 100%. No debe haber huecos, contorno doble en codo, líneas de puño sobre mano, cambios de grosor ni recorte del lienzo.
3. Comprobar mirada independiente, cierre parcial y total, arcos felices y posiciones extremas de pupilas. Alternar cada boca, cejas y extras. Validar lectura de expresiones a tamaño de miniatura, especialmente enojo frente a determinado y sarcasmo frente a despistado.
4. Probar las siete manos por lado sobre sus muñecas, el celular y las poses especiales; revisar orden de oclusión.
5. Probar la luz normal/intensa/apagada sin cambiar la forma de la mordida; el resplandor no debe sobresalir como un aro.
6. Prueba de 6 s (pendiente como piloto de producción): reposo, pequeño desplazamiento o gesto, giro de cabeza y asentamiento de corbata, transición a una emoción fuerte y retorno. Mantener estilo 2.5D. Revisar continuidad y medir tiempo real de preparación, render, cuota de herramientas y ajustes.
7. Solicitar aprobación antes de más vistas o trabajo adicional. Conservar archivos y pruebas separadas para distinguir diseño aprobado, rig en progreso y animación validada.

Los valores de pose y rangos mencionados en esta guía provienen del SVG actual. Los tempos, ángulos nuevos, elección de software y formato final de producción son decisiones que deben validarse por pruebas, no resultados ya obtenidos.
