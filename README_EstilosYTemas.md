1. Descripción del proyecto

Este proyecto consiste en una aplicación Android que demuestra el uso de estilos y temas. La aplicación cuenta con dos actividades:

Actividad principal: muestra un mensaje de bienvenida y un botón para continuar a la siguiente actividad.

Actividad secundaria: muestra un título, la autoría del desarrollador y un botón para volver a la actividad principal.

El objetivo principal es aplicar colores, fuentes y estilos personalizados de manera global y local, mostrando cómo heredar estilos y cómo personalizar botones y textos en Android.

2. Proceso de desarrollo

Definición de recursos visuales:

Se crearon colores personalizados para el fondo de la ventana y el texto.

Se definió un drawable para los botones con fondo azul y bordes redondeados.

Creación de estilos:

Se definió un tema global para toda la aplicación, asignando colores de fondo y texto, y usando una fuente serif.

Se crearon estilos específicos para títulos y botones, heredando propiedades de estilos base de Android y aplicando los colores y fondos definidos.

Diseño de layouts:

Se crearon layouts XML para cada actividad.

Los títulos de las actividades usan el estilo de título definido.

Los botones usan el estilo de botón definido, manteniendo consistencia visual en ambas actividades.

Implementación de la navegación:

La actividad principal contiene un botón que inicia la actividad secundaria.

La actividad secundaria tiene un botón para regresar a la principal.

Se manejó la navegación de manera sencilla y directa usando la API de Android para iniciar y finalizar actividades.

3. Problemas encontrados y soluciones

Aplicación de estilos globales:

Problema: los cambios de color y fuente no se aplicaban correctamente.

Solución: se comprobó que el tema global estaba correctamente asignado en el manifest de la aplicación.

Consistencia visual de los botones:

Problema: los botones mostraban estilos diferentes en distintas actividades.

Solución: se creó un estilo de botón único y se aplicó en ambos layouts para mantener consistencia.

Legibilidad y diseño:

Problema: el texto predeterminado no era claramente visible sobre el fondo.

Solución: se definió un color de texto contrastante y se aplicó a títulos y botones.

Herencia de estilos:

Problema: algunos atributos como la fuente no se aplicaban correctamente.

Solución: se utilizó la herencia de estilos de Android y se aseguró que los estilos de títulos y botones heredaran correctamente las propiedades del tema global.

4. Conclusiones

Se aprendió a definir y aplicar temas y estilos en Android.

Se comprobó la importancia de la herencia de estilos para mantener consistencia visual.

Se desarrolló la navegación entre actividades y la correcta aplicación de los estilos en los elementos visuales.

La aplicación resultante es visualmente coherente, con un diseño limpio y consistente entre actividades.
