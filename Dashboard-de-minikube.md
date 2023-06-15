A continuación se muestran alguna de las funciones mas comunmente utilizadas del dashboar de minikube.

### Sección Pods
En ella podrán verse los 5 pods creados en el presente ejemplo.

![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Minikube_Dashboard_Pods.png)

<br/>Cada pod posee mas opciones en el menú de los 3 puntos del lado izquierdo. En particular pueden ser de mucha utilidad la opicón "Ejecutar", que abrirá una consola dentro del pod seleccionado, permitiendo ejecutar comandos en el, revisando la salida por consola, o bien, revisando archivos de logs. <br/>
![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Minikube_Dashboard_Pods_Ejecutar.png)

<br/>Ademas de la opcion "Ejecutar" se podrá utilizar la función "Log" que permite observar la salida por consola del aplicativo que está corriendo en en el pod.


### Sección Deployments
Muestra los deployments realizados en el cluster. En este ejemplo, nos interesará ver transferencias-deploy.

![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Minikube_Dashboard_Deployments.png)


### Sección Services
Podrán observarse los Services levantados en el cluster. En particular podremos ver el transferencias-svc que es el definido por nostros para exponer los pod del microservicio de transferencia al exterior.

![](https://github.com/tresvi/CursoMicroservicios/blob/main/Wiki/Imagenes/Minikube_Dashboard_Services.png)
