## Reporte Proyecto Integrador U2: Animación 2D
### Bloque 1: Configuración del Entorno y Atributos Visuales

En esta etapa inicial, el objetivo es preparar un espacio de trabajo que facilite el calco y defina la identidad visual del proyecto mediante el uso de **Grease Pencil**.

#### 1.1. Preparación de la Escena y Referencia
Para iniciar la animación frame a frame, es fundamental establecer una guía visual que dicte el ritmo y la forma.
* [cite_start]**Instanciación del Lienzo:** Se añade un objeto de tipo **Grease Pencil** (usualmente *Blank* para control total).
* **Importación de Referencia:** Se utiliza `Shift + A > Image > Reference` para colocar la imagen de guía en el fondo de la vista de cámara.
* **Optimización de Guía:** Se activa la propiedad **Opacity** en los ajustes del objeto de imagen, reduciéndola a un nivel que permita distinguir el trazo nuevo (comúnmente **0.4** o **0.5**). Esto evita la fatiga visual y asegura que el calco sea el protagonista.



---

#### 1.2. Diseño de Materiales: Stroke y Fill
[cite_start]A diferencia del modelado 3D tradicional, en Grease Pencil los materiales no se basan solo en nodos complejos, sino en la definición de la línea y el área[cite: 1]. Aquí definimos la paleta de colores de nuestro agrado:

* **Material de Contorno (Stroke):**
    * Este material define la "tinta" de nuestro dibujo.
    * Se configura el **Base Color** con el tono deseado (por ejemplo, un negro profundo o un azul técnico).
    * **Propiedad:** Se ajusta la dureza y el grosor para que el trazo se sienta firme sobre la referencia.
* **Material de Relleno (Fill):**
    * Esencial para dar volumen y separar el personaje o forma del fondo.
    * Se debe activar la casilla **Fill** en el panel de materiales.
    * **Elección de Color:** Aquí aplicamos los colores de nuestra preferencia, asegurándonos de que tengan un contraste adecuado con el contorno.
    * **Nota Técnica:** Se puede ajustar la opacidad del relleno de forma independiente para lograr efectos de acuarela o colores sólidos tipo "Cel Shading".

---

#### 1.3. Capas y Organización (Grease Pencil Layers)
Para mantener un orden profesional en el reporte, mencionamos la segregación de elementos:
* **Capa de Líneas:** Donde reside el material *Stroke*.
* **Capa de Color:** Situada por debajo de las líneas, donde se aplica el material *Fill*.
* **Bloqueo de Capas:** Una vez finalizada la configuración inicial, se bloquea la capa de referencia para iniciar el proceso de grabado de los **11 frames** sin desplazamientos accidentales.

---

| Elemento | Configuración Clave | Propósito |
| :--- | :--- | :--- |
| **Referencia** | Opacity < 0.5 | Facilitar el calco preciso. |
| **Stroke Material** | Solid Line / Color Base | [cite_start]Definir el límite visual del dibujo. |
| **Fill Material** | Color de Agrado / Opacity Variable | [cite_start]Dar cuerpo y estilo cromático a la animación. |

Perfecto, vamos con el **Bloque 2**. En esta sección del reporte para la **Unidad 2**, detallaremos la configuración técnica de la línea de tiempo y el proceso de captura de movimiento manual.

---

Cronología y Grabado de la Animación (Keyframing)


### 2.1. Configuración de la Línea de Tiempo
Para asegurar un flujo de trabajo eficiente, debemos preparar el entorno de animación en Blender:
* **Rango de Animación:** Se define el inicio en el frame 1 y el final en el frame correspondiente para cubrir la secuencia de los **11 dibujos** espaciados.
* **Fotogramas por Segundo (FPS):** Se establece la velocidad del proyecto (comúnmente **24 fps**) para determinar la fluidez del movimiento final.
* **Auto-Keying:** Es fundamental activar el icono de "Auto-Keying" (el círculo de grabación) para que cada trazo nuevo en un frame vacío genere automáticamente un *Keyframe* de Grease Pencil.

### 2.2. Técnica de Intervalos: Animación "a Treses"
El proyecto integrador se basa en un desplazamiento rítmico para optimizar el esfuerzo y lograr un estilo artístico específico:
* **El Salto de 3 en 3:** No dibujamos en cada cuadro correlativo; nos situamos en el **Frame 1**, realizamos el dibujo, y luego saltamos manualmente al **Frame 4**, **Frame 7**, y así sucesivamente.
* **Conteo de Frames:** Siguiendo esta lógica, para obtener **11 frames** (dibujos únicos), la animación se extiende a lo largo de 31 cuadros en la línea de tiempo.
* **Calco Preciso:** En cada salto de frame, utilizamos la imagen de referencia (previamente configurada con opacidad reducida) para ajustar la nueva posición del dibujo, asegurando la coherencia en la transformación de la forma.

### 2.3. Uso del Onion Skinning 
Para facilitar la superposición y el movimiento fluido entre los 11 dibujos:
* **Referencia Fantasma:** Activamos el **Onion Skinning** en las propiedades de la capa de Grease Pencil.
* **Visualización:** Esto nos permite ver una sombra tenue del dibujo anterior (frame 1) mientras estamos dibujando en el nuevo (frame 4), sirviendo como un puente visual adicional a la imagen de referencia de fondo.

---

### Resumen de Grabado U2
| Acción | Parámetro | Resultado |
| :--- | :--- | :--- |
| **Punto de Inicio** | Frame 1 | Primer dibujo base. |
| **Intervalo** | Cada 3 frames | Movimiento con estilo artesanal ("a treses"). |
| **Volumen de Obra** | 11 Dibujos totales | Secuencia completa del proyecto integrador. |
| **Interpolación** | Manual (Frame x Frame) | Control total sobre la estética del trazo. |

---


---

Bloque 3: Persistencia Visual y la Magia del Movimiento

En esta etapa final del proyecto, analizamos por qué la sucesión de imágenes estáticas que creamos en el Bloque 2 se percibe como una acción fluida.

### 3.1. Teoría de la Persistencia Retiniana
La animación funciona gracias a una limitación (o ventaja) de nuestro sistema visual.
* **Retención de Imagen:** El ojo humano retiene una imagen durante una fracción de segundo después de que esta ha desaparecido.
* **Superposición Mental:** Al mostrar nuestros **11 dibujos** en secuencia rápida, el cerebro no llega a "borrar" el dibujo anterior antes de que aparezca el siguiente. Esto causa que ambas imágenes se superpongan en nuestra mente, creando la ilusión de una transición continua.

### 3.2. ¿Por qué 11 Frames "a Treses"?
La elección de animar cada 3 frames no es aleatoria, tiene una justificación estética y técnica:
* **Estilo "On Threes":** Al mantener cada dibujo por 3 fotogramas (en una línea de tiempo de 24 fps), logramos una cadencia que se siente hecha a mano. 
* **Economía de Movimiento:** Permite cubrir una duración de tiempo considerable con menos dibujos, manteniendo una fluidez aceptable para el ojo sin la necesidad de realizar 24 dibujos por segundo.
* **Impacto Visual:** Esta técnica evita que la animación se vea "demasiado fluida" o artificial (efecto de interpolación de computadora), dándole ese carácter vibrante donde se nota el esfuerzo del trazo en cada cuadro. 

### 3.3. El Rol de la Superposición (Layering)
Al reproducir la secuencia, los materiales de **Stroke** (contorno) y **Fill** (relleno) que configuramos en el Bloque 1 trabajan en conjunto:
* **Coherencia Visual:** Aunque el dibujo cambie de posición cada 3 frames, el uso del mismo material asegura que el color y el grosor de la línea sean constantes. 
* **Transformación de la Forma:** La ligera variación entre cada uno de los 11 dibujos es lo que el cerebro interpreta como "vida" o "movimiento", transformando un objeto inanimado en una entidad dinámica.

![Resultado de Animación 2D](bitmap.png)
---

### Conclusión del Proyecto Integrador
| Concepto | Aplicación en el Proyecto |
| :--- | :--- |
| **Frecuencia** | Animación a treses (cada 3 frames). |
| **Volumen** | 11 cuadros clave para completar la acción. |
| **Percepción** | Ilusión de movimiento mediante persistencia visual. |
| **Herramienta** | Grease Pencil con materiales personalizados. |

