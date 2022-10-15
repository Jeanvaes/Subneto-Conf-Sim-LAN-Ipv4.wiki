### **Para este laboratorio utilizamos las direcciones 192.x.x.x al hacer el subneteo y fue cuando estábamos haciendo la revisión final que nos dimos cuenta de que debían empezar por 190.x.x.x sin embargo esto no afecta el desarrollo del mismo.**

# Introducción:

Por medio de este laboratorio buscamos afianzar los conceptos relacionados con redes LAN, VLAN, IPv4 y Subneteo para conseguir una solución para la división de redes. Utilizar Cisco Packet Tracer para construir la sala de redes con la configuración básica de dispositivos de red, VLAN y el protocolo Spanning Tree (STP, 802.1D). Analizar el tráfico generado dentro de la LAN al diagnosticar la conectividad entre PCs y estos con su puerta de enlace.

# Procedimiento:

## 1. Topología Lógica: 

![image](https://user-images.githubusercontent.com/84819474/195899982-e0d10020-4d15-4bcc-af98-a91fe65c0a9b.png)

## 2. División de Redes:

Dado el espacio de direcciones IP 192.31.0.0/16, planteamos una división de redes de tal forma que cada VLAN cuente con 254 clientes.

- El espacio de red nos indica que 16 bits son usados para la porción de red, lo que significa que la máscara de subred original es 255.255.0.0.
- Primero pasamos el número de hosts (254) a binario, teniendo 11111110, al ser 8 bits los necesarios para representar el número 254 tenemos que reservar 8 bits para el host
- Para crear la nueva máscara de subred representamos los últimos 8 bits con ceros ya que es la porción del host de la dirección IP, y los 8 bits anteriores a estos los reemplazamos por unos, siendo esta la porción de las VLANs. Teniendo así como máscara de subred 255.255.255.0.
- Podemos calcular la cantidad de subredes disponibles con este espacio de red usando la operación 2^8 = 256; para el caso de los hosts, mediante la operación 2^8-2 podemos ver que cada VLAN puede tener hasta 254 hosts.

Para dividir las redes nos basamos en la siguiente tabla de asignaciones de VLANs:

![image](https://user-images.githubusercontent.com/99001433/195951863-96608e0b-617e-4d1a-b350-6611b1f22323.png)

Teniendo así los siguientes espacios para las VLANs a utilizar:

- 192.31.20.0 - 192.31.20.255
- 192.31.35.0 - 192.31.35.255
- 192.31.40.0 - 192.31.40.255
- 192.31.55.0 - 192.31.55.255
- 192.31.99.0 - 192.31.99.255

## 3. Tabla de Direccionamiento: 

![image](https://user-images.githubusercontent.com/84819474/195964050-c7933068-66af-4a48-80c3-35a4f3d88528.png)

## 4. Configuración Básica Switches y Router:

Para empezar la configuración básica, entramos al modo privilegiado con el comando “enable” en el CLI de cada switch y del router. Para entrar al modo de configuración, usamos el comando “configure terminal”.

#### Hostname

Utilizamos el comando ‘hostname [name]’, donde [name] lo reemplazamos por el hostname que le queremos dar al switch o router. Siendo en este caso: S1, S2, S3 y S4 para los switches y R1 para el router.

#### Console password

Para configurar la contraseña de consola, usamos los comandos ‘line console 0’ para entrar a la configuración de línea de consola y ‘password [password]’, donde en este caso [password] lo reemplazamos por ‘cisco’ para agregar la contraseña de la consola. Finalmente usamos el comando ‘login’ para requerir el inicio de sesión.

#### Telnet password

Usamos los comandos ‘line vty 0 15’ para entrar al modo de configuración del vty, ‘password [contraseña]’, donde [contraseña] lo reemplazamos por la contraseña que queramos agregar al vty, (en este caso ‘cisco’) y el comando ‘login’ para requerir el inicio de sesión.

#### Enable password

Para configurar la contraseña de modo privilegiado, usamos el comando ‘enable secret [password]’ donde [password] lo reemplazamos por ‘cisco’.

#### IP address

Usamos el comandos ‘interface vlan [number]’ donde [number] lo reemplazamos por el número de la interfaz VLAN. Luego usamos el comando ‘ip address [address] [mask]’ donde [address] y [mask] lo reemplazamos por la dirección IP y subnet mask teniendo en cuenta la información de la tabla de asignaciones de VLANs.

#### Default gateway

Usamos el comando ‘ip default-gateway [address]’ donde [address] lo reemplazamos por las default gateway deseada.

#### Shutdown

Para activar la interface usamos el comando ‘interface vlan [number]’ seguido por el comando ‘no shutdown’.

#### Logon Banner

Podemos configurar el mensaje mostrado al entrar al CLI de cada dispositivo mediante el  comando ‘banner motd [message]’, donde [message] lo reemplazaremos por el mensaje que queremos mostrar.

#### Saving configurations

Finalmente, guardaremos las configuraciones mediante el comando ‘copy running-config startup-config’.

## 5. Verificación Direcciones IP a interfaces NIC:

Para esto usamos el comando ipconfig/all para verificar el estado de cada PC como se muestra en [1], En este caso vamos a usar un PC de cada VLAN para el ejemplo:

* **VLAN 55: Servicio Tecnico**

![image](https://user-images.githubusercontent.com/84819474/195947473-6df2f2aa-8f9d-453d-a620-3038252b21d3.png)

* **VLAN 40: Cuerpo Docente \ Personal**

![image](https://user-images.githubusercontent.com/84819474/195947502-0096d041-7c8a-467a-910b-7ce7feabacf2.png)

* **VLAN 20: Estudiantes**

![image](https://user-images.githubusercontent.com/84819474/195947522-b917fe59-b9de-408a-8016-27cad4e229b2.png)

* **VLAN 35: Biblioteca**

![image](https://user-images.githubusercontent.com/84819474/195947542-753bfc4e-7f10-4dac-a862-f637ca967d26.png)

## 6. Creación Vlan:

Para configurar las VLANs podemos seguir los siguientes pasos desde el CLI de cada switch.

### Desactivar todos los puertos de los switches
* interface range fa0/1-24
* shutdown
* interface range gi0/1-2
* shutdown

### Reactivar el puerto activo en el modo de acceso
* interface fa0/7
* switchport mode access
* no shutdown
* interface fa0/11
* switchport mode access
* no shutdown
* interface fa0/16
* switchport mode access
* no shutdown
* interface fa0/21
* switchport mode access
* no shutdown

### Configurar enlaces troncales y la VLAN nativa
* interface range fa0/2-6
* switchport mode trunk
* switchport trunk native vlan 99
* no shutdown

### Crear VLANs
* vlan 35
* name Biblioteca
* vlan 20
* name Estudiantes
* vlan 40
* name CuerpoDocente/Personal
* vlan 55
* name ServicioTecnico
* vlan 99
* name EnlacesTroncales

### Asignar puertos del switch a las VLANs
* interface range fa0/7-10
* switchport access vlan 35
* interface range fa0/11-15
* switchport access vlan 20
* interface range fa0/16-20
* switchport access vlan 40
* interface range fa0/21-24
* switchport access vlan 55
* end

### Configurar la dirección de interfaz de administración
* interface vlan99
* ip address 192.31.99.1 255.255.255.0
* no shutdown

## 7. Verificar Creación de Vlan:

Volvemos a habilitar el Switch de la misma forma que en el paso 3. Una vez habilitada y según el procedimiento en [2] utilizaremos el comando “show vlan” para verificar el estado de las redes:

![image](https://user-images.githubusercontent.com/84819474/195950348-ccbf77bd-425e-4668-96c9-92b4b19e1967.png)
![image](https://user-images.githubusercontent.com/84819474/195950359-e0c20045-f406-4c50-a45c-37e94bcfc911.png)
![image](https://user-images.githubusercontent.com/84819474/195950365-0a342749-a8d8-40c2-b04c-a2c8d818c684.png)
![image](https://user-images.githubusercontent.com/84819474/195950370-51792087-bc95-4332-b17e-80020eba3368.png)

## 8. Configuración Comunicación interVLANs:

El router se debe configurar en la interface FastInternet0/1. Se deben crear y configurar 5 subinterfaces (99, 35, 20, 40 y 55). Se debe configurar usando el protocolo de encapsulamiento dot1q. El procedimiento realizado en el CLI del Router es el siguiente:

* interface fastethernet 0/1
* no shutdown
#### Para la VLAN 35
* interface fastethernet 0/1 35
* encapsulation dot1q 35
* ip address 192.31.35.1 255.255.255.0
#### Para la VLAN 20
* interface fastethernet 0/1 20
* encapsulation dot1q 20
* ip address 192.31.20.1 255.255.255.0
#### Para la VLAN 40
* interface fastethernet 0/1 40
* encapsulation dot1q 40
* ip address 192.31.40.1 255.255.255.0
#### Para la VLAN 55
* interface fastethernet 0/1 55
* encapsulation dot1q 55
* ip address 192.31.55.1 255.255.255.0
#### Para la VLAN 99
* interface fastethernet 0/1 99
* encapsulation dot1q 99
* ip address 192.31.99.1 255.255.255.0

## 9. Verificar Conectividad en PC de la misma VLAN:

Para verificar la conectividad entre PCs pertenecientes a la misma VLAN podemos hacerlo desde el cmd de uno de los computadores y hacer un ping a otro dentro de la misma VLAN conociendo su IP [3]. Como ejemplo utilizaremos al PC6 y PC16, ambos pertenecientes a la VLAN 35:Biblioteca.

![image](https://user-images.githubusercontent.com/84819474/195884047-54d4f73f-beee-4728-a971-b92c0ac70a31.png)

## 10. Verificar Telnet:

Para este paso necesitamos entrar al command prompt desde cualquier PC de la red. Desde ahí hacemos ping al dispositivo que deseemos para confirmar que nuestro PC lo detecta y posteriormente utilizamos el comando telnet y la dirección IP del dispositivo que queremos controlar a distancia, dependiendo si es un Switch [4] o un Router [5].

### Switch 1

![image](https://user-images.githubusercontent.com/99001433/195961047-6d29f03c-ec62-4dee-a1d3-b8f2b7f7115d.png)

### Switch 2

![image](https://user-images.githubusercontent.com/99001433/195961108-fb7ffc18-d4aa-48b3-a5bc-97af54c2b757.png)

### Switch 3

![image](https://user-images.githubusercontent.com/99001433/195961148-c0bab470-2da8-4532-83fe-7bacfa0a0f41.png)

### Switch 4

![image](https://user-images.githubusercontent.com/99001433/195961172-930c34fb-463a-45f6-9566-96f9fceca123.png)

### Router

![image](https://user-images.githubusercontent.com/99001433/195961208-c5b50a9e-5212-4fde-9d15-1428e11c5b29.png)

## 11. Análisis Trafico en la LAN: 

* **De un PC a Otro de la Misma VLAN:**

![image](https://user-images.githubusercontent.com/84819474/195898584-58d23896-54fe-4d5c-a1f3-7af13ab03c71.png)
![image](https://user-images.githubusercontent.com/84819474/195898769-b70d1ba0-ff46-4e6f-b062-dfebdc5aad38.png)
![image](https://user-images.githubusercontent.com/84819474/195898854-23cb23c8-0afd-4eea-a04b-7b8729ff259d.png)
![image](https://user-images.githubusercontent.com/84819474/195898902-5a480e4c-de58-4a94-84d5-075aad36e718.png)

* **De un PC al Gateaway:**

![image](https://user-images.githubusercontent.com/84819474/195899447-35e10c1f-3496-40e2-a571-13553068cded.png)
![image](https://user-images.githubusercontent.com/84819474/195899664-f6cb4ca7-5a9c-4644-84ad-f0834840a479.png)
![image](https://user-images.githubusercontent.com/84819474/195899402-af7e4872-6617-457b-8f82-7713f6e404a5.png)

* **De un PC al Router:**

![image](https://user-images.githubusercontent.com/84819474/195896702-47cad6ca-986e-40ac-a304-ca2cd5238651.png)
![image](https://user-images.githubusercontent.com/84819474/195896847-cc73a7f9-2604-4890-9341-7dac0af6a7bb.png)
![image](https://user-images.githubusercontent.com/84819474/195897249-45f54245-6698-4bf6-8b1a-eccfb755fdf9.png)
![image](https://user-images.githubusercontent.com/84819474/195896601-b2d88cdb-a2fa-4ee7-9757-2253696b3578.png)

* **De un PC a Otro en Distinta VLAN:**

![image](https://user-images.githubusercontent.com/84819474/195897920-3c575126-fa65-46bf-b2e9-1dc040d117f7.png)
![image](https://user-images.githubusercontent.com/84819474/195898075-45f2a258-ea9f-4396-a9ab-bc543d74353e.png)
![image](https://user-images.githubusercontent.com/84819474/195898338-758442a5-2523-4354-b9fa-50556b7ce2ed.png)
![image](https://user-images.githubusercontent.com/84819474/195898389-ca9de267-4fd1-4023-bc2d-65cba617168a.png)

# Análisis:

A lo largo de la realización de este laboratorio presentamos cierta dificultad al momento de realizar la conexión entre racks ya que cambiaba bastante la topología que se uso en el workshop donde se hizo el cableado estructurado. No hubo ningún problema con la configuración básica sin embargo con las vlan se presentaron varios porque se había adelantado una parte del proceso para crear la vlan y luego se continuo otro día, al parecer esto afectó que al final no funcionara la comunicación entre vlan. Al inicio se creía que era una dificultad ocasionada por el cableado, pero al cambiarlo seguía presentando el mismo problema lo que nos hizo pensar que el cableado estaba bien. Al final se logro solucionar este inconveniente al realizar de nuevo la configuración de los switches y router desde cero para que todo funcionara de manera correcta. 

# Conclusión:

A través de este laboratorio y su respectiva serie de pruebas pudimos hacer uso de los conocimientos adquiridos en clase a demás de fortalecer nuestros conceptos respecto a los temas relacionados con redes LAN, VLAN, IPv4 y Subneteo. A pesar de los problemas solucionados logramos realizar un trabajo satisfactorio en el que se presento una división de red optima y las respectivas comunicaciones realizadas por todos los dispositivos.

# Referencias: 

[1] G. Sáenz. "9.2.2.2 Packet Tracer - Cómo usar el comando ipconfig". Studocu. https://www.studocu.com/pe/document/servicio-nacional-de-adiestramiento-en-trabajo-industrial/calidad-de-software/9222-packet-tracer-como-usar-el-comando-ipconfig/15715972 (Accedido: Oct. 14, 2022)

[2] R. Prieto Fernández. “Configuración de VLANs en Packet Tracer”. raulprietofernandez.net. https://www.raulprietofernandez.net/blog/packet-tracer/configuracion-de-vlans-en-packet-tracer (Accedido: Oct. 10, 2022).

[3] W. Odom. "Volumen 1 - Parte V, Capítulo 18.1: Comando Ping". CCNA Desde Cero. https://ccnadesdecero.com/curso/ping/#:~:text=El%20comando%20ping%20prueba%20la,ti%2C%20envía%20una%20respuesta». (Accedido: Oct. 12, 2022)

[4] CodeStack. Youtube. _04 - Conexión Vía Telnet a un Switch [Packet Tracer 7.0 - Español]_. (Sept. 17, 2016). Accedido: Sept. 25, 2022. [Video en línea]. Disponible en: https://www.youtube.com/watch?v=WSEXZ-CCR_U

[5] CodeStack. Youtube. _11 - Conexión a un Router Vía Telnet [Packet Tracer 7.0 - Español]_. (Sept. 21, 2016). Accedido: Sept. 25, 2022. [Video en línea]. Disponible en: https://www.youtube.com/watch?v=SD3e7cLgxEg