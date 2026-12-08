# video/

Paquete de producción del video corporativo de TireNexus.

| Archivo | Qué es |
|---|---|
| `guion.html` | Documento completo: concepto, guion a dos columnas EN/ES con timecodes, animática embebida, inventario del material ya disponible, storyboard de 16 cuadros, plan de rodaje, dirección de arte y sonido, entregables, distribución 360 y cronograma. |
| `tirenexus-animatica-v2.mp4` | Animática máster, 1920×1080, 54 s, sin audio. Montada con el vuelo de dron de la nave y los ocho renders del interior. |
| `tirenexus-animatica-v2-web.mp4` | Misma animática a 720p para web y correo. |
| `frames/` | Los 16 cuadros del storyboard, extraídos del montaje real. |

## Cómo se arma

Las placas gráficas y los rótulos inferiores se generan como HTML y se capturan con
Playwright (los rótulos con fondo transparente). Después `ffmpeg` compone cada bloque
—zoom lento sobre las imágenes fijas, recorte y realce sobre el material de dron— y encadena
todo con transiciones de 0.5 s. El guion de armado documenta las duraciones exactas.

## Terminología

El término oficial de marca es **neumático de camión**. «Llanta» se acepta solo como registro
hablado en mostrador. Ver el glosario de voz en `brand/tirenexus/BRAND.md`.

## Pendiente de decisión

El muro de recepción construido usa el lockup `TIRE NEXUS X` en plata y rojo; el manual de
marca define el logotipo en naranja `#E8431A` sin la X. Hay que unificar antes de rotular
flota, imprimir papelería y publicar el sitio.

## Verificar antes de grabar locución

Las tres cifras del guion —neumáticos en piso, fill rate y ventana cumplida— salen del
sistema y deben confirmarse contra el último mes cerrado.
