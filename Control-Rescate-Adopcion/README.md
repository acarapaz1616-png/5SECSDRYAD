
# UI Kit - Control de Rescate y Adopción Animal

## Descripción

Este proyecto contiene una biblioteca de componentes visuales reutilizables (UI Kit), desarrollada con HTML5 y CSS3 puro para el sistema de Control de Rescate y Adopción Animal.

Su finalidad es mantener un diseño organizado, uniforme y fácil de utilizar en las diferentes páginas del sistema.

## Objetivo

Crear componentes visuales reutilizables que permitan mantener una misma línea gráfica, facilitar la navegación y mejorar la presentación de la información.

## Tecnologías utilizadas

- HTML5
- CSS3 puro
- Visual Studio Code
- Git y GitHub

## Componentes desarrollados

### 1. Botones
Se crearon tres estilos de botones:
- Botón primario.
- Botón secundario.
- Botón de peligro.

También incluyen efectos visuales al pasar el cursor y al recibir el foco.

### 2. Formularios
Se desarrollaron campos de texto y listas desplegables con bordes, espacios internos y efectos al seleccionarlos.

### 3. Tarjetas
Se crearon tarjetas para presentar información de los animales, utilizando sombras, bordes redondeados y una presentación ordenada.

### 4. Alertas y etiquetas
Se incorporaron etiquetas para identificar los niveles de urgencia:
- Alta.
- Media.
- Baja.

## Organización de archivos

- index.html: contiene la demostración de los componentes.
- style.css: contiene los estilos y las variables del sistema.
- README.md: contiene la documentación del proyecto.

## Cómo utilizar los componentes

Para utilizar los estilos, primero se debe conectar el archivo CSS en el documento HTML:

    <link rel="stylesheet" href="style.css">

Ejemplo de botón primario:

    <button class="btn btn-primario">
        Registrar rescate
    </button>

Ejemplo de campo de texto:

    <input type="text" class="form-control">

Ejemplo de tarjeta:

    <div class="card">
        <h3>Max</h3>
        <p>Perro en adopción</p>
    </div>

Ejemplo de etiqueta:

    <span class="badge badge-alta">
        Urgencia alta
    </span>

## Diseño adaptable y accesibilidad

Los componentes utilizan estilos de enfoque para facilitar la navegación mediante teclado. También se incorporó un diseño adaptable para mejorar su visualización en diferentes tamaños de pantalla.

## Autor

Anthony Carapaz

## Proyecto académico

Sistema de Control de Rescate y Adopción Animal.
