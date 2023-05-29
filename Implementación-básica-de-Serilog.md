## Paquetes necesarios para Serilog
Para la siguiente implementación (básica) de Serilog, serán necesario instalar los siguientes paquetes Nuget en el proyecto correspondiente:

* Serilog.AspNetCore
* Serilog.Enrichers.Environment
* Serilog.Sinks.File

## Implementación

### Configuración en archivo de appSettings.json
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

Para hacer uso de Serilog en los controllers de una API, se deberá:
* Declarar la variable private readonly "ILogger<_NombreClase_> _logger;" a nivel de clase, para que pueda ser visible por todos los metos declarados en ella
* Modificar el constructor del mismo, agregandole el siguiente parametro  "ILogger<_NombreClaseController_> logger", donde nombreClaseController es el nombre de la clase sobre la cual se esta implementando (la del constructor que se esta modificando). El valor de dicho parámetro se asigna a la variable creada en el paso previo. Tener en cuenta de conservar todo el codigo ue previamente estuviera existiendo en el constructor, como por ejemplo, la asginacion de la variable _context de Entity.  En el ejemplo, el controller se llama TransferenciasController, por lo tanto quedaría:

```csharp
        private readonly ILogger<TransferenciasController> _logger;

        public TransferenciasController(TransferenciasContext context, ILogger<TransferenciasController> logger)
        {
            _context = context;
            _logger = logger;
        }
```
Para hacer uso del mismo dentro de la clase en cuestión alcanzará con utilizar la variable declarada _logger y llamar a los metodos de invocación donde se requiera loguear, por ejemplo:
```csharp
_logger.LogInformation($"Solicitando lista de transferencias del CUIL {cbuOrigen}");
```
o dentro de un catch, por ejemplo, pudiendole pasar el contenido de la exception capturada:
```csharp
_logger.LogError($"Error al realizar Post de Transferencia", ex);
```csharp


