# Integración Continua
La Integración Continua (CI, por sus siglas en inglés, Continuous Integration) es una práctica de desarrollo de software que consiste en combinar de manera frecuente y automatizada los cambios realizados por múltiples desarrolladores en un repositorio compartido. El objetivo principal de la integración continua es detectar y resolver problemas de manera temprana, mejorando así la calidad del software y acelerando el ciclo de entrega.

En este texto se explica como implementar un pipeline de CI básico para compilar el código, testearlo y subir su binario comprimido correspondiente como una release del mismo, listo para ser desplegado en un server. La utilización de estos métodos también garantiza la relación directa entre un artefacto compilado y su versión de código.

# Implementación con GitHub Actions
Las Github Actions son un conjunto de carácterísticas de automatización integradas a la plataforma Github, el uso de las mismas está incluido en todos los tipos de licencias de Github incluida la Free. Dichas herramientas están destinadas aautomatizar flujos de trabajo y tareas diversas durante el ciclo de vida del desarollo.
Por estas razones se elige para realizar la automatización de la compilación y el release del software.

## Pipeline de compilacion y Release.
Para realizar una automatización, simplemente se debe crear la estrucutra de carpetas .github/workflow en la raiz del repositorio, y luego colocar un archivo .yml con los pasos de automatización deseados. PAra el caso del microservicio de transferencias, se utilizará el siguiente:

```yaml
name: Transferencias Deployment Pipeline

on:
  push:
    branches:
      - main

jobs:
  build-project:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
        with:
          fetch-depth: 0
      - name: Setup .NET
        uses: actions/setup-dotnet@v1
        with:
          dotnet-version: 6.0.x
      - name: Restaurar dependencias
        run: dotnet restore
      - name: Build
        run: dotnet build --no-restore
      - name: Test
        run: dotnet test --no-build --verbosity normal
      - name: Publish de servicio
        run: dotnet publish Transferencias.Web.Api/Transferencias.Web.Api.csproj -c Release -o publish
      - name: Subir compilado
        uses: actions/upload-artifact@v3
        with:
          name: release
          path: |
            publish/**
            !publish/runtimes/**

  release-project:
    name: Release project
    runs-on: ubuntu-latest
    needs: build-project
    steps:
      - name: Descarga de artifact
        uses: actions/download-artifact@v3
        with:
          name: release
      - name: Compresion de artifact
        uses: thedoctor0/zip-release@master
        with:
          filename: build.zip
      - name: Creacion de Github release
        id: nueva-release
        uses: actions/create-release@v1
        env:
          GITHUB_TOKEN: ${{ secrets.TOKEN_PARA_RELEASE }}
        with: 
          tag_name: Transferencias-${{ github.run_number }}
          release_name: Transferencias Release 1.0.${{ github.run_number }} 
      - name: Subida de assets
        uses: actions/upload-release-asset@v1
        env:
          GITHUB_TOKEN: ${{ secrets.TOKEN_PARA_RELEASE }}
        with:
          upload_url: ${{ steps.nueva-release.outputs.upload_url }}
          asset_path: ./build.zip
          asset_name: transferencias-build-v1.0.${{ github.run_number }}.zip
          asset_content_type: application/zip          
```
El mismo puede encontrarse en la carpeta .github/workflows del repositorio

### Secciones del archivo .yml