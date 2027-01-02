# Variantes del personaje azul

Estado: **hoja PNG completa aprobada visualmente el 2 de enero de 2027**. El personaje no tiene nombre definido. La hoja maestra es `guia_variantes_personaje.png`, que Carlos debe colocar en referencias_visuales. Contiene 13 expresiones, 2 estados extra de párpados, 14 manos, 3 estados de iluminación y 2 poses. No sustituye el SVG editable.

## Caras

Mantener cabeza redonda, mordida en el mismo lado anatómico y luz contenida; cambiar facciones sin cambiar la identidad. El contraste con un reposo muy simple es esencial.

| Variante | Descripción visual objetivo |
|---|---|
| Neutro | Dos puntos negros diminutos, cejas suaves, boca recta corta; sin blanco visible. |
| Coqueto | Puntos diminutos, una ceja arqueada, sonrisa pequeña de lado; seguro e interesante. |
| Felicidad | Ojos cerrados en arcos altos, sonrisa/boca abierta muy grande, rubor discreto. |
| Enojo | Cejas agresivas en V, ojos blancos tensos, grito abierto con dientes, marcas de tensión para exagerar. |
| Determinado | Ojos blancos afilados, cejas inclinadas, pupilas enfocadas y boca recta firme; concentración en vez de rabia, sin grito ni marcas rojas. |
| Tristeza | Blancos enormes, pupilas grandes brillantes, cejas elevadas al centro, lágrimas abundantes y boca temblorosa/triste. |
| Miedo | Ojos gigantes con pupilas pequeñas, sudor, líneas de tensión y boca ondulada de pánico. |
| Sorpresa | Ojos redondos enormes, pupilas minúsculas, cejas arqueadas, pequeña boca O y líneas externas de sorpresa. |
| Sarcasmo | Asimetría extrema: un ojo muy abierto con blanco y ceja muy elevada, otro entornado; sonrisa abierta ladeada, intencionalmente burlona. |
| Enojo contenido | Cejas muy tensas, ojos afilados, dientes apretados, marcas de enojo; no grita. |
| Vergüenza | Puntos pequeños, cejas de incomodidad, rubor amplio visible, gota de sudor y boca vacilante. |
| Confusión | Un ojo blanco desmesurado, el otro cerrado/entornado, cejas dispares, boca ondulada; perplejidad. |
| Despistado | Cara de comentario involuntariamente gracioso o de no entender: un ojo grande y redondo con pupila pequeña, otro medio cerrado y mirada lateral, cejas asimétricas y pequeña boca abierta ladeada. Menos sonrisa que sarcasmo; no parece enfadado. |

Estados adicionales: medio abierto (párpados a medias) y cerrado (párpados cerrados). Son controles de actuación/parpadeo, no dos emociones extra.

**Implementación pendiente:** las expresiones de la última hoja son más exageradas que el arte de entrega 2 SVG. Adaptar sus formas, sobre todo enojo/determinación, tristeza, sarcasmo, vergüenza, confusión y despistado; no limitarse a intercambiar las facciones antiguas. Añadir rubor, sudor y líneas de tensión como capas donde correspondan. Ver [especificaciones](../ESPECIFICACIONES_RIG.md) para IDs de partida.

## Manos

Cada variante existe para las dos manos (derecha e izquierda del personaje), anclada a la muñeca:
| Variante | Uso |
|---|---|
| Relajada | Bola sin dedos permanentes; reposo y caminata. |
| Abierta | Palma con dedos estilizados cuando la acción lo exige. |
| Señalando | Índice extendido, restantes simplificados. |
| Puño | Forma compacta cerrada. |
| Pulgar arriba | Gesto de aprobación. |
| Celular | Mano agarrando teléfono con subpieza móvil. |
| Barbilla | Gesto de reflexión pensado para encajar en el rostro. |

La hoja muestra derecha arriba e izquierda abajo. No dibujar dedos permanentes en la mano neutra. Normalmente no se muestran dedos salvo lo indispensable en una acción.

## Luz de la mordida

| Estado | Aspecto |
|---|---|
| Normal | Luz ámbar fina y contenida. |
| Intensa | Luz más brillante, resplandor local aparte, dentro de la cabeza; no aro flotante ni emisión de material. |
| Apagada | Interior gris azulado oscuro, mordida visible intacta. |

Posibles reglas narrativas (no aprobadas ni implementadas): intensificarse al comprender, parpadear al mentir, apagarse al perder. No utilizarlas como canon sin decisión de Carlos.

## Poses especiales

- Pensando: mano en la barbilla y gesto reflexivo; ajustar oclusión mano/cabeza y preservar separación cabeza-torso.
- Brazos cruzados: pieza alternativa que conserva hombros, mangas, puños y manos correctamente superpuestos, en lugar de forzar la articulación ordinaria.

No añadir aún frente/perfil/espalda ni nuevas variantes sin autorización. Ver [protocolo de animación](../PROTOCOLO_ANIMACION.md).
