<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/portada-oscuro.png">
  <img src="docs/readme/portada-claro.png" width="100%" alt="Agroambientales · Piscicultura comunitaria en El Bagre, Antioquia. Una productora alimenta a los peces desde un muelle.">
</picture>

<h1 align="center">¿Qué ofrece Agroambientales?</h1>

<p align="center">El sitio presenta a una asociación de mujeres de El Bagre, Antioquia, que impulsa la economía familiar con la cría de cachamas. Su catálogo también muestra tilapia y mojarra.</p>

<p align="center"><a href="#del-trazo-al-código">Concepto</a> &nbsp; · &nbsp; <a href="#versión-actual">Estado</a> &nbsp; · &nbsp; <a href="#prueba-local">Prueba local</a> &nbsp; · &nbsp; <a href="#código">Código</a></p>

**Estado del proyecto** · Sitio informativo de una sola página. Se puede recorrer el catálogo y abrir sus fotografías. Faltan archivos de estilo y la conexión del formulario a un servicio de envío.

**Mi aporte** · Organicé la presentación de la asociación, el catálogo y el contacto en una misma página. Enlacé las fotografías de cada producto con la galería y configuré la navegación entre secciones.

## Del trazo al código

Quien busca una fotografía de la cachama puede ir directamente a **Productos** desde el menú. El enlace apunta a `#service`, la sección del catálogo. Al seleccionar el nombre del producto, la galería carga una imagen de mayor tamaño.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/boceto-oscuro.png">
  <img src="docs/readme/boceto-claro.png" width="100%" alt="Boceto de navegación desde Inicio hasta Productos y la fotografía de Cachama.">
</picture>

En la primera ficha, la miniatura mide **347 × 184 píxeles**. El enlace de texto «Cachama» abre la [fotografía de 1041 × 552 píxeles](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/blob/d19cfc26530cc921dc938431aba7a37d07df4d69/images/cachamaG.jpg). Así se puede ver el detalle del producto sin cargar la imagen grande en el listado inicial.

## Versión actual

| Sección | Qué se puede comprobar |
| --- | --- |
| Quiénes somos | El menú lleva a la historia, la misión y la visión. Hay datos provisionales en la historia. |
| Productos | Seis fichas muestran tres variedades. Hay entradas repetidas y la última etiqueta dice «Machama» en lugar de «Cachama». |
| Contacto | Se muestran los campos del formulario. El repositorio no incluye un servicio que entregue los mensajes. |

<details>
<summary><strong>Ver el catálogo en la versión actual</strong></summary>

Esta captura muestra las tres primeras fichas de la [versión revisada](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/tree/d19cfc26530cc921dc938431aba7a37d07df4d69), abierta en local sin recursos externos. La portada y el boceto son ilustraciones del README.

![Catálogo local con las fotografías y los enlaces de cachama, tilapia y mojarra](docs/readme/sitio-actual.png)

</details>

## Prueba local

Con Git y un navegador, descarga el proyecto y abre `index.html`. Puedes hacer esta prueba sin conexión después de clonar el repositorio.

```sh
git clone https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales.git
cd ProyectoWeb_Asoagroambientales
```

1. Comprueba que los enlaces **Quiénes Somos** y **Contacto** llevan a las secciones `#about` y `#contact`.
2. Selecciona **Productos** en el menú. La dirección debe terminar en `#service`.
3. Busca la primera ficha y pulsa el texto **Cachama** para cargar `cachamaG.jpg`.

**Estilos pendientes** · La página [enlaza cuatro hojas de estilo locales](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/blob/d19cfc26530cc921dc938431aba7a37d07df4d69/index.html#L12-L16) que faltan en la carpeta `css/`. Son `bootstrap.min.css`, `style.css`, `responsive.css` y `jquery.mCustomScrollbar.min.css`. Por eso la copia local muestra el contenido con formato parcial.

## Código

- [Menú en HTML](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/blob/d19cfc26530cc921dc938431aba7a37d07df4d69/index.html#L39-L46) con enlaces internos a cada sección.
- [Catálogo de productos](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/blob/d19cfc26530cc921dc938431aba7a37d07df4d69/index.html#L142-L226) con las miniaturas y los enlaces a las fotografías.
- [Galería con jQuery y Fancybox](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/blob/d19cfc26530cc921dc938431aba7a37d07df4d69/index.html#L322-L346) y [opciones de visualización](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/blob/d19cfc26530cc921dc938431aba7a37d07df4d69/js/custom.js#L343-L350).
- [Formulario de contacto](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/blob/d19cfc26530cc921dc938431aba7a37d07df4d69/index.html#L233-L266) con campos para nombre, celular, correo y mensaje.

## Créditos

Desarrollo web de [FARGOZCreativo](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/blob/d19cfc26530cc921dc938431aba7a37d07df4d69/index.html#L314-L317) para Agroambientales. El sitio incorpora [Bootstrap](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/blob/d19cfc26530cc921dc938431aba7a37d07df4d69/js/bootstrap.bundle.min.js#L1-L5), [jQuery](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/blob/d19cfc26530cc921dc938431aba7a37d07df4d69/js/jquery-3.0.0.min.js#L1) y [Fancybox](https://github.com/FARGOZ/ProyectoWeb_Asoagroambientales/blob/d19cfc26530cc921dc938431aba7a37d07df4d69/js/plugin.js#L460-L470).

---

<p align="center">
  <a href="https://github.com/FARGOZ"><img src="docs/readme/fargoz.jpg" width="78" height="78" alt="Firma de FARGOZ"></a>
</p>
<p align="center">
  <strong>Farley Giovanni González Londoño</strong><br>
  Ingeniería de sistemas y diseño gráfico · Colombia<br>
  <a href="https://github.com/FARGOZ">GitHub</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/fargoz/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.behance.net/FARGOZ">Behance</a>
</p>
