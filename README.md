# Sonificación RGB

**Unidad 01 · Interfaces sonoras** · Taller de Diseño de Interfaces, Universidad Adolfo Ibáñez.

Convierte la distribución de color de una imagen en sonido para explorar la relación entre datos visuales, ritmo y escucha.

[Abrir proyecto](https://ambrosiovaldesbw.github.io/sonificacion/) · [Ficha en el portafolio](https://ambrosiovaldesbw.github.io/Miportafolio/proyectos/sonificacion-rgb.html)

## Concepto y objetivo

Hacer perceptibles los cambios de color mediante una correspondencia audible entre los canales RGB y tres controles sonoros.

Para estudiantes de diseño y personas que quieran experimentar en el navegador con imágenes propias. Sirve para comparar bandas de color, degradados y fotografías en una actividad de aula.

## Cómo funciona

Al cargar una imagen, un cursor la recorre horizontalmente y toma muestras en una franja vertical. El rojo controla la nota, el verde la intensidad y el azul la cantidad de efecto.

La vista muestra el cursor y los valores de los canales. Se puede modificar la velocidad de desplazamiento y el ancho de la franja, detener el sonido y repetir el recorrido.

## Tecnologías y recursos

- HTML, CSS y JavaScript en index.html.
- Canvas 2D para el dibujo y la lectura de píxeles, File API para la imagen local y Web Audio API para el oscilador, filtro, ganancia y eco con realimentación.

## Código y lógica

- prepararImagen ajusta la imagen al lienzo y conserva los píxeles originales con getImageData. analizarFranja calcula la media RGB de la zona visible.
- actualizarSonido convierte R en un índice del arreglo de notas. Aplica G a la ganancia y B a los parámetros de timbre y del delay. El oscilador y el efecto se conectan a la salida del AudioContext.
- Los controles DOM ajustan la lectura y muestran su resultado. Detener cancela el recorrido y atenúa la salida.

## Flujo de funcionamiento

```mermaid
flowchart TD
  E0["Imagen local"]
  E1["Lectura de píxeles en Canvas"]
  E2["Promedio RGB por franja"]
  E3["Síntesis y señales visuales"]
  E0 --> E1 --> E2 --> E3
```

## Proceso de desarrollo

1. La versión publicada integra tres decisiones de diseño que se pueden ver en el código. Separar los canales, convertir sus valores en parámetros y mostrar el barrido para relacionar cada sonido con su posición.
2. El ancho y la velocidad quedaron expuestos como controles. El historial conserva una carga integrada del ejercicio, con evidencia limitada sobre versiones anteriores.

## Instalación y uso

1. Carga una imagen y pulsa Sonificar. Compara una franja angosta con una ancha y usa Detener al terminar.
2. En local sirve la carpeta con python -m http.server 8000 y abre http://localhost:8000/. La imagen se lee en el navegador desde el archivo elegido.

## Registro y evidencias

- [Ver video demostrativo de Sonificación RGB](https://ambrosiovaldesbw.github.io/Miportafolio/videos/demostracion-sonificacion-rgb.mp4) · Grabación con el audio generado por la aplicación al cargar una imagen de prueba, iniciar el barrido RGB y cambiar su velocidad.

Faltan bocetos fechados y un registro verificable de pruebas de usuario.

## Resultado y aprendizajes

Una franja ancha suaviza los cambios entre regiones. Una franja estrecha hace más audible el detalle y permite detectar saltos rápidos.
