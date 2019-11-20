

## Configuración acceso al Master por ssh
Para acceder al Máster por ssh tenemos que configurar el port forwarding de la red
- Vamos a la configuración de VirtualBox
- Apartado de "Red"
- Entramos en nuestra red Nat
- clicamos en "Reenvío de Puertos"
- creamos la rregla ssh con los campos
Nombre: ssh
Potocolo: TCP
IP anfitrión: 127.0.0.1
Puerto anfitrion: 2522
IP invitado: 10.0.2.4 (es la del máster)
pPuerto invitado: 22 (puerto ssh)

## como acceder
Accedemos creando un túnel de la siguiente manera:
``` bash
ssh -p 2522 root@127.0.0.1
```