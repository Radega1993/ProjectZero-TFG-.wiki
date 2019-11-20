# Tabla de contenidos

- [Prerequisitos](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation/_edit#prerequisitos)
- [Configuración del Master](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation/_edit#configuraci%C3%B3n-del-master)
    - [Configurar red](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation/_edit#configurar-red)
    - [Configurar cluster](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation/_edit#configurar-cluster)
    - [Instalamos Docker y kubernetes](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation/_edit#instalamos-docker-y-kubernetes)
    - [Iniciamos Kubernetes master](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation/_edit#iniciamos-Kubernetes-master)
- [Configuración de los Workers](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation/_edit#configuraci%C3%B3n-de-los-workers)
    - [Configurar red](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation/_edit#configurar-red-1)
    - [Configurar cluster](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation/_edit#configurar-cl%C3%BAster)
    - [Instalamos Docker y kubernetes](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation/_edit#instalamos-docker-y-kubernetes-1)
    - [Añadimos worker al cluster](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation/_edit#a%C3%B1adimos-worker-al-cluster)


# Instalación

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

Añadir los nodos al /etc/hosts para que se vean entre ellas:
``` bash
vi /etc/hosts
```

Los añadimos:
``` bash
10.0.2.4 Master
10.0.2.5 Worker1
10.0.2.6 Worker2
```

Deshabilitamos SELinux
``` bash
setenforce 0
sed -i --follow-symlinks 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/sysconfig/selinux
```

Abrimos los puertos necesarios y habilitamos el módulo br_netfilter
``` bash
firewall-cmd --permanent --add-port=6443/tcp
firewall-cmd --permanent --add-port=2379-2380/tcp
firewall-cmd --permanent --add-port=10250/tcp
firewall-cmd --permanent --add-port=10251/tcp
firewall-cmd --permanent --add-port=10252/tcp
firewall-cmd --permanent --add-port=10255/tcp
firewall-cmd --reload
modprobe br_netfilter
echo '1' > /proc/sys/net/bridge/bridge-nf-call-iptables
```

Deshabilitamos swap

Comentar la última línea.
``` bash
swapoff -a
vi /etc/fstab
```

## Instalamos Docker y kubernetes
Los paquetes de Kubernetes no están disponibles por defecto en los repositorios de Centos7 por eso utilizaremos el siguiente comando:
``` bash
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
> [kubernetes]
> name=Kubernetes
> baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
> enabled=1
> gpgcheck=1
> repo_gpgcheck=1
> gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg
>         https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
> EOF
```  
Instalamos kubernetes y docker
``` bash
yum install kubeadm docker -y
```

Iniciamos y habilitamos los servicios kubectl y Docker
``` bash
systemctl restart docker && systemctl enable docker
systemctl  restart kubelet && systemctl enable kubelet
```

### Iniciamos Kubernetes master
Para iniciar ejecutamos:
``` bash
kubeadm init --apiserver-advertise-address 10.0.2.4 --pod-network-cidr=10.0.2.0/24
```

El resultado será lo sigiente:
![Result](https://github.com/Radega1993/ProjectZero-TFG-/blob/master/images/clusterResult.png)

De aquí nos interesan 3 cosas.
 - La primera, el Succesfully 
 - La segunda, los comandos que nos indica
 - La tercera, el comando para añadir workers

Tal y como nos dice, para usar Kubernetes tenemos que lanzar los siguientes comandos.
``` bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
Podemos comprobar el funcionamiento del cluster con comandos simples como:
``` bash
kubectl get nodes
kubectl get pods -all-namespaces
```

A continuación, desplegamos la red de [flannel](https://github.com/coreos/flannel) en el clúster de kubernetes con:
``` bash
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
```
Esto lo hacemos para que se encargue de las redes. Ejecuta un pequeño agente binario llamado flanneld en cada host, y se responsabiliza de asignar una concesión de subred a cada host desde un espacio de direcciones preconfigurado más grande. Flannel usa la API de Kubernetes o etcd directamente para almacenar la configuración de red, las subredes asignadas y cualquier dato auxiliar (como la IP pública del host).


## Configuración de los Workers

 ### Configurar red

Primero vamos a configurar la red

Para ello definimos la IP clúster estática y las demás configuraciones:

``` bash
vi /etc/sysconfig/network-scripts/ifcfg-enp0s3
```

Editamos el fichero para añadir las siguientes líneas con las IPs de cada uno:
``` bash
BOOTPROTO=static
ONBOOT=yes
IPADDR=10.0.2.5
PREFIX=24
GATEWAY=10.0.2.1
DNS1=8.8.8.8
DNS2=8.8.4.4
```

Reiniciamos el servicio de network
``` bash
systemctl restart network.service
```

### Configurar clúster

Definimos el nombre del host a "WorkerX" donde  es el número del worker
``` bash
hostnamectl set-hostname 'WorkerX'
```

Añadir los nodos al /etc/hosts para que se vean entre ellas:
``` bash
vi /etc/hosts
```

Los añadimos:
``` bash
10.0.2.4 Master
10.0.2.5 Worker1
10.0.2.6 Worker2
```

Deshabilitamos SELinux
``` bash
setenforce 0
sed -i --follow-symlinks 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/sysconfig/selinux
```

Abrimos los puertos necesarios y habilitamos el módulo br_netfilter
``` bash
firewall-cmd --permanent --add-port=6443/tcp
firewall-cmd --permanent --add-port=2379-2380/tcp
firewall-cmd --permanent --add-port=10250/tcp
firewall-cmd --permanent --add-port=10251/tcp
firewall-cmd --permanent --add-port=10252/tcp
firewall-cmd --permanent --add-port=10255/tcp
firewall-cmd --reload
modprobe br_netfilter
echo '1' > /proc/sys/net/bridge/bridge-nf-call-iptables
echo '1' > /proc/sys/net/ipv4/ip_forward
```

Deshabilitamos swap

comentar la última línea la última línea
``` bash
swapoff -a
vi /etc/fstab
```

### Instalamos Docker y kubernetes
Los paquetes de Kubernetes no están disponibles por defecto en los repositorios de Centos7 por eso utilizaremos el siguiente comando:
``` bash
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg
        https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
EOF
```  
Instalamos kubernetes y docker
``` bash
yum install kubeadm docker -y
```

Iniciamos y habilitamos los servicios kubectl y Docker
``` bash
systemctl restart docker && systemctl enable docker
systemctl  restart kubelet && systemctl enable kubelet
```
### Añadimos worker al cluster
Finalmente ponemos el comando que nos dio el Master
``` bash
kubeadm join 10.0.2.4:6443 --token ly24dy.iabi6ob7xtz344sf \
    --discovery-token-ca-cert-hash sha256:2a71fa416a011f92cf2079cccf7f9d6ac6d3a855d542f06b81c699610b8c59bd
```
