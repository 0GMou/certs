<div align="center">

<img src="https://raw.githubusercontent.com/0GMou/platform/main/brand/banner.svg" alt="" width="100%">

# El catálogo oficial

Las certificaciones que la aplicación ofrece desde el primer momento.<br>
Cada una es un curso completo, escrito en archivos de texto.

[![CI](https://img.shields.io/github/actions/workflow/status/0GMou/certs/ci.yml?branch=main&style=flat-square&label=pruebas&labelColor=181818)](https://github.com/0GMou/certs/actions/workflows/ci.yml?query=branch%3Amain)
[![Licencia](https://img.shields.io/github/license/0GMou/certs?style=flat-square&label=licencia&labelColor=181818&color=d1121c)](LICENSE)

[English](README.md) · **Español**

[Añadir una certificación](#añadir-una-certificación) · [Guía del autor](https://github.com/0GMou/standard/blob/main/author-kit/guide.es.md) · [La aplicación](https://github.com/0GMou/platform/blob/main/README.es.md)

</div>

> [!NOTE]
> **El catálogo todavía está vacío**, y usa la versión 0.3 del estándar. Para probar la aplicación mientras tanto, vincula el catálogo ficticio de [mocks](https://github.com/0GMou/mocks/blob/main/README.es.md).

## Qué cabe aquí

Cursos completos y originales sobre cualquier certificación. No se admiten preguntas reales de examen ni material que no tengas derecho a compartir.

Si prefieres llevar la tuya por tu cuenta, no necesitas este repositorio: cualquier carpeta o repositorio de GitHub con el mismo formato se vincula igual en la aplicación.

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
