# Personaje base — personaje azul

Estado: diseño de cuerpo 3/4 y hoja de variantes PNG aprobados visualmente el 2 de enero de 2027. Nombre e historia pendientes. Seguir la [guía visual general](GUIA_VISUAL_PERSONAJES.md) y la [guía de creación de personajes](guia_creacion_personajes/README.md).

## Identidad visual y formas

- Cabeza flotante redonda azul claro y sin cuello, nariz ni orejas; distancia visible entre cabeza y camisa. Mordida pequeña arriba a la derecha del observador en referencia frontal, borde único, limpio y curvo. Conservar lado anatómico en todas las vistas, nunca espejar automáticamente. Luz ámbar contenida: nada de lava, fuego, partículas ni material saliente.
- Silueta humana delgada, elegante, simétrica en anatomía; cabeza grande y redonda frente a cuerpo esbelto, hombros y extremidades suaves y estilizados. No ensanchar el torso ni añadir barriga. La cabeza de la base SVG parte de un círculo de radio 160 unidades antes de la mordida; usar como referencia las proporciones reales de cuerpo_34_v5.svg, no forzar proporciones humanas realistas.
- Camisa azul oscuro ajustada con mangas dobladas discretamente en las muñecas, corbata ámbar independiente, pantalón gris muy claro y tenis blancos deportivos sin marca. Sin saco, cinturón, logotipo, aro ni halo flotante.
- Acabado con contornos azul negruzco, sombras y pequeñas luces vectoriales, ligeros pliegues de ropa que acompañen las piezas y no sobrecarguen el diseño. Manos esféricas azul claro en reposo; dedos simplificados solamente para gestos necesarios.
- Corbata separada del torso, nudo y tres segmentos para balanceo al caminar, retraso al girar y asentamiento progresivo al detenerse.

## Paleta técnica del SVG v5

Estos hex se extrajeron del SVG v5; son la referencia técnica de partida para mantener continuidad. La hoja de expresión PNG posterior es guía visual, sus píxeles no son necesariamente los mismos colores exactos. Los matices adicionales del archivo son detalles secundarios; no crear una nueva paleta sin aprobación.

| Elemento | Base | Sombras / luces |
|---|---|---|
| Contorno y facciones | #10182B | — |
| Piel azul (cabeza y manos) | #BDE3F8 | #82B7DA / #EAFBFF |
| Camisa | #202E43 | #161F36 / #384C65 |
| Puño doblado | #394F68 | #161F36 |
| Corbata | #FFB52E | #D08023 / #FFE592 |
| Luz normal de mordida | #FFB000 | conservar luz contenida |
| Luz intensa (entrega 2) | #FFC139 | #FFF3B0 |
| Luz apagada (entrega 2) | #57677D | #7F8B9F |
| Pantalón gris claro | #E1E5ED | #B5BFD2 / #F9FAFF |
| Tenis claros | #F9FAFF / #FFFFFF | grises azulados del SVG |
| Ojos blancos en emoción | #FFFFFF | #D8E2ED |
| Interior de boca / lengua | #482438 | #C75F6A |
| Lágrimas | #72C9F4 | #3A93CA / #D8F6FF |

## Actuación y variantes

Neutro verdadero: dos puntos negros diminutos, cejas tranquilas y boca de línea cerrada. Coqueto separado: una ceja elevada, mirada relajada y sonrisa breve de lado. Emociones fuertes muy exageradas con ojos blancos cuando corresponda, pupilas independientes, cejas y boca expresivas. Diferenciar enojo (grito), determinado (mirada firme sin grito) y enojo contenido (dientes apretados). Sarcasmo y despistado se distinguen por intención y boca.

La [guía completa de variantes](guia_creacion_personajes/personaje_azul/VARIANTES.md) contiene las 13 expresiones, los dos estados de párpados, manos, luz y poses aprobados visualmente; es la referencia de detalle. La lámina actual `guia_variantes_personaje.png` es el nuevo objetivo visual.

## Estado técnico y pendientes

- Base 3/4 `cuerpo_34_v5.svg` validada visualmente. Prototipo `prueba_34_v3.svg` define la estructura. `entrega_2_34_v5.svg` incluye variantes iniciales y metadata de presets: falta llevar al SVG la exageración de la última guía y las nuevas expresiones, en especial vergüenza, confusión y despistado. No está aprobada como rig definitivo de todas las nuevas caras.
- Ver [especificaciones exactas de rig](guia_creacion_personajes/ESPECIFICACIONES_RIG.md) y [protocolo de animación](guia_creacion_personajes/PROTOCOLO_ANIMACION.md).
- Carlos subirá archivos gráficos y SVG a las carpetas reservadas; esta ficha no confirma que estén publicados.
- Nombre, origen de la mordida e historia sin definir. Mantener misterio al inicio como propuesta. Intensificar al comprender, parpadear al mentir, apagar al perder son propuestas, no canon.
- Pendientes: adaptación vectorial de las variantes y piloto animado de 6 s con métricas de tiempo/cuota. Las vistas frente, perfil, espalda y 3/4 contrario se aplazan hasta indicación de Carlos.
