# app-libros_html-daw

Aplicación web estática sencilla que muestra un listado de libros recomendados (título, autor y género). Su diseño gráfico está inspirado en una biblioteca, con una ilustración SVG local y una hoja de estilos adaptable.

El proyecto tiene fines didácticos y está pensado como una primera práctica de despliegue web, antes de trabajar con aplicaciones dinámicas, ficheros de datos o bases de datos.

## Tecnologías

- HTML5
- CSS3
- SVG

No requiere JavaScript, PHP, base de datos, lenguajes de servidor ni dependencias externas.

## Estructura del proyecto

```text
app-libros_html-daw/
├── README.md
├── index.html
├── css/
│   └── styles.css
└── img/
    └── libros.svg
```

## Despliegue

Copia **todo el contenido del proyecto**, conservando la estructura de carpetas, en el directorio público del servidor o servicio de alojamiento utilizado (Apache, Nginx o un servicio de alojamiento estático).

El documento inicial es `index.html`. Utiliza rutas relativas para cargar los recursos:

```text
css/styles.css
img/libros.svg
```

Por este motivo, es importante mantener la estructura de directorios durante el despliegue.

También se puede abrir directamente `index.html` en un navegador para comprobar el diseño antes de desplegarlo. Después del despliegue, comprueba el acceso mediante HTTP y que se cargan la hoja de estilos y la ilustración.

## Objetivo didáctico

Esta versión permite practicar conceptos básicos como:

- Estructura de una aplicación web estática.
- Despliegue de varios archivos y directorios.
- Uso de `index.html` como documento inicial.
- Uso de hojas de estilo externas.
- Uso de imágenes SVG como recursos estáticos.
- Rutas relativas entre archivos.
- Diferencia entre el documento HTML y sus recursos estáticos.
- Acceso a una aplicación mediante HTTP.

Los cinco registros y el contador se encuentran escritos directamente en el HTML; no se generan dinámicamente.
