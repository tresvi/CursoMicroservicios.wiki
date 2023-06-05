## Creación de Dockerfile
Como primer paso debe generarse la imagen de compilación del proyecto. Para esto, el proyecto necesitara su propio dockerfile. El mismo se encuentra a modo de ejemplo para el proyecto Transferencias.Web.Api

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:6.0 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
WORKDIR /src
COPY ["Transferencias.Web.Api/Transferencias.Web.Api.csproj", "Transferencias.Web.Api/"]
RUN dotnet restore "Transferencias.Web.Api/Transferencias.Web.Api.csproj"
COPY . .
WORKDIR "/src/Transferencias.Web.Api"
RUN dotnet build "Transferencias.Web.Api.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "Transferencias.Web.Api.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Transferencias.Web.Api.dll"]
```

Dicha archivo realizará una compilación multistage de la aplicación. En el pueden notarse 4 distintos "párrafos" o bloques. 
* El segundo refiere a un contenedor que solo contiene el SDK (herramientas de compilación de .NET 6). Mediante el comando **dotnet restore** se encarga de realizar la restauración de los paquetes y posteriormente con **dotnet build** de la compilación del mismo. 
* El tercero se encaga de hacer el "publish" (proceso que recopila todos los archivos necesarios para que la aplicación web pueda correr y los almacena en una sola carpeta para hacerla autocontenida). 
* Finalmente el ultimo bloque, se encarga de copiarlo a un contenedor que contiene unicamente el runtime de .NET 6 (sin el SDK para hacer una imagen mas liviana).

El contenido mostrado anteriormente, deberá ser guardado en un archivo llamado Dockerfile sin extensión en la carpeta donde se encuentra el archivo del proyector de transferencias. En nuestro repo sería la ubicación del Transferencas.Web.Api.csproj

## Compilación de la imagen y ejecución
Una vez que el proyecto tiene su archivo Dockerfile, abrir una consola de Powershell, dirigirse a la **carpeta de la solución** (no a la del proyecto) y ejecutar el siguiente comando docker build para compilar la imagen:

**docker build -t NombreDeLaImagen:NroVersion ./ -f "PathRelativoAlDockerFile"**

En nuestro caso quedaría:
```powershell
docker build -t transferenciaswebapi:latest ./ -f "Transferencias.Web.Api//Dockerfile"
```
Una vez finalizada la compilación (puede tardar unos minutos solo la primera vez), proceder a ejecutarla en un contenedor con el comando run:
```powershell
docker run -d -p 6010:80 transferenciaswebapi:latest
```
Luego de unos instantes, la misma debería haber levantado sin problemas. Para comprobarlo, abrir un browser y dirigirse [http://localhost:6010/swagger/index.html](http://localhost:6010/swagger/index.html) donde se podrá acceder al swagger de la aplicación (los metodos que acceden a la D.B. no funcionaran, porque la base no fue containerizada).

## Subir la imagen al repositorio Docker Hub
Como primer paso, se deberá ingresar a [https://hub.docker.com/](https://hub.docker.com/). Si no se posee una cuenta, crear una, luego loguearse con la misma.
Para poder subir la imagen al repositorio de docker, primero debe "taggearse" la imagen con el comando "docker tag":
**docker tag miImagen:nroVersion nombreDeUsuario/miImagen:nroVersion**
En nuestro caso quedaría:
```powershell
docker tag transferenciaswebapi:latest SU_USUARIO_DOCKER/transferenciaswebapi:latest
```
Una vez taggeada la imagen, se podrá subir al repositorio con el siguiente comando:
```powershell
docker push SU_USUARIO_DOCKER/transferenciaswebapi:latest
```
NOTA: Tanto los tags y referencias a Nro. de Versión de los comandos docker deben ser en letras minúsculas sin caracteres especiales.

## Agregado de archivo .dockerignore
Adicionalmente, siempre se recomienda agregar el archivo .dockerignore. Una copia del mismo puede ser tomada de aqui: [.dockerignore](https://github.com/tresvi/CursoMicroservicios/blob/main/.dockerignore). El mismo detalla los archivos que no deben incluirse en los armados de las imagenes, ya que incrementarían el peso de la misma de forma innecesaria. En este este deberá ser copiado en la carpta donde se encuentra el archivo de la solución ".sln"

## Código de ejemplo
En el código del [presente repositorio](https://github.com/tresvi/CursoMicroservicios), se encuentran los proyectos de Api Clientes y Api Transferencias actualizados con el Dockerfile correspondiente.


