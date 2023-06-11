# El lenguaje de marcación de hipertexto
Antes de comenzar con este apartado, vamos a volver un poco en la historia por allá por 1980. Sí... es mucho tiempo :)

En aquel entonces el Internet no se parecía a lo que conocemos actualmente. Su finalidad estaba principalmente centrada en la divulgación científica. Eran las universidades y centros tecnológicos los que compartían el conocimiento usando estrategias poco sofisticadas. La mayor parte de ellas tenía relación con leer textos con nulo formato. No existían los buscadores, casi todo funcionaba por direccionamiento IP.

Entonces Tim Berners-Lee, un investigador del CERN (Organización Europea para la Investigación Nuclear) propuso un nuevo sistema para compartir textos. A este sistema se le llamo "Hipertexto". Los documentos que usaban dicho sistema podrían contener formato mínimo, tal como estamos acostumbrados a ver en un programa como Microsoft Word, o Apple Pages.

Tenía títulos en diferentes niveles, listas con viñetas, listas numeradas, párrafos, separadores lineales, enlaces, tablas, negritas, cursivas, subíndices, superíndices, fuentes, entre otros.

```html
<html>
    <head>
        <title>Mi documento HTML</title>
    </head>
    <body>
        <h1>Título de mi documento</h1>
        <p>Este es un párrafo de mi documento que tiene <b>negrita</b> y <i>cursiva</i></p>
    </body>
</html>
```
Como puede apreciarse en el ejemplo anterior, existe un conjunto de elementos "raros" que están encerrados entre los símbolos de "menor que" y "mayor que". A cada uno de estos elementos se le conoce como **tag**. Ahora, los tags tienen elementos de inicio y elementos de fin. Así, como puede verse, se comienza definiendo ```html <html>``` y se termina el documento con ```html </html>```

Vale, ¡que algunas cosas ya vienen en inglés!

Lamento contarte que es necesario saber algunas cosas de inglés, pero sólo es un subconjunto del idioma, basta con entender su funcionalidad más allás de que sepamos cómo se pronuncian o se conjugan. No vamos a escribir cartas en inglés, eso es seguro :)

Te preguntarás, ¿qué tiene que ver todo esto con crear páginas web, con crear una aplicación que sea útil para un amigo, un familiar, un cliente?

En nuestra clase de historia, necesitamos traer a nuestra explicación al causante de la globalización. Cuando se creó el HTML, también aparecieron unas aplicaciones llamadas "navegadores". Pues en términos prácticos, permitían visualizar (navegar) los documentos que habían sido escritos en el formato de hipertexto. 

En la actualidad, tenemos muchos tipos de navegadores HTML como Google Chrome, Microsoft Edge, Safari, Opera, Mozilla Firefox, y otros más.

Vuelvo a la pregunta sin responder. Es necesario que sepamos HTML porque es todo lo que el navegador comprende. Con PHP nosotros lo que enviamos al navegador del cliente sólo es HTML.

Ahondaremos lo que tiene que ver con PHP en el apartado respectivo, pero por ahora nos quedaremos con la idea de que enviamos documentos de hipertexto, con más o menos formato, con colores, imáges, videos, música, de acuerdo a lo que nuestra aplicación deba proveer a los navegantes, a los usuarios de la misma.

El diseño de cada uno de los documentos que enviamos a los usuarios podemos pensarlo como si fuera una maqueta. Tiene formas, colores, ubicaciones, particularidades, utilidades. Por ejemplo en un documento como el inicio del buscador Google tenemos en la parte superior un grupo de enlaces.
Luego tenemos una imagen que identifica el logo de Google en el centro del documento.
Bajo el logo está una entrada de texto (lo que conoceremos luego como formulario)
Posteriormente hay dos botones, que son los encargados de enviar el formulario como consulta al servidor de Google para buscar aquello que nosotros esperamos encontrar.
Hay luego un texto informativo, y finalmente, en la parte inferior (algo como el pié del documento) otro conjunto de enlaces para diferentes acciones.

Si nunca te lo habías pensado, podríamos tener una versión bastante más rústica con algo como el ejemplo que se ve a continuación:
```html
<html>
    <head>
        <title>Google</title>
    </head>
    <body>
        <!-- grupo de enlaces inicial -->
        <a href="#">Gmail</a> <a href="#">Imágenes</a> <a href="#">Acceder</a>
        <!-- logo de google -->
        <img src="logo.png" alt="logo de google" />
        <!-- formulario de búsqueda -->
        <form action="buscar" method="post">
        <input type="text" name="texto_a_buscar" />
        <button type="submit">Buscar en Google</button>
        <button type="submit">Voy a tener suerte</button>
        </form>
        <!-- texto informativo -->
        <p>Ofrecido por Google en: English</p>
        <!-- enlaces del pie de página -->
        <a href="#">Sobre Google</a> <a href="#">Publicidad</a> <a href="#">Cómo funciona la búsqueda</a>
    </body>
</html>
```

Claramente es una versión bastante resumida, pero es una buena aproximación respecto de lo que hablamos como documento de hipertexto.


