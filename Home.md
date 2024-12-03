# Bienvenido a la wiki

Estas páginas wiki están destinadas principalmente a ayudar a comprender el proyecto  y mostrar la información más importante. 

![atomicDesign](https://user-images.githubusercontent.com/4838076/33235048-d083dca6-d217-11e7-9aea-9a5ef5ae6fe7.png)



### ¿Qué es el diseño atómico?

Popularmente conocido en el mundo del diseño, Atomic Design ayuda a construir sistemas de diseño consistentes, sólidos y reutilizables. Además, en el mundo de React Native, y los frameworks que estimulan la componentización, Atomic Design se usa inconscientemente; pero cuando se usa de la manera correcta, se convierte en un poderoso aliado para los desarrolladores.

El nombre Atomic Design proviene de la idea de separar los componentes en átomos, moléculas, organismos, plantillas y páginas (screens), como en la imagen de arriba. Pero, ¿cuáles son las responsabilidades de cada parte separada?

### Átomos

Los átomos son los componentes más pequeños posibles, como botones, títulos, etc. Se pueden aplicar en cualquier contexto, globalmente o dentro de otros componentes y pantallas.

Ejemplos: 

| **Nombre**   | **Imágen**   |  **Figma**  | 
|-------------|-------------|-------------|
| Breaking |<img width="371" alt="image" src="https://github.com/user-attachments/assets/1690b7d9-ee01-4ede-9f45-5c7a2136488e"> ||
|Eyebrow| <img width="364" alt="image" src="https://github.com/user-attachments/assets/62b728e9-b2b8-490f-b9df-68a7fd416f02">||
| DividerComponent |
| Label |
| Media |
| |

### Moléculas

Son la composición de uno o más componentes de átomos. Aquí comenzamos a componer componentes complejos y reutilizar algunos de esos componentes. 

### Organismos

Los organismos son la combinación de moléculas que trabajan juntas o incluso con átomos que componen interfaces más elaboradas. En este nivel, los componentes comienzan a tener la forma final, pero todavía se garantiza que sean independientes, portátiles y reutilizables lo suficiente como para ser reutilizables en cualquier contenido.

Ejemplos: 

| **Nombre**   | **Imágen**   |  **Figma**  | 
|-------------|-------------|-------------|
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |

### Pantallas

Las pantallas son las partes de navegación de la aplicación. En este estado dejamos de componer componentes y comenzamos a establecer su contexto. Además, las pantallas crean relaciones entre los organismos y otros componentes a través de posiciones, ubicaciones.