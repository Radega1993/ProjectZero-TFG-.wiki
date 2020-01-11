# Tabla de contenidos

- [Diagrama de red](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Red#diagrama-de-red)
    - [Tabla de nodos](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Red#tabla-de-nodos)
    - [LoadBalancer](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Red#loadbalancer)

# Red
https://docs.projectcalico.org/v3.9/getting-started/kubernetes/
## Diagrama de red

Diagrama básico de red con el Máster y los Workers con su Hostname y IP

![Diagram1](https://github.com/Radega1993/ProjectZero-TFG-/blob/master/images/redV1.png)

## Tabla de nodos

A continuación una tabla con los nodos y sus respectivas IPs.

| IP| NAME|
| ----- | ---- |
| 10.0.2.4 | Master |
| 10.0.2.5 | Worker 1 |
| 10.0.2.6 | Worker 2 |



## LoadBalancer

En la plataforma, vamos a desplegar Metallb como balanceador de carga.
Este se encargará de asignar una IP cuando expongamos un servicio y así conseguir que este sea accesible desde fuera del cluster.

Desplegamos este LB porque kubernetes por defecto no implementa ni ofrece ninguna solución de LB de red para clusters hechos desde 0. Plataformas como Amazon o Google ya lo traen en sus soluciones y esto no sería necesario.


**MetalLB**

[MetalLB](https://metallb.universe.tf/) es una solución open-source que al desplegarla te crea los siguientes componentes en el namespace metallb-system:

- metallb-system/control: un deployment que maneja toda la asignación de IP.
- metallb-system/speaker: un daemonset (tipo de pod que se despliega en todos los nodos del cluster) que se encarga de hablar con los protocolos para hacer posible llegar a los servicios-
- Service accounts: le da los permisos RBAC necesarios a los componentes anteriores para realizar sus funciones.

Para desplegarlos solo hace falta aplicar el manifiesto que Metallb te proporciona.
``` bash 
kubectl apply -f https://raw.githubusercontent.com/google/metallb/v0.8.3/manifests/metallb.yaml
```

y para configurarlo utilizaremos un configmap dentro del namespace metallb-system donde definiremos el rango de ips que le puede asignar a nuestros servicios.

``` bash 
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: metallb-system
  name: config
data:
  config: |
    address-pools:
    - name: default
      protocol: layer2
      addresses:
      - 10.0.2.10-10.0.2.100
```
Si exponemos un servicio antes de desplegar el LB se queda en pending la external IP y solo es accesible por node port.