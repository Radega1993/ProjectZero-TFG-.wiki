Lo primero que hacemos, es ponerle a nuestro namespace el laber de istio-injection=enabled para que nos despliegue dentro del los pods de ese namespace el proxy de istio para poder realizar las comunicaciones.

Esto lo hacemos con el siguiente comando de kubernetes que sirve para etiquetar.

``` bash
kubectl label namespace default istio-injection=enabled
```

