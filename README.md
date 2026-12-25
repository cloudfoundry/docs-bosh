General documentation for [BOSH](https://bosh.io/). We render these docs with [zensical](https://zensical.org/) using a [slightly-adapted](theme) [classic](https://zensical.org/docs/compatibility/mkdocs/migration/?h=classic#theme-variant) theme, and you can find a rendered version of these docs at [bosh.io/docs](https://bosh.io/docs/).

## Production
Commits made to the `main` branch trigger documentation publication.

## Development

For local development:

  * Clone this repo.
  * Initialize the submodule (external/bpm-release).
  * Use [Docker](https://docs.docker.com/install/) start a local server.

```shell
git clone https://github.com/cloudfoundry/docs-bosh.git
cd docs-bosh

git submodule update --init --recursive

# for quick development reloads  
docker run --rm -it -p 8000:8000 -v "${PWD}:/docs"\
 zensical/zensical:0.1.8 \
 -- serve --dev-addr=0.0.0.0:8000
```

You can then make changes in a text editor, and refresh in a local browser at <http://localhost:8000/>.
