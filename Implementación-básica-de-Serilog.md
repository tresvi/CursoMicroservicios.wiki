## Paquetes necesarios para Serilog
Para la siguiente implementación (básica) de Serilog, serán necesario instalar los siguientes paquetes Nuget en el proyecto correspondiente:

* Serilog.AspNetCore
* Serilog.Enrichers.Environment
* Serilog.Sinks.File

## Implementación
### Código
En la clase program.cs, en algun lugar debajo de la creación del builder (luego de la linea  "var builder = WebApplication.CreateBuilder(args);" la cual es creada por default en la plantilla usada en para apis), colocar el siguiente codigo


```csharp
Log.Logger = new LoggerConfiguration()
                .ReadFrom.Configuration(builder.Configuration)
                .CreateLogger();

builder.Logging.ClearProviders();
builder.Logging.AddSerilog(Log.Logger);
```
La misma carga la sección de configuración de Serilog desde el archivo de configuración (ver proxima sección), crea el logger, limpia los provedores de log que vienen por default en el proyecto, y asocia una instancia general de Serilog al contenedor de dependencias de .NET.


### Configuración en archivo de configuiración appSettings.json
Dentro del archivo appSettings.json, agregar la siguiente sección, con cuidado de no romper la estructura json del mismo. Esta sección permite configurar los parámetros de logueo para que puedan ser cambiados sin necesidad de tocar codigo, lo que en un entorno que no fuese desarrollo conllevaría una nueva compilación y deploy.

```json
"Serilog": {

  "Using": [
    "Serilog.Sinks.File"
  ],

  "MinimumLevel": {
    "Default": "Information"
  },

  "WriteTo": [
    {
      "Name": "File",
      "Args": {
        "path": "C:\\logs\\Transferencias\\TransferenciasApi_log_.txt",
        "formatter": "Serilog.Formatting.Compact.CompactJsonFormatter,Serilog.Formatting.Compact",
        "outputTemplate": "{Timestamp:yyyy-MM-dd HH:mm:ss} [{Level}] {Message}{NewLine}{Exception}",
        "rollingInterval": "Day"
      }
    }
  ]
}
```

En dicha implementación se destacan rapidamente los siguientes parámetros:
* Using: Es una colección que permite declarar los "Sinks" que te utilizarán. Los sinks son los destinos de los logs, como por ejemplo, un archivo, imprimirlo por consola, o un sistema de gestion de logs remoto (como por ejemplo ELK). Se pueden colocar todos los destinos que se necesiten, pero en este caso solo se utiliza Serilog.Sinks.File, el cual logueará en un archivo. 
* Path: Destino del archivo de log que incluye template de nombre. 
* OutputTemplate: Formato de la linea de log dentro del archivo.
* RollingInterval: El período cada cuanto se creará un archivo de log. Se creará uno por día.

En caso de querer conocer el resto de la parametría, se recomienda acudir a la documencación oficial del proyecto: https://github.com/serilog/serilog/wiki/Configuration-Basics




