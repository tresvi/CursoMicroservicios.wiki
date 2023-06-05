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

Dicha archivo realizará una compílación multistage de la aplicación. En el pueden notarse 3 distintos "párrafos" o bloques. 
* El primero solo contiene el SDK (herramientas de compilación de .NET 6). Mediante el comando **dotnet restore** se encarga de realizar la restauración de los paquetes y la compilación del mismo. 
* El segundo se encaga de hacer el "publish" (proceso que recopila todos los archivos necesarios para que la aplicación web pueda correr y los almacena en una sola carpeta para hacerla autocontenida). 
* Finalmente el ultimo bloque, se encarga de copiarlo a un contenedor que contiene unicamente el runtime (sin el SDK para hacer una imagen mas liviana).

El contenido mostrado anteriormente, deberá ser guardado en un archivo llamado Dockerfile sin extensión (el mismo podría tenerla, pero los comandos de este ejemplo ) en la carpeta donde se encuentra el archivo del proyector de transferencias. En nuestro repo sería la ubicación del Transferencas.Web.Api.csproj

## Compilación de la imagen
Una vez que el proyecto tiene
Una vez que el archivo 