<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/0GMou/platform/main/docs/images/catalog-small.es.svg">
  <img src="https://raw.githubusercontent.com/0GMou/platform/main/docs/images/catalog.es.svg" alt="Elige qué quieres aprender. Cursos completos, con teoría, laboratorios y simulacros" width="100%">
</picture>

# El catálogo de 0GMou

**[La aplicación](https://github.com/0GMou/platform/blob/main/README.es.md)** · [El estándar](https://github.com/0GMou/standard/blob/main/README.es.md) · [Guía del autor](https://github.com/0GMou/standard/blob/main/author-kit/guide.es.md) · [English](README.md)

</div>

## Usarlo

Todavía no hay ninguna certificación publicada. Aparecerán aquí y en la aplicación.

En la aplicación, abre **Catálogo** e instala la certificación que quieras. Si este catálogo no aparece, elige **Vincular un catálogo** y escribe:

```text
https://github.com/0GMou/certs
```

## Publicar el tuyo

Este es un catálogo más. Con el mismo [estándar](https://github.com/0GMou/standard/blob/main/README.es.md) puedes crear el tuyo en una carpeta o en un repositorio de GitHub, y se vincula en la aplicación de la misma forma. La [guía del autor](https://github.com/0GMou/standard/blob/main/author-kit/guide.es.md) explica cada paso, también con una IA.

## Proponer un cambio

Se admiten correcciones y cursos completos y originales. No se admiten preguntas reales de examen ni material que no tengas derecho a compartir. Antes de empezar, lee las [normas de contribución](https://github.com/0GMou/platform/blob/main/CONTRIBUTING.md). Quien contribuye cede los derechos sobre lo que aporta, con [un acuerdo](https://github.com/0GMou/platform/blob/main/AGREEMENT.es.md) que se firma en la propia pull request.

Necesitas el [validador](https://github.com/0GMou/standard/blob/main/README.es.md#validador), que también revisa cada propuesta en GitHub:

```sh
validator new certifications/<id>                   # crea una desde la plantilla vacía
validator check certifications/<id> --language es   # la revisa
validator index .                                   # actualiza index.json
```

Los fallos de seguridad se comunican [en privado](https://github.com/0GMou/platform/blob/main/SECURITY.md).

## Licencia

[GNU AGPL 3.0](LICENSE).

Los nombres de productos y marcas son de sus dueños. Este catálogo no está afiliado a ninguno de ellos ni cuenta con su respaldo.
