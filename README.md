# PetitPanier

Démonstration du cours Cloud et automatisation (IRIS, Mastère 1) : une page servie par nginx, construite, testée, scannée et publiée à chaque commit par GitHub Actions.

- `Dockerfile` : l'image, basée sur nginx non root, port 8080.
- `compose.yaml` : le lancement en local.
- `.github/workflows/ci.yml` : le pipeline.
