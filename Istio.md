Lo primero que hacemos, es ponerle a nuestro namespace el laber de istio-injection=enabled para que nos despliegue dentro del los pods de ese namespace el proxy de istio para poder realizar las comunicaciones.

Esto lo hacemos con el siguiente comando de kubernetes que sirve para etiquetar.

``` bash
kubectl label namespace default istio-injection=enabled
```

## Caso de uso 1

En este apartado vamos a ver la parte del enrutado. Gracias a Istio podemos enrutar el trafico para cumplir nuestras expectativas.
Para este caso de uso utilizaremos una aplicación de rating de libros que viene dentro del paquete de istio.
la aplicación y tiene la siguiente estructura:

![book](https://github.com/Radega1993/ProjectZero-TFG-/blob/master/images/casoDeUso/bookreview.png)

Consiste en una serie de microservicios que se van llamando entre ellos para poder mostrar la información de una puntuación.

La parte con la que haremos las pruebas será con las 3 reviews donde la V1 solo mostrará comentarios, la V2 mostrará estrellas en negro y la V3 mostrará estrellas en rojo.

Para poder probar el enrutamiento, hemos de conocer 3 conceptos de istio.

**Subset:** Seria mas o menos como un grupo o namespace, es un subconjunto de pods de un mismo servicio.

**DestinationRule:** Son las reglas que tiene que cumplir el tráfico enrutado. 

**VirtualService:** Son los enrutadores que que se encargan de dirigir el tráfico hacia el destino y que cumplan las reglas definidas en las destination rules.

Primero de todo vamos ha desplegar la aplicación de bookinfo
``` bash
kubectl apply -f samples/bookinfo/platform/kube/bookinfo.yaml
```
Una vez desplegada , creamos una gateway para hacerla accesible.
``` bash
kubectl apply -f samples/bookinfo/networking/bookinfo-gateway.yaml
```

En este punto tenemos nuestra applicacion en funcionamiento a partir de la ip de istio-gateway.
ingresando http://10.0.2.14/productpage en el navegador, debemos ver lo siguiente:

![principal](https://github.com/Radega1993/ProjectZero-TFG-/blob/master/images/casoDeUso/principal.png)

## subset
Dentro de las DestinationRules definiremos los subsets de la siguiente manera:
``` bash
subset:
- labels:
    version: <version del microservicio>
  name: <nombre del microservicio>
- labels:
    version: <version del microservicio2>
  name: <nombre del microservicio2>
...
```
Para nuestro primer caso de uso utilizaremos los ficheros de la ruta "ProjectZero-TFG-/istio/istio-1.4.2/samples/bookinfo/networking/"

Primero de todo en el fichero virtual-service-all-v1.yaml que contiene la siguiente estructura.
``` bash
 
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: <nombre del microservicio>
spec:
  hosts:
  - <nombre del microservicio>
  http:
  - route:
    - destination:
        host: <nombre del microservicio>
        subset: v1
```
Lo duplicaremos por cada destinationRule que tengamos y le diremos que todo vaya al subset V1, es decir, al servicio v1 que son las reviews sin estrellas.
Si aplicamos el manifest
``` bash
kubectl apply -f samples/bookinfo/networking/virtual-service-all-v1.yaml
```
Con esta funcionalidad, podemos desplegar aplicaciones o nuevas funcionalidades de una aplicación pero limitar todo el trafico o hacer que todo el trafico vaya a esa nueva funcionalidad o podemos mostrar diferentes versiones para diferentes usuarios
``` bash 
kubectl apply -f samples/bookinfo/networking/virtual-service-reviews-jason-v2-v3.yaml
```
En el yaml:
``` bash 
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - match:
    - headers:
        end-user:
          exact: jason
    route:
    - destination:
        host: reviews
        subset: v2
  - route:
    - destination:
        host: reviews
        subset: v3
```
en este caso podemos ver que comprueba en el header el usuario logueado.
si el usuario en "jason" muestra la versión 2 (estrellas negras) si no estas logueado muestras la versión 3(estrellas rojas)