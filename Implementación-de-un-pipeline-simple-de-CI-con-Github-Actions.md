# Integración Continua
La Integración Continua (CI, por sus siglas en inglés, Continuous Integration) es una práctica de desarrollo de software que consiste en combinar de manera frecuente y automatizada los cambios realizados por múltiples desarrolladores en un repositorio compartido. El objetivo principal de la integración continua es detectar y resolver problemas de manera temprana, mejorando así la calidad del software y acelerando el ciclo de entrega.

En este texto se explica como implementar un pipeline de CI básico para compilar el código, testearlo y subir su binario comprimido correspondiente como una release del mismo, listo para ser desplegado en un server. La utilización de estos métodos también garantiza la relación directa entre un artefacto compilado y su versión de código.

# Implementación con GitHub Actions
Las Github Actions son un conjunto de carácterísticas de automatización integradas a la plataforma Github, el uso de las mismas está incluido en todos los tipos de licencias de Github incluida la Free. Dichas herramientas están destinadas aautomatizar flujos de trabajo y tareas diversas durante el ciclo de vida del desarollo.
Por estas razones se elige para realizar la automatización de la compilación y el release del software.

## Pipeline de compilacion y Release.
Para realizar una automatización, simplemente se debe crear la estrucutra de carpetas **.github/workflows** en la raiz del repositorio, y luego colocar un archivo .yml con los pasos de automatización deseados. PAra el caso del microservicio de transferencias, se utilizará el siguiente:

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
      - uses: actions/checkout@v4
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
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with: 
          tag_name: Transferencias-${{ github.run_number }}
          release_name: Transferencias Release 1.0.${{ github.run_number }} 
      - name: Subida de assets
        uses: actions/upload-release-asset@v1
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          upload_url: ${{ steps.nueva-release.outputs.upload_url }}
          asset_path: ./build.zip
          asset_name: transferencias-build-v1.0.${{ github.run_number }}.zip
          asset_content_type: application/zip            
```
El mismo puede encontrarse en la carpeta .github/workflows del repositorio

## Secciones del archivo .yml
* Calve **name**: Indica el nombre del pipeline
* Sección **on**: Indica los eventos ante los cuales se debe ejecutar el contenido del archivo. En este caso, se realizará cuando se haga un push a la rama "main"
* Sección **jobs**. Contiene los "Jobs" a realizarse. En este caso son 2, el de compilación llamado **"build-project"** y el de release llamado **"release-project"**

#### Sección **"build-project"**
Se encarga de realizar la compilacion de la aplicación.
* **runs-on**: Indica el tipo de sistema operativo que tendrá el contenedor donde se ejecutará el job. En este caso se elige ubuntu en su ultima versión. (se recomienda siempre especificar una puntual)
* Colección **steps**: En esta sección se colocarán todos los pasos que debe ejecutar el job.
* Paso **- uses: actions/checkout@v2**: Este tipo de tarea, corresponde a una action predefinida llamada [actions/setup-dotnet](https://github.com/actions/checkout/tree/v2/) que se encarga de copiar el codigo fuente del repositorio al contenedor del job
* Paso **- name: Setup .NET**: Por medio de la action predefinida [actions/setup-dotnet](https://github.com/actions/setup-dotnet/tree/v1/), instalada el SDK de .NET 6.0.x siendo x la ultima sub version disponible.
* Paso **- name: Restaurar dependencias**: Ejecuta el comando de consola _dotnet restore_ en el contenedor, lo que realiza la restauracion de los paquetes nuget que el proyecto pudiera tener.
* Paso **- name: Build**: Ejecuta el comando de consola _dotnet build --no-restore_ dentro del contenedor, el cual compilará al proyecto
* Paso **- name: Test**: Ejecuta el comando de consola _dotnet test --no-build --verbosity normal_ el cual ejecutará Test unitarios/ eintegración en caso de haberlos.
* Paso **- name: Publish de servicio**: Ejecuta el comando para embalar todo el proyecto en una carpeta con todas sus dependenciaas.
* Paso **- name: Subir compilado**: Por medio de la action [actions/upload-artifact](https://github.com/actions/upload-artifact/tree/v3/) subirá la aplicación recien publicada ("artefacto") a una carpeta temporal (por default dura 90 dias) para que el siguiente Job pueda tomarla.


#### Sección **"release-project"**
Se encarga de realizar la publicación del compilado en la sección [Release](https://github.com/tresvi/CursoMicroservicios/releases) del repositorio correspondiente.
* **runs-on**: Indica el tipo de sistema operativo que tendrá el contenedor donde se ejecutará el job. En este caso se elige ubuntu en su ultima versión.
* **needs: build-project**: Indica que para que este job se ejecute, primero debe haber finalizado el de build-project
* Colección **steps**: En esta sección se colocarán todos los pasos que debe ejecutar el job.
* Paso **- uses: actions/download-artifact@v3**: Utiliza la action [actions/setup-dotnet](https://github.com/actions/download-artifact/tree/v3/) la cual  desacarga una copia del artefacto de la carpeta temporal (subido al final del job de compilacion).
* Paso **- name: Compresion de artifact**: Comprimo el artefacto usando la action [thedoctor0/zip-release](https://github.com/thedoctor0/zip-release/tree/master/) 
* Paso **- name: Creacion de Github release**: Crea una release en la sección de Releases del repositorio usando el action [actions/create-release](https://github.com/actions/create-release/tree/v1/). Dicha action necesitará un token de seguridad para realizar cambios sobre el repositorio, **pero el mismo no sera necesario definirlo, ya la action se encarga de tramitarlo internamente con la api**. Tambien en ella, se le debe definir el nombre del Release,  en este ejemplo dado que es muy simple se genera un numero de version aprovechando la variable global que contiene la cantidad de ejecuciones del pipeline. En una situación real, se recomienda usar un esquma como gitflow github version.
También se le define un id, para poder referenciarlo en el próximo paso.
* Paso **- name: Subida de assets**: Sube el ensamblado final comprimido al espacio de release recién creado utilizando la action [actions/upload-release-asset](https://github.com/actions/upload-release-asset/tree/v1/). Esta action necesita de la URL del release creado, y un token de seguridad, ya que subirá el archivo al espcio de la release antes creado. Este token puede ser un PAT comun, o como en este caso el GITHUB_TOKEN, el cual es un token que se crea automaticamente al iniciar el JOB y se destruye al terminar el mismo.

La lista completa de Github Actions puede verse [aquí](https://github.com/actions)

## GITHUB_TOKEN
Es un Token será necesario para algunas action que necesitan modificar el repositorio. Si bien en su lugar `puede usarse un Personal Access Token (PAT), se recomienda utilizar el GITHUB_TOKEN, el cual se crea automaticamente al iniciar el job y luego se destruye, de esta manera, siendo mucho mas seguro que un PAT tradicional, el cual podria ser robado y representaria un expuesto de seguridad. En este caso, podemos ver que se utiliza en el Step **Subida de Assets** en la linea **GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}**. Para poder utilizarlo en esta tarea, hay que revisar que se encuntre habilitado el permiso de escritura del mismo. Para esto dirigirse a Settings/Actions/General (como se indica en la imagen).
<br>
![Secrets](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/GITHUB_TOKEN_Paso1.png)
<br><br><br>
Verificar que se encuentre habilitada la opción **"Read and Write Permissions"**
<br><br><br>
![Secrets](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/GITHUB_TOKEN_Paso3.png)

# Ejecución del pipeline
Al hacer un push a la rama main el pipeline se ejecutará automáticamente, pudiendose ver en tiempo real el estado del mismo en el tab action dentro del repo, seleccionando el pipeline correspondiente.
<br>
![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/CI_Jobs.png)

Si se elige el paso correspondiente, se mostrará el detalle de cada paso con lo impreso por consola por los procesos en ejecución.
<br>
![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/CI_Run_Job.png)
<br>
Si no hubo ningun fallo en el pipeline, si nos dirigimos a la sección Releases del repositorio.
<br>  
![Seccion Releases](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/CI_Cuadro_Releases.png)
<br>
Aquí podremos ver la nueva relese con la fecha reciente y un link para bajar tanto los binarios como el codigo fuente correspondiente.
<br>  
![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/CI_Seccion_Releases.png)



      