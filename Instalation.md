# Tabla de contenidos

- [Prerequisitos](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#prerequisitos)
- [Configuración del Master](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#configuraci%C3%B3n-del-master)
    - [Configurar red](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#configurar-red)
    - [Configurar cluster](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#configurar-cluster)
    - [Instalamos Docker y kubernetes](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#instalamos-docker-y-kubernetes)
    - [Iniciamos Kubernetes master](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#iniciamos-Kubernetes-master)
    - [Istio](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#istio)
- [Configuración de los Workers](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#configuraci%C3%B3n-de-los-workers)
    - [Configurar red](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#configurar-red-1)
    - [Configurar cluster](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#configurar-cl%C3%BAster)
    - [Instalamos Docker y kubernetes](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#instalamos-docker-y-kubernetes-1)
    - [Añadimos worker al cluster](https://github.com/Radega1993/ProjectZero-TFG-/wiki/Instalation#a%C3%B1adimos-worker-al-cluster)


# Instalación

Primero de todo, vamos a instalar el cluster de 3 máquinas virtuales centos 7.

La configuración de red de virtualbox será:
![VirtualBox network](https://github.com/Radega1993/ProjectZero-TFG-/blob/master/images/redVB.png)


## Prerrequisitos
mínimo 3 MV

1 Máster y 2 Workers

Máster (mínimo)

2 cores

4GB de RAM


 ## Configuración del Máster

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
Actualizamos el servidor
``` bash
yum update
```

Ponemos el SELinux en modo 'permissive', también lo podemos deshabilitar
``` bash
setenforce 0
sed -i 's/^SELINUX=enforcing$/SELINUX=permissive/' /etc/selinux/config
```

Instalamos kubernetes y docker
``` bash
yum install -y kubelet kubeadm kubectl --disableexcludes=kubernetes docker -y
```

Iniciamos y habilitamos los servicios kubectl y Docker
``` bash
systemctl restart docker && systemctl enable docker
systemctl enable --now kubelet
```

Deshabilitamos swap
comentar la última línea la última línea
``` bash
swapoff -a
vi /etc/fstab
```

Deshabilitamos firewall
``` bash
systemctl disable firewalld --now
```
### Iniciamos Kubernetes master
Para iniciar ejecutamos:
``` bash
kubeadm init --apiserver-advertise-address 10.0.2.4 --pod-network-cidr=192.168.0.0/24
```

El resultado será parecido a lo siguiente:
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

A continuación, desplegamos la red de [calico](https://docs.projectcalico.org/v3.9/getting-started/kubernetes/) en el clúster de kubernetes con:
``` bash
kubectl apply -f https://docs.projectcalico.org/v3.8/manifests/calico.yaml
```

y con esto ya tendríamos nuestro nodo master de k8s totalmente listo para funcionar

# Istio
Ahora vamos a instalar Istio
Para ello descargamos y ejecutamos el script que nos descargara los ficheros de Istio.
``` bash
curl -L https://git.io/getLatestIstio | sh -
```
Finalmente, accedemos a la carpeta y ejecutamos los kubectl de kubernetes para hacer el despliegue de Istio en el cluster

``` bash
cd istio-1.4.2/
```
Después, definimos la variable de entorno PATH necesaria para la instalación desde el directorio donde hemos descargado Istio.

``` bash
export PATH=$PWD/bin:$PATH
cd install/kubernetes/
kubectl apply -f .
```

Finalmente comprobamos que está instalado y instalamos la demo que viene en el paquete.
``` bash
kubectl get pods -n istio-system
istioctl manifest apply --set profile=demo
```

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
sudo systemctl stop firewalld
systemctl disable firewalld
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
kubeadm join 10.0.2.4:6443 --token d84etj.8fifjubjk2w4ps1e \
    --discovery-token-ca-cert-hash sha256:9167fb24efbcf72188d05eab931499fa9911c368c29afb030dd87c8d3dc9e20e  
```

Al final, tendremos algo como esto si todo ha ido bien 
``` bash 
[root@Master ~]# kubectl get nodes
NAME      STATUS   ROLES    AGE     VERSION
master    Ready    master   4m57s   v1.17.0
worker1   Ready    <none>   101s    v1.17.0
worker2   Ready    <none>   3m38s   v1.17.0
```
