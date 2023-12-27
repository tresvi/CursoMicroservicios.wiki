## Objetivo
Realizar una implementación básica de Instrumentación Automatica (es decir, sin tener que tocar codigo para crear eventos personalizados) con Opentelemtry. Cabe destacar que este tipo de implementación de OpenTelemtry es la mas sencilla, pero en soluciones de gran tamaño, se utilizan colectores de metricas y/o se exponen endpoints en las aplicaciones para que los mismos sean obtenidos por otro sistema activamente, además de exponer métricas personalizadas.

## Implementación
### Paquetes Nuget
Se recomienda usar los siguientes paquetes, y en exactamente la versión detallada. Si se utiliza la ultima versión de alguno de ellos, el código del ejemplo cambiará drásticamente y no coincidirá con el aqui mostrado. Esto se debe a que la implementacion para .NET Core de la instrumentación automática es relativamente nueva y tuvo cambios fuertes en las ultimas versiones.

* OpenTelemetry.Exporter.OpenTelemetryProtocol Version="1.2.0-rc3"
* OpenTelemetry.Extensions.Hosting Version="1.0.0-rc9"
* OpenTelemetry.Instrumentation.AspNetCore" Version="1.0.0-rc9"
* OpenTelemetry.Instrumentation.Http  Version="1.0.0-rc9"

Una forma de instalarlos puede ser desde el administrador Nuget comun, pero asegurandose de que tenga activo el tilde de "Mostrar Version Preliminar", ya que algunos de ellos se encuentran en versión tipo RC y sin el mencionado tilde, las mismas no serían mostradas.

### Código
Para la implementación alcanzará con agregar en la clase Program el siguiente codigo debajo de la declaración del builder:

```csharp
builder.Services.AddOpenTelemetryTracing(b => {
    b.SetResourceBuilder(
        ResourceBuilder.CreateDefault().AddService(builder.Environment.ApplicationName))
     .AddAspNetCoreInstrumentation()
     .AddOtlpExporter(opts => { opts.Endpoint = new Uri("http://localhost:4317"); });
});
```

Se destaca la última línea, donde se coloca la dirección donde la aplicación Jaeger estará realizando la colecta de traces que envía la aplicación, para luego mostrtarlos gráficamente.
La implementación deberá hacerse en lo posible en todas los servicios que se quiera monitorear (Transferencias y Clientes), a fin de contar con una traza mas completa.

## Jaeger
[Jaeger](https://www.jaegertracing.io/) es una de las tantas aplicaciones Open Source que puede ingestar metricas en formato Opentelemetry. La forma mas sencilla de ejecutarlo, es mediante docker. Para esto alcanzará con abrir una consola de **Powershell** en el equipo donde se esten ejecutando los servicios, y ejecutar la siguiente línea:

```plaintext
docker run --name jaeger -p 13133:13133 -p 16686:16686 -p 4317:4317 -d --restart=unless-stopped jaegertracing/opentelemetry-all-in-one
```
En caso de no encontrarse la imagen localmente, docker procede a descargarla.
Terminada la descarga y levantado el contenedor, ingresar a la URL de Jaeger desde un browser [http://localhost:16686](http://localhost:16686)
Se accederá la consola de Jaeger
<br/><br/>
![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Jaeger_Pantalla_Inicio.png?raw=true)
<br/><br/>
Ejecutar los microservicios en cuestion (pueden ser los de este repositorio de código), y realizar alguna transacción. Actuailzar la página y abrir la lista desplegable "Service", mostrando todos los servicios que hayan reportado a Jaeger.
<br/><br/>
![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Jaeger_Combo_Search.png?raw=true)
<br/><br/>
Seleccionar el servcicio de Transacciones, para ver una traza con mas spans.
<br/><br/>
![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Jaeger_Trace_1.png?raw=true)
<br/><br/>
Se podrá visualizar lo que tardó la resppuesta del mismo y la consulta que el realizó al servicio de clientes.
Dando click sobre el grafico de la transacción correspondiente, se podran visualizar mas detalles de la misma y de sus spans. Seleccionando cada span, se podra ver detalles del request, entre otras cosas.
<br/><br/>
![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Jaeger_Trace_2.png?raw=true)
<br/><br/>
