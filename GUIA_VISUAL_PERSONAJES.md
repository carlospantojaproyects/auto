# Guía visual de personajes

Estado: aprobada como dirección visual general (2 de enero de 2027). Documento vivo; actualizar solo con autorización del usuario.

## Dirección artística
- Cartoon minimalista con volumen 2.5D. Contornos oscuros definidos, volumen por sombras vectoriales, brillos discretos y profundidad moderada. Acabado cartoon de inspiración anime para la expresividad, sin copiar diseños existentes.
- Siluetas claras y reconocibles; evitar detalles que no aporten identidad, expresión o movimiento.
- Mantener coherencia de proporciones, tratamiento de luz y estilo entre personajes y escenas.

## Anatomía y formas
- Cabeza predominantemente redonda, flotante y físicamente separada del torso: sin cuello, nariz ni orejas.
- Cuerpo humanoide simétrico, elegante y estilizado, con extremidades simples y formas suavizadas. Evitar torso abultado; privilegiar una silueta delgada y postura limpia. La vista 3/4 puede proyectar los lados con diferente anchura sin deformar la anatomía.
- Manos esféricas en reposo; mostrar pulgar y otros dedos simplificados únicamente cuando lo requiera un gesto (señalar, abrir, agarrar). Evitar dedos permanentes.
- Vestuario y calzado simplificados; sin marcas o logotipos comerciales.

## Lenguaje facial
- En reposo: rostro minimalista, ojos pequeños (puntos negros como base) y cejas expresivas independientes; boca normalmente de una línea.
- La expresión neutral auténtica mantiene puntos diminutos, cejas relajadas y boca en línea; crear una variante de personalidad (ej. coqueto) por separado. No mostrar blanco ocular en neutral.
- Las emociones intensas contrastan con el reposo: expresiones muy exageradas, ojos con blanco visible cuando corresponda, pupilas y cejas independientes y adaptables, lágrimas o boca abierta cuando la intensidad lo justifique.
- Las emociones deben distinguirse a simple vista; no confundir enojo con determinación.

## Identidad individual
- Cada personaje puede cambiar en paleta, vestimenta, proporciones, rasgos distintivos, expresión neutral y lenguaje corporal.
- Buscar al menos un rasgo visual que permita identificarlo independientemente de su ropa o postura.
- La mordida luminosa y la corbata ámbar pertenecen al personaje azul; no son requisitos del universo. Ver [ficha del personaje base](PERSONAJE_BASE.md).

## Movimiento
- Diseñar desde el inicio para animación 2.5D. Priorizar capas, articulaciones y expresiones intercambiables sin comprometer la identidad visual.
- Aprovechar anticipación, exageración, inercia y movimiento secundario de ropa o accesorios. No añadir elementos dinámicos sin propósito.
- Mantener la separación cabeza-torso, la coherencia del modelo y las restricciones de las manos al animar.
- El cuerpo 3/4 del personaje azul ya se desarrolló y validó visualmente. Existe rig de variantes inicial; falta ajustar los vectores a las expresiones aprobadas más recientes y validar el piloto animado. Para futuros personajes seguir la [guía de creación](guia_creacion_personajes/README.md), las [especificaciones de rig](guia_creacion_personajes/ESPECIFICACIONES_RIG.md) y el [protocolo de animación](guia_creacion_personajes/PROTOCOLO_ANIMACION.md).


## Acabado y aplicación
- Usar paleta reducida y consistente, con colores base, sombra y brillo; contornos redondeados. En SVG, no reemplazar volumen por una imagen incrustada ni usar una sombra que se separe de su pieza al rotar.
- Evitar accesorios que generen ruido. Un detalle de ropa (corbata, pliegue o accesorio propio) puede servir de movimiento secundario si refuerza la silueta y personalidad.
- Las reglas de color, mordida, prendas y ropa del azul no son universales. Los rasgos especiales deben poder leerse en silueta y tener sentido para el personaje, manteniendo el lenguaje de formas del conjunto.
