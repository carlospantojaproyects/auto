# Guía de creación de personajes

Estado: dirección visual aprobada; metodología de producción 2.5D en validación. Actualizada el 2 de enero de 2027.

## Lectura obligatoria antes de animar

1. [Dirección visual general](../GUIA_VISUAL_PERSONAJES.md): reglas comunes a todos los personajes.
2. [Ficha del personaje azul](../PERSONAJE_BASE.md): identidad, proporciones, ropa y paleta propia; nombre pendiente.
3. [Especificaciones del rig](ESPECIFICACIONES_RIG.md): entrega vectorial, nombres, jerarquía, pivotes y compatibilidad.
4. [Protocolo de animación](PROTOCOLO_ANIMACION.md): movimientos, pruebas y criterios de aceptación.
5. [Variantes del personaje azul](personaje_azul/VARIANTES.md): referencia de caras, manos, luz y poses aprobadas visualmente.

## Flujo reutilizable para nuevos personajes

- Definir personalidad, silueta y un rasgo distintivo legible a tamaño pequeño. No copiar la mordida o la corbata del azul por obligación.
- Diseñar paleta, vestuario, cabeza flotante, proporciones y rostro neutro. Comparar siluetas y contrastes; pedir aprobación.
- Generar una referencia visual armada y una hoja de variantes. Separar las expresiones cotidianas minimalistas de las fuertes con exageración cartoon/anime.
- Prototipar cabeza y un brazo en 3/4. Validar expresión, giro y las uniones del hombro, codo y muñeca.
- Construir el cuerpo completo en 3/4 utilizando los mismos IDs, escala y convenciones; revisar extremo estirado y doblado.
- Añadir las variantes mediante capas intercambiables, con la misma identidad y pivotes; probarlas sobre el cuerpo.
- Una vez aprobada cada fase, preparar frente, perfil, espalda y 3/4 opuesto. No elegir especular automáticamente rasgos asimétricos.
- Realizar un piloto corto y medir tiempo, cuota, facilidad de reutilización y calidad antes de escalar a una producción larga.

Comenzar con las piezas vectoriales, no con recortes de los PNG de referencia. Los archivos SVG no son por sí solos un sistema de animación ni incluyen un timeline ejecutable.

## Organización de archivos

Cada personaje nuevo tendrá una subcarpeta propia con VARIANTES.md (y ficha específica cuando corresponda), referencias_visuales, rig_svg y pruebas_animacion. No mezclar versiones rechazadas con activos de producción. Mantener las referencias al archivo y versión realmente aprobados; marcar lo que está en prueba.

Para el primer personaje se reservan:
- [referencias_visuales](personaje_azul/referencias_visuales/README.md)
- [rig_svg](personaje_azul/rig_svg/README.md)
- [pruebas_animacion](personaje_azul/pruebas_animacion/README.md)

**Importante:** esta actualización incorpora solamente texto. Los recursos gráficos, archivos SVG, videos y fuentes editables deben ser cargados por Carlos. No se entregan ZIP. No asumir que un archivo mencionado ya está en GitHub. Si falta el recurso, pedir al usuario que lo aporte o lo suba antes de animar.
