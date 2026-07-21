# Proyecto SASS

## Descripción

Este proyecto fue realizado para practicar el uso de SASS como preprocesador de CSS.

El objetivo es mejorar la organización del código utilizando variables, archivos parciales, nesting y mixins para crear estilos más reutilizables y fáciles de mantener.


## Tecnologías utilizadas

- HTML5
- CSS3
- SASS
- Node.js


# Estructura del proyecto

```
T1 Proyecto-SASS

├── index.html

├── css

│   └── styles.css

├── scss

│   ├── _variables.scss

│   ├── _mixins.scss

│   └── styles.scss

└── package.json
```


# ¿Qué es SASS?

SASS es un preprocesador de CSS que permite escribir estilos de una forma más organizada.

Permite utilizar:

- Variables
- Mixins
- Anidación de selectores
- Organización mediante archivos parciales


# Variables en SASS

Las variables permiten guardar valores que se utilizan varias veces.

Ejemplo usando CSS tradicional:

```css
.button {
    background-color: #3498db;
    padding: 16px;
}
```

El problema es que si queremos cambiar el color debemos modificar todos los lugares donde aparece.


Con SASS:

```scss
$color-primario: #3498db;

.button {
    background-color: $color-primario;
}
```

Ahora solamente modificamos la variable y todos los elementos se actualizan.


# Nesting (anidación)

SASS permite organizar los estilos dentro de otros selectores.

Ejemplo:

```scss
.card {

    .title {

        font-size: 20px;

    }

}
```

Esto mejora la lectura y mantiene una relación clara entre los elementos.


# Mixins

Los mixins permiten crear bloques de código reutilizables.

Ejemplo:

```scss
@mixin boton-estilo($color){

    background-color:$color;

    padding:16px;

}
```

Luego pueden utilizarse en diferentes componentes evitando repetir código.


# Compilación de SASS

Para transformar los archivos SCSS en CSS se utiliza Sass junto con Node.js.


Instalación:

```
npm install -g sass
```


Compilación manual:

```
sass scss/styles.scss css/styles.css
```


Compilación automática:

```
sass --watch scss/styles.scss css/styles.css
```


También se pueden ejecutar los comandos mediante npm:

```
npm run sass
```

o

```
npm run watch
```


# Beneficios de utilizar SASS

- Código CSS más organizado.
- Mayor reutilización de estilos.
- Facilidad para modificar diseños completos.
- Mejor mantenimiento en proyectos grandes.
- Permite trabajar con una arquitectura más profesional.