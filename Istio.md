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