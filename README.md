# Siont

![tests](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/siontcms/siontcms/main/badges/tests.json) ![coverage](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/siontcms/siontcms/main/badges/coverage.json) [![version](https://img.shields.io/docker/v/siontcms/siont?sort=semver)](https://hub.docker.com/r/siontcms/siont) [![npm](https://img.shields.io/npm/v/@siont/client)](https://www.npmjs.com/package/@siont/client) [![pulls](https://img.shields.io/docker/pulls/siontcms/siont)](https://hub.docker.com/r/siontcms/siont)

Siont is a headless CMS you host yourself, built for developers and teams who deliver content to websites and apps. Content lives in trees, and people and AI agents work through the same typed interfaces.

## Quick start

Try Siont on your machine with [Docker](https://www.docker.com), without a database:

```bash
docker run -d --name siont -v siont:/data -p 3000:3000 ghcr.io/siontcms/siont:1
```

Read the setup code with `docker logs siont`, open http://localhost:3000 and enter it in the setup wizard. More in [Run Siont locally](https://siont.dev/docs/getting-started/run-locally).

To run Siont with Postgres and Docker Compose, and for backups, updates and HTTPS, see [Deploy Siont](https://siont.dev/docs/self-hosting/deploy/overview).

## Docs

The documentation is at [siont.dev/docs](https://siont.dev/docs). Start with [Your first project](https://siont.dev/docs/getting-started/first-project).

## Editions

Siont comes in three editions: Community, Pro and Agency. Community runs without a license key, Pro and Agency need one. What each edition includes is on [Pricing](https://siont.dev/pricing).

## Questions and bugs

Open an issue in this repository for questions, bugs and feature requests. We help as best we can, but there is no claim to support and no guaranteed response time.

Pull requests aren't accepted: the source code of Siont is private, so this repository holds no code.

## License

Siont is licensed under the Elastic License 2.0 (ELv2). `@siont/client` and the code examples in the documentation are MIT. See [License](https://siont.dev/docs/reference/license).
