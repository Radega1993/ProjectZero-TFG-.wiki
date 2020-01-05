Lo primero que hacemos, es ponerle a nuestro namespace el laber de istio-injection=enabled para que nos despliegue dentro del los pods de ese namespace el proxy de istio para poder realizar las comunicaciones.

Esto lo hacemos con el siguiente comando de kubernetes que sirve para etiquetar.

``` bash
kubectl label namespace default istio-injection=enabled
```

## Caso de uso 1

En este apartado vamos a ver la parte del enrutado. Gracias a Istio podemos enrutar el trafico para cumplir nuestras expectativas.
Para este caso de uso utilizaremos una aplicación de rating de libros que biene dentro del paquete de istio.
la aplicación tiene la siguiente estructura:

![book](https://github.com/Radega1993/ProjectZero-TFG-/blob/master/images/bookreview.png)

Para poder probar el enrutamiento, hemos de conocer 3 conceptos de istio.
Subset
DestinationRule
VirtualService