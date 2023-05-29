## Objetivo
Para realizar una implementación básica de Instrumentación Automatica (es decir, sin tener que tocar codigo para crear eventos personalizados) con Opentelemtry , se recomienda usar los siguientes paquetes, y en exactamente la versión detallada. Si se utiliza la ultima versión de alguno de ellos, el codigo del ejemplo cambiará drásticamente y no coincidirá con el aqui mostrado. Esto se debe a que la implementacion para NET Core de la instrumentación automática es relativamente nueva y tuvo cambios fuertes en las ultimas versiones.

* OpenTelemetry.Exporter.OpenTelemetryProtocol Version="1.2.0-rc3"
* OpenTelemetry.Extensions.Hosting Version="1.0.0-rc9"
* OpenTelemetry.Instrumentation.AspNetCore" Version="1.0.0-rc9"
* OpenTelemetry.Instrumentation.Http  Version="1.0.0-rc9"

Una forma de instalarlos ara instalarlo puede ser desde el administrador Nuget comun, pero asegurandose de que tenga activo el tilde de "Mostrar Version Preliminar", ya que algunos de ellos se encuentran en versión tipo RC y sin el mencionado tilde, las mismas no serían mostradas.

## Codigo
Para la implementación alcanzará con agregar en la clase Program el siguiente codigo debajo de la declaración del builder:

builder.Services.AddOpenTelemetryTracing(b => {
    b.SetResourceBuilder(
        ResourceBuilder.CreateDefault().AddService(builder.Environment.ApplicationName))
     .AddAspNetCoreInstrumentation()
     .AddOtlpExporter(opts => { opts.Endpoint = new Uri("http://localhost:4317"); });
});