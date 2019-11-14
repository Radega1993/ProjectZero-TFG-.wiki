Primero de todo, vamos a instalar el cluster de 3 maquinas virtuales centos 7.

## Prerequisitos
minimo 3 MV
1 Master y 2 Workers

Master (minimo)
2 cores
4GB de RAM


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

# Configurar cluster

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
10.0.2.100 Master
10.0.2.101 Worker1
10.0.2.102 Worker2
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

comentar la última línea la última línea
``` bash
swapoff -a
vi /etc/fstab
```

## Instalamos Docker y kubernetes
Los paquetes de Kubernetes no estan disponibles por defecto en los repositorios de Centos7 por eso utilizaremos el siguiente comando:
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

