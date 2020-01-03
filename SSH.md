
# Tabla de contenidos
- [Configuración acceso al Máster por ssh](https://github.com/Radega1993/ProjectZero-TFG-/wiki/SSH#configuraci%C3%B3n-acceso-al-m%C3%A1ster-por-ssh)
  - [Como acceder](https://github.com/Radega1993/ProjectZero-TFG-/wiki/SSH#como-acceder)
  - [Copiar ficheros](https://github.com/Radega1993/ProjectZero-TFG-/wiki/SSH#copiar-ficheros)
# SSH

## Configuración acceso al Máster por ssh
Para acceder al Máster por ssh tenemos que configurar el port forwarding de la red ya que la IP de las MV son privadas asignadas por Virtualbox como servidor DHCP.
- Vamos a la configuración de VirtualBox
- Apartado de "Red"
- Entramos en nuestra red Nat
- clicamos en "Reenvío de Puertos"
- creamos la regla ssh con los campos
Nombre: ssh
Protocolo: TCP
IP anfitrión: 127.0.0.1
Puerto anfitrion: 2522
IP invitado: 10.0.2.4 (es la del máster)
Puerto invitado: 22 (puerto ssh)

### Como acceder
Accedemos creando un túnel de la siguiente manera:
``` bash
ssh -D 8080 -p 2522 root@127.0.0.1
```
Una vez creado este tunel, configuramos el proxy de nuestro navegador de la siguiente manera para obtener acceso via web a los servicios.
![proxy](https://github.com/Radega1993/ProjectZero-TFG-/blob/master/images/proxyBrowser.png)

### Copiar ficheros
Para copiar ficheros al cluster:
``` bash
scp -P 2522 file root@127.0.0.1:/path
```