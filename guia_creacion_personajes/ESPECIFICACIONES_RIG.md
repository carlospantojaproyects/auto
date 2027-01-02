# Especificaciones del rig de personajes 2.5D

## Contrato general de entrega

- SVG editable, con grupos/capas por pieza (ID único, legible y estable; etiquetas de capa cuando sea posible). SVG es el archivo fuente vectorial de este flujo; si se utiliza Illustrator, Figma u otro editor, conservar también su fuente nativa. No afirmar que existe una fuente nativa si no se ha generado.
- Un SVG por entrega y vista, con todas las piezas colocadas como en el personaje armado, mismo lienzo/escala dentro de la vista y aire para levantar los brazos. PNG armado independiente para comprobar el modelo. No ZIP.
- Usar color base plano, sombras y brillos vectoriales independientes; contornos oscuros definidos, recortes vectoriales, sin texturas rasterizadas ni efectos incrustados. No aplanar la imagen. Mantener los detalles solidarios a la pieza que se anima.
- Incluir geometría completa de cada pieza, incluso zona oculta bajo otras. Uniones suaves y contornos sin líneas duplicadas. Muñeca y puño doblado de camisa terminan limpios detrás de la mano centrada. Probar codo casi recto, doblado y transición.
- Una convención de nombres en español sin tildes, snake_case, sufijos `der` y `izq` desde el personaje, no desde el observador; no renombrar IDs existentes. En la vista 3/4 actual, `der` aparece a la izquierda del espectador.
- Pivotes explícitos en `data-pivot-x`, `data-pivot-y` y marcadores en capa `pivotes` (oculta al renderizar). Rotaciones en el sistema de coordenadas del control padre; componer transformaciones heredadas. Los marcadores dibujados son para inspección de la pose inicial, no huesos activos. No tomar coordenadas de pantalla como coordenadas locales.
- Separar geometría, controles y estados. No mover una pieza aislada si debe heredar la rotación de una articulación. Mantener referencias de `clipPath` y contornos, IDs únicos y orden de dibujo. Para exportar grupos sin el SVG completo, resolver también sus definiciones.

## Estado real del personaje azul

- `prueba_34_v3.svg`: prototipo de cabeza + brazo derecho, base contractual de nombres y controles.
- `cuerpo_34_v5.svg`: cuerpo completo en 3/4, exportación de entrega 1 validada visualmente. `entrega_1_34_v5.svg` es la iteración previa de esa misma entrega; preferir cuerpo_34_v5 por su ajuste de marcadores. Vista 3/4, no modelo multivista.
- `entrega_2_34_v5.svg`: rig vectorial de variantes iniciales sobre el cuerpo anterior; contiene estados y presets JSON dentro de metadata. La guía PNG de variantes posterior sustituye su aspecto facial como objetivo visual, no sus capas técnicas. **No está implementada la totalidad de las nuevas expresiones de la hoja aprobada.** Adaptar el vector a la hoja antes de declararlo definitivo.
- Todos los archivos citados existen en entregas de la sesión; pendiente que el usuario los coloque en [rig_svg](personaje_azul/rig_svg/README.md).

### Datos de lienzo y transformaciones comprobados en los SVG

| Archivo | Dimensiones | viewBox |
|---|---|---|
| prueba_34_v3.svg | 600 × 780 | 0 0 600 780 |
| cuerpo_34_v5.svg | 1160 × 1540 | -280 -140 1160 1540 |
| entrega_2_34_v5.svg | 1160 × 1540 | -280 -140 1160 1540 |

No normalizar a origen 0 ni escalar grupos por separado sin recalcular pivotes y máscaras. Los dos archivos de cuerpo mantienen la escala de las piezas de prueba. El cuerpo tiene pose inicial (respecto de las coordenadas de diseño): `control_torso` −1.7°, `control_cabeza` −2°, `control_hombro_izq` 4°, `control_codo_der` 9°. Al animar, conservar estos offsets o sustituirlos deliberadamente; no duplicarlos.

### Jerarquía del cuerpo (IDs reales, esquema resumido)

```text
sombra_piso
personaje
  contorno_pantalon
  pantalon
    control_pelvis
      control_cadera_izq
        muslo_izq
        control_rodilla_izq → pantorrilla_izq
          control_tobillo_izq → tenis_izq
      control_cadera_der
        muslo_der
        control_rodilla_der → pantorrilla_der
          control_tobillo_der → tenis_der
      cadera
  control_torso
    contorno_brazo_izq
    brazo_izq
      control_hombro_izq → brazo_izq_superior
        control_codo_izq → antebrazo_izq
          control_muneca_izq → mano_izq_relajada / variantes
    torso
    sombra_corbata
    contorno_corbata
    corbata
      control_corbata → corbata_superior
        control_corbata_medio → corbata_medio
          control_corbata_punta → corbata_punta
    nudo_corbata
    contorno_brazo_der
    brazo_der
      control_hombro_der → brazo_der_superior
        control_codo_der → antebrazo_der
          control_muneca_der → mano_der_relajada / variantes
    brazos_cruzados (entrega 2, oculto inicialmente)
    control_cabeza
      cabeza_mordida; luz_ambar; capas de cara
pivotes (oculta)
```

Los contornos de varios conjuntos están separados de sus rellenos: respetar su mecanismo de referencia y no moverlos como si fueran independientes de las articulaciones. El torso no contiene la corbata; no hay cuello visible, el cuello es un pivote virtual (la cabeza flota). La cintura no lleva cinturón.

### Pivotes del rig 3/4 v5 (unidades SVG, no píxeles de pantalla)

| Control | x | y |
|---|---:|---:|
| control_cabeza (cuello virtual) | 300 | 382 |
| control_torso | 305 | 685 |
| control_pelvis | 305 | 710 |
| control_hombro_der | 186 | 448 |
| control_codo_der | 129 | 572 |
| control_muneca_der | 256 | 671 |
| control_hombro_izq | 410 | 448 |
| control_codo_izq | 452 | 578 |
| control_muneca_izq | 473 | 738 |
| control_cadera_der | 247 | 744 |
| control_rodilla_der | 217 | 965 |
| control_tobillo_der | 175 | 1195 |
| control_cadera_izq | 366 | 744 |
| control_rodilla_izq | 382 | 958 |
| control_tobillo_izq | 395 | 1186 |
| control_corbata | 343 | 428 |
| control_corbata_medio | 352 | 497 |
| control_corbata_punta | 361 | 572 |

Los marcadores correspondientes usan `pivote_` + nombre sin el prefijo `control_`, salvo `pivote_cuello_virtual`.

### Cara, manos y luz (IDs reales de entrega 2)

Para cada lado S = der/izq:
- `ceja_S` independiente. `ojo_S`, `ojo_S_grande`, `ojo_S_feliz`; `pupila_S` (punto negro de reposo), `pupila_S_grande`, `pupila_S_susto`; `parpado_S`, `parpado_S_abierto`, `parpado_S_medio`, `parpado_S_cerrado`.
- Pivotes de cejas: der (284,160), izq (397,160). Ojos/párpados: der (284,201), izq (397,201). Pupilas grandes y de susto: der (287,201), izq (400,201). Reposo: pivote igual al ojo.
- Bocas (pivote 341,261): `boca_cerrada_neutra`, `boca_abierta_chica`, `boca_abierta_grande`, `boca_o`, `boca_sonrisa`, `boca_triste`, `boca_sarcastica_ladeada`, `boca_apretada_enojo`, `boca_abierta_dientes`.
- Extras: `lagrima_der` (251,237), `lagrima_izq` (419,237), `lineas_sorpresa`, `destello`.
- Manos: `mano_S_relajada`, `mano_S_abierta`, `mano_S_senalando`, `mano_S_puno`, `mano_S_pulgar_arriba`, `mano_S_celular`, `mano_S_barbilla`. Cada una centrada en su muñeca; el celular tiene subgrupo `celular_S`.
- Luz: `luz_ambar`, `luz_ambar_intensa`, `luz_ambar_apagada`, `halo_luz_ambar` (resplandor local recortado dentro de la cabeza; no aro flotante).
- `brazos_cruzados` sustituye ambos conjuntos brazo/contorno normales únicamente en esa pose. Restaurar después.
- `data-state-group`: `ojos_S`, `pupilas_S`, `parpados_S`, `bocas`, `manos_S`, `luz_mordida`. Alternar display none/visible, manteniendo un estado compatible por conjunto; no mostrar todas las variantes juntas. Algunas familias deben quedar ocultas (ej. ojos blancos y párpados en neutro, pupilas en ojos cerrados, halo cuando luz normal).

Metadata JSON incluye `presets`, `grupos_faciales`, `luz`, `manos`, `pose_pensando`, `brazos_cruzados`, `pupila_grande` y `nota`. Presets existentes: neutro, coqueto, feliz, enojado, determinado, triste, asustado, sorprendido, sarcastico, enojo_contenido, semicerrado, parpadeo. Los presets son puntos de partida estáticos, no la expresión final aprobada en la nueva guía. Para vergüenza, confusión y despistado no existen aún presets nuevos en ese SVG.

Abrir mirando ojo+blanco, pupila y párpado abierto; para medio sustituir el párpado; para cerrar ocultar iris/blanco y usar arco cerrado. Desplazamiento recomendado de pupila grande respecto del centro: der x ±18 / y ±25; izq x ±13 / y ±25. Comprobar visualmente el límite con el blanco, no usarlo como permiso de salir de la forma.

## Entregas pendientes

Entrega 3 solo previa indicación de Carlos: frente, perfil, espalda y 3/4 opuesto con la mordida en su lado anatómico constante; no voltear en espejo. El resto de los personajes tendrá su propia geometría y coordenadas.
