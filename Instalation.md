Primero de todo, vamos a instalar el cluster de 3 maquinas virtuales centos 7.

1 master y 2 workers

 ## Configuracion del master

 ### Configurar red

Primero vamos a configurar la red

Para ello definimos la ip estática y las demas configuraciones:

``` bash
vi /etc/sysconfig/network-scripts/ifcfg-enp0s3
```

Editamos el fichero para añadir la siguientes lineas:
``` bash
BOOTPROTO=static
ONBOOT=yes
IPADDR=10.0.2.100
PREFIX=24
GATEWAY=10.0.2.2
DNS1=8.8.8.8
DNS2=8.8.4.4
```

Reiniciamos el sevicio de network
``` bash
systemctl restart network.service
```

