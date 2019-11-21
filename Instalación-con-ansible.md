# Tabla de contenidos

- [Prerequisitos](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalaci%C3%B3n-con-ansible#prerequisitos)
- [Configuración del Master](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalaci%C3%B3n-con-ansible#configuraci%C3%B3n-del-master)
    - [Configurar red](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalaci%C3%B3n-con-ansible#configurar-red)
    - [Configurar cluster](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalaci%C3%B3n-con-ansible#configurar-cluster)
    - [Intercambio de claves](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalaci%C3%B3n-con-ansible#intercambio-de-claves)
    - [Instalar ansible](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalaci%C3%B3n-con-ansible#instalar-ansible)
    - [Ejecutar playbook](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalaci%C3%B3n-con-ansible#ejecutar-playbook)
- [Configuración de los Workers](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalaci%C3%B3n-con-ansible#configuraci%C3%B3n-del-workers)
    - [Configurar red](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalaci%C3%B3n-con-ansible#configurar-red-1)
    - [Configurar cluster](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalaci%C3%B3n-con-ansible#configurar-cl%C3%BAster)
    - [Ejecutar los playbooks](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalaci%C3%B3n-con-ansible#ejecutar-los-playbooks)



# Instalación con ansible

Primero de todo, vamos a instalar el cluster de 3 máquinas virtuales centos 7.

La configuración de red de virtualbox sera:
![VirtualBox network](https://github.com/Radega1993/ProjectZero-TFG-/blob/master/images/redVB.png)


## Prerequisitos
mínimo 3 MV

1 Master y 2 Workers

Master (mínimo)

2 cores

4GB de RAM


 ## Configuración del Master

 ### Configurar red

Primero vamos a configurar la red

Para ello definimos la IP estática y las demás configuraciones:

``` bash
vi /etc/sysconfig/network-scripts/ifcfg-enp0s3
```

Editamos el fichero para añadir las siguientes líneas:
``` bash
BOOTPROTO=static
ONBOOT=yes
IPADDR=10.0.2.4
PREFIX=24
GATEWAY=10.0.2.1
DNS1=8.8.8.8
DNS2=8.8.4.4
```

Reiniciamos el servicio de network
``` bash
systemctl restart network.service
```

### Configurar cluster

Definimos el nombre del host a "Master"
``` bash
hostnamectl set-hostname 'Master'
```

### Intercambio de claves

### Instalar ansible

### Ejecutar playbook



## Configuración del Workers

 ### Configurar red

Primero vamos a configurar la red

Para ello definimos la IP estática y las demás configuraciones:

``` bash
vi /etc/sysconfig/network-scripts/ifcfg-enp0s3
```

Editamos el fichero para añadir las siguientes líneas:
``` bash
BOOTPROTO=static
ONBOOT=yes
IPADDR=10.0.2.x
PREFIX=24
GATEWAY=10.0.2.1
DNS1=8.8.8.8
DNS2=8.8.4.4
```

Reiniciamos el servicio de network
``` bash
systemctl restart network.service
```

### Configurar cluster

Definimos el nombre del host a "WorkerX"
``` bash
hostnamectl set-hostname 'WorkerX'
```

### Ejecutar los playbooks