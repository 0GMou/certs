<div align="center">

<img src="https://raw.githubusercontent.com/0GMou/platform/main/brand/banner.svg" alt="" width="100%">

# The official catalog

The certifications that the application offers from the start.<br>
Each one is a complete course, written in text files.

[![CI](https://img.shields.io/github/actions/workflow/status/0GMou/certs/ci.yml?branch=main&style=flat-square&label=tests&labelColor=181818)](https://github.com/0GMou/certs/actions/workflows/ci.yml?query=branch%3Amain)
[![License](https://img.shields.io/github/license/0GMou/certs?style=flat-square&label=license&labelColor=181818&color=d1121c)](LICENSE)

**English** · [Español](README.es.md)

[Add a certification](#add-a-certification) · [Author guide](https://github.com/0GMou/standard/blob/main/author-kit/guide.md) · [The application](https://github.com/0GMou/platform)

</div>

> [!NOTE]
> **The catalog is still empty**, and uses version 0.3 of the standard. To try the application in the meantime, link the fictional catalog of [mocks](https://github.com/0GMou/mocks).

## What belongs here

Complete and original courses about any certification. Real exam questions, or material that you have no right to share, are not accepted.

If you prefer to keep yours on your own, you do not need this repository: any folder or GitHub repository with the same format is linked in the application in the same way.

## Add a certification

You need the [validator](https://github.com/0GMou/standard#validator). The [author guide](https://github.com/0GMou/standard/blob/main/author-kit/guide.md) explains each step, also with an AI.

```sh
validator new certifications/<id>     # creates it from the empty template
validator check certifications/<id>   # checks it
validator index .                     # updates index.json
```

Every pull request is checked automatically.

## Contributing and security

See the [contribution rules](https://github.com/0GMou/platform/blob/main/CONTRIBUTING.md) and the [security policy](https://github.com/0GMou/platform/blob/main/SECURITY.md), shared by the four repositories of the project.

## License

[GNU AGPL 3.0](LICENSE).

The names of products and brands belong to their owners. This catalog is not affiliated with any of them or endorsed by them.
