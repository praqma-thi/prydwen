# Prydwen

A small Jekyll site to serve as Prydwen's business card.

## Run locally with Docker

Build the image and start the Jekyll server:

```sh
docker build -t prydwen .
docker run --rm -p 4000:4000 -v "$PWD:/site" prydwen
```

Open [http://localhost:4000](http://localhost:4000).
