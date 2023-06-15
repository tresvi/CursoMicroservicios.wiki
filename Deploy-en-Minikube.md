# Archivos necesarios para el deploy
El presente deploy de aplicación en minikube se realizará utilizando un archivo de Deploy (instalación de la aplicacion propiamente dicha) y otro para levantar un service (pod extra para interfacear el pod de la aplicación con la red externa).
Todos los archivos aqui mostrados, se encuentran presentes en el codigo de este repositorio y listo para usar.

## Archivo Deployment
Es el archivo necesario para desplegar la aplicación dentro del cluster. 

### Creación de archivo para el Deploy
Para realizar el deploy del proyecto en minikube/kubernetes, será necesario crear un archivo que describa el proceso de despliegue del mismo. Para el ejemplo de la Api de transferencias, dicho archivo es el siguiente:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: transferencias-deploy
spec:
  replicas: 5
  selector:
    matchLabels:
      app: transferenciaswebapi
  minReadySeconds: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  template:
    metadata:
      labels:
        app: transferenciaswebapi
    spec:
      containers:
        - name: transferencias-pod
          image: tresvi/transferenciaswebapi:latest
          ports:
            - containerPort: 80
          env:
            - name: ConnectionStrings__DefaultConnection
              value: Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=Clientes;Integrated Security=True;Connect Timeout=30;Encrypt=False;
            - name: Clientes__Url
              value: clientes-svc
            - name: OpenTelemetry__Url
              value: http://localhost:4317
```

A continuación se destacan los puntos mas interesantes en las entradas del archivo:
* Replicas: Es el numero de pods que se levantaran en simultaneo de la aplicación en cuestión (5 en este caso). Recordar que es buena práctica que un Pod solo contenga un contenedor de la aplicación en cuestión.
* Containers: Define las propiedades del contenedor que ejecutará la app. Dentro de este tag, podemos ver las siguientes e importantes propiedades:
  1. **kind**: Tipo de archivo.
  2. **name**: Nombre que se le dará a la instancia.
  3. **image**: Imagen a partir de la cual se creará el contenedor, en este caso se toma por default de Docker Hub.
  4. **ports**: Puertos que expondra el contenedor. Normalmente para una Web Api en .NET se expondrá el 80 (o el 413 si es https, pero dicha practica no es común).
  5. **env**: Expone una lista de variables de entorno que serán incluidas en el contenedor. Por cada variable descriptam se deberá especificar su nombre (propiedad **name**) y su valor (propiedad **value**).

### Nota sobre las variables de Entorno
Las variables de entorno mostradas anteriormente, para el caso de esta Api, coinciden con las properties mas importantes del archivo de configuración de la Api que se está deployando, esto no es casualidad, si no que se hace adrede para que la aplicación utilice estas en lugar de las que tiene en el archivo de configuración "appsettings.json". Dicha funcionalidad es propia de las funciones de lectura de configuración de .NET 6, por lo que a nivel codigo no hace falta hacer ninguna adecuación. Las funciones de lectura de configuración tienen una prioridad definida en la cual primero buscan la configuración en una variable de entorno, y en caso de no encontrarla, utilizarán el archivo appsetings.json, de esta manera, se facilita el debug en desarrollo y el deploy en producción.

## Archivo Service
Es el archivo necesario para crear el servicio que conecte el pod recien creado con la red externa para que dicha aplicación pueda ser consumida por clientes.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: transferencias-svc
  labels:
    app: transferenciaswebapi
spec:
  type: NodePort
  ports:
  - port: 80
    nodePort: 30002
    targetPort: 80
    protocol: TCP
  selector:
    app: transferenciaswebapi
```

A continuación se destacan los puntos mas interesantes en las entradas del archivo: <br>
* kind: Tipo de archivo
* type: En este caso, Nodeport, un tipo de service que expone un Pod al exterior.
* ports: Colección que define como se realizará la conexión entre los puertos de los pods, con el service y el puerto del nodo.
   1. nodePort: es el nro. de puerto que se expondrá a los clinetes externos. Por medio de este, los usuarios deberan consumir el servicio.
   2. port: es el puerto que el service utilizará para conectarse con el pod.
   3. targetport: es el puerto del pod al cual el "port" mencionado en el punto anterior, se conectará. 
  Para clarificar lo recién explicado, se muestra a continuación un grafico de como un cliente externo llega a un pod. En el se vé que la unica manera posible de acceder a los pods dentro del Nodo es por medio de un Service.

![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Kubernetes_Network_Schema.png)

## Ejecución del deployment
En primer lugar, se deberá tener instalado minikube corriendo localmente. Minikube es un cluster de kubernetes de un solo nodo containerizado. El mismo internamente corre en docker (al iniciar minikube, podrá verse el contenedor de minikube corriendo en el docker local)
Como primer punto, deberá ejecutarse el siguiente comando para iniciar minikube

```powershell
minikube start
```
Una vez que haya terminado el inicio de minikube, ejecutar el comando para iniciar el dashboard gráfico de minikube
```powershell
minikube dashboard
```
Este comando abrirá un browser en una pagina local que permite visualizar el estado de minikube, sus pods, services, etc.
A continuación ejecutar el deploy del microservicio de transferencias. Para esto, abrir una nueva consola de powershell, situarse en la carpeta donde se encuentre el mismo y ejecutar la siguiente linea de comando
```powershell
minikube apply -f transferencias-deploy.yml
```
Hasta este punto, tendremos los pods del microservicio (5 en este ejemplo), pero los mismos estan en una red privada dentro del nodo, con lo cual no son accesibles. Para poder acceder a ellos debemos ejecutar el archivo que crea el Service
```powershell
minikube apply -f transferencias-service.yml
```
Una vez levantado el servicio, en caso de windows, aun no se podrá acceder hasta que no se ejecute el siguiente comando:
```powershell
minikube service transferencias-svc
```
Donde "transferencias-svc" hace referencia a la propiedad "name" definida en el archivo del template del servicio "transferencias-service.yml"
Una vez ejecutado, se abrirá un browser llevandonos al microservicio Transferencias Web Api, pero a la url de dicho browser abrá que agregarle "/swagger/index.html" para poder ver el swagger del microservicio.

## Deploy de los otros microservicios/aplicaciones de este repositorio
Siguiendo el procedimiento marcado en este documento, de forma totalmente analoga, podran ejecutarse los deploys y services de los demas microservicios/aplicaciones. En caso de agregar nuevos servicios, pueden tomarse de base los archivos antes expuestos.

## Verificar la infraestrucutra desplegada
Para verificar los objetos desplegados, sus propiedades, IPs internas y sus estados, se podrán usar los siguientes comandos:
```powershell
kubectl get deployments
```
Muestra todos los deployments realizados en el cluster
```powershell
kubectl get services
```
Muestra todos los services creados en el cluster
```powershell
kubectl get pods -o wide
```
Muestra todos los pods ejecutandose en el cluster. En el ejemplo seráan 5 replicas del mismo.


## Dashboard de minikube

### Sección Deployments
Muestra los deployments realizados en el cluster. En este ejemplo, nos interesará ver transferencias-deploy.

![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Minikube_Dashboard_Deployments.png)

### Sección Pods
En ella podrán verse los 5 pods creados en el presente ejemplo. Cada pod posee mas opciones en el menú de los 3 puntos del lado izquierdo. En particular puede ser de mucha utilidad la opicón "Ejecutar", que abrirá una consola dentro del pod seleccionado, permitiendo ejecutar comandos en el, revisando la salida por consola, o bien, revisando archivos de logs.

![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Minikube_Dashboard_Pods.png)

### Sección Services
Podrán observarse los Services levantados en el cluster. En particular podremos ver el transferencias-svc que es el definido por nostros para exponer los pod del microservicio de transferencia al exterior.

![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Minikube_Dashboard_Services.png)


## Eliminación del Deployment y el Service
Elimino el service
```powershell
kubectl delete service transferencias-svc
```
Elimino el deploy
```powershell
kubectl delete deployment transferencias-deploy
```
Detengo la ejecución de minikube en el equipo
```powershell
minikube stop
```
Elimina el contenedor utilizado para Minikube
```powershell
minikube delete
```