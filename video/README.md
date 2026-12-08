# video/

Paquete de producción del video corporativo de TireNexus.

| Archivo | Qué es |
|---|---|
| `guion.html` | Documento completo: concepto, guion a dos columnas EN/ES con timecodes, animática embebida, storyboard, plan de rodaje, dirección de arte y sonido, entregables, distribución 360 y cronograma. |
| `tirenexus-animatic-60s.mp4` | Animática máster, 1920×1080, 49 s, sin audio. |
| `tirenexus-animatic-web.mp4` | Misma animática a 720p para web y correo. |
| `frames/` | Los 14 cuadros del storyboard. Los oscuros marcados PLANO son placeholders de los planos a filmar; el resto es el paquete gráfico final. |

La animática se genera a partir de los cuadros con `ffmpeg` (zoom lento por cuadro y
transiciones de 0.5 s). Para reconstruirla tras cambiar un cuadro, volver a exportar los
frames y recomponer con el mismo esquema de duraciones documentado en `guion.html`.

Las cifras del guion (20,400 en piso · 96.4% fill rate · 95.2% ventana cumplida) son las del
sistema y deben verificarse contra el último mes cerrado antes de grabar la locución.
