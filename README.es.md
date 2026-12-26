# Certificaciones

[English](README.md)

El catálogo oficial de certificaciones para la [aplicación](https://github.com/0GMou/platform). Una certificación es un curso completo, escrito en el formato que define el [estándar](https://github.com/0GMou/standard).

**Estado:** el catálogo está vacío y usa la versión 0.3 del estándar.

## Añadir una certificación

Necesitas el [validador](https://github.com/0GMou/standard/blob/main/README.es.md#validador). La [guía del autor](https://github.com/0GMou/standard/blob/main/author-kit/guide.es.md) explica cada paso, también con una IA.

```sh
validator new certifications/<id>                   # la crea desde la plantilla vacía
validator check certifications/<id> --language es   # la revisa
validator index .                                   # actualiza index.json
```

Cada propuesta de cambio se revisa automáticamente.

## Contribuir y seguridad

Consulta las [normas de contribución](https://github.com/0GMou/platform/blob/main/CONTRIBUTING.md) y la [política de seguridad](https://github.com/0GMou/platform/blob/main/SECURITY.md), comunes a los cuatro repositorios del proyecto.

## Licencia

[GNU AGPL 3.0](LICENSE).

Los nombres de productos y marcas son de sus dueños. Este catálogo no está afiliado a ninguno de ellos ni cuenta con su respaldo.
