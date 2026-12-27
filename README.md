<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/0GMou/platform/main/docs/images/catalog-small.svg">
  <img src="https://raw.githubusercontent.com/0GMou/platform/main/docs/images/catalog.svg" alt="Choose what to learn. Complete courses, with theory, labs and mock exams" width="100%">
</picture>

# The catalog of 0GMou

**[The application](https://github.com/0GMou/platform)** · [The standard](https://github.com/0GMou/standard) · [Author guide](https://github.com/0GMou/standard/blob/main/author-kit/guide.md) · [Español](README.es.md)

</div>

## Use it

No certification has been published yet. They will appear here and in the application.

In the application, open **Catalog** and install the certification that you want. If this catalog is not there, choose **Link a catalog** and enter:

```text
https://github.com/0GMou/certs
```

## Publish your own

This is one more catalog. With the same [standard](https://github.com/0GMou/standard) you can create yours in a folder or in a GitHub repository, and it is linked in the application in the same way. The [author guide](https://github.com/0GMou/standard/blob/main/author-kit/guide.md) explains each step, also with an AI.

## Propose a change

Corrections and complete, original courses are accepted. Real exam questions, or material that you have no right to share, are not. Before you begin, read the [contribution rules](https://github.com/0GMou/platform/blob/main/CONTRIBUTING.md). Contributors assign the rights over what they contribute, with [an agreement](https://github.com/0GMou/platform/blob/main/AGREEMENT.md) that is signed in the pull request itself.

You need the [validator](https://github.com/0GMou/standard#validator), which also checks every pull request:

```sh
validator new certifications/<id>     # creates one from the empty template
validator check certifications/<id>   # checks it
validator index .                     # updates index.json
```

Security problems are reported [in private](https://github.com/0GMou/platform/blob/main/SECURITY.md).

## License

[GNU AGPL 3.0](LICENSE).

The names of products and brands belong to their owners. This catalog is not affiliated with any of them or endorsed by them.
