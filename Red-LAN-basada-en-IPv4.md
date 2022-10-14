## Introducción:

Por medio de este laboratorio buscamos afianzar los conceptos relacionados con redes LAN, VLAN, IPv4 y Subneteo para conseguir una solución para la división de redes. Utilizar Cisco Packet Tracer para construir la sala de redes con la configuración básica de dispositivos de red, VLAN y el protocolo Spanning Tree (STP, 802.1D). Analizar el tráfico generado dentro de la LAN al diagnosticar la conectividad entre PCs y estos con su puerta de enlace.

## Procedimiento:

### 1. Topología Lógica: 

![image](https://user-images.githubusercontent.com/84819474/195899982-e0d10020-4d15-4bcc-af98-a91fe65c0a9b.png)

### 2. División de Redes:
### 3. Tabla de Direccionamiento: 


### 4. Configuración Básica: 
### 5. Verificación Direcciones IP a interfacez NIC:

Para esto vamos a hacer la verificación desde el router para conocer el estado de las direcciones IP. Primero que nada debemos habilitarlo por medio de la contraseña y luego con el comando #show ip interface brief verificamos el estado de las dierecciones IP como se muestra en [1].

![image](https://user-images.githubusercontent.com/84819474/195880643-f2d89022-5f44-402c-b9d6-bc34b47311b3.png)

Posteriormente usamos el comando ipconfig/all para verificar el estado de cada PC como se muestra en [2], En este caso vamos a usar un PC de cada VLAN para el ejemplo:

* **VLAN 55: Servicio Tecnico**

![image](https://user-images.githubusercontent.com/84819474/195901948-efbe8c41-062d-49c6-8e86-2707a40c6eeb.png)

* **VLAN 40: Cuerpo Docente \ Personal**

![image](https://user-images.githubusercontent.com/84819474/195902045-535548dc-d2f0-4dcd-bc49-f31f6ef87296.png)

* **VLAN 20: Estudiantes**

![image](https://user-images.githubusercontent.com/84819474/195902135-ece9bd63-59ff-48f5-af93-84e8553d8219.png)

* **VLAN 35: Biblioteca**

![image](https://user-images.githubusercontent.com/84819474/195902220-ce4dd4c1-23db-4eeb-a1d2-6e467b7363dd.png)

### 6. Creación Vlan:
### 7. Verificar Creación de Vlan:

Volvemos a habilitar el Switch de la misma forma que en el paso 3. Una vez habilitada y según el procedimiento en [3] utilizaremos el comando “show vlan” para verificar el estado de las redes:

![image](https://user-images.githubusercontent.com/84819474/195881829-3ab1a11d-05ca-42b9-b796-469792274a2f.png)


### 8. Configuración Comunicación interVLANs:
### 9. Verificar Conectividad en PC de la misma VLAN:

Para verificar la conectividad entre PCs pertenecientes a la misma VLAN podemos hacerlo desde el cmd de uno de los computadores y hacer un ping a otro dentro de la misma VLAN conociendo su IP [4]. Como ejemplo utilizaremos al PC6 y PC16, ambos pertenecientes a la VLAN 35:Biblioteca.

![image](https://user-images.githubusercontent.com/84819474/195884047-54d4f73f-beee-4728-a971-b92c0ac70a31.png)

### 10. Verificar Telnet:
### 11. Análisis Trafico en la LAN: 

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

## Análisis:

A lo largo de la realización de este laboratorio presentamos cierta dificultad al momento de realizar la conexión entre racks ya que cambiaba bastante la topología que se uso en el workshop donde se hizo el cableado estructurado. No hubo ningún problema con la configuración básica sin embargo con las vlan se presentaron varios porque se había adelantado una parte del proceso para crear la vlan y luego se continuo otro día, al parecer esto afectó que al final no funcionara la comunicación entre vlan. Al inicio se creía que era una dificultad ocasionada por el cableado, pero al cambiarlo seguía presentando el mismo problema lo que nos hizo pensar que el cableado estaba bien. Al final se logro solucionar este inconveniente al realizar de nuevo la configuración de los switches y router desde cero para que todo funcionara de manera correcta. 

## Conclusión:

A través de este laboratorio y su respectiva serie de pruebas pudimos hacer uso de los conocimientos adquiridos en clase a demás de fortalecer nuestros conceptos respecto a los temas relacionados con redes LAN, VLAN, IPv4 y Subneteo. A pesar de los problemas solucionados logramos realizar un trabajo satisfactorio en el que se presento una división de red optima y las respectivas comunicaciones realizadas por todos los dispositivos.

## Referencias: 

[1] Giret. "Uso del comando show ip interface brief". ufps.edu. http://giret.ufps.edu.co/cisco/modulos/5.0/m1/course/module11/11.3.4.4/11.3.4.4.html (Accedido: Oct. 10, 2022)

[2] G. Sáenz. "9.2.2.2 Packet Tracer - Cómo usar el comando ipconfig". Studocu. https://www.studocu.com/pe/document/servicio-nacional-de-adiestramiento-en-trabajo-industrial/calidad-de-software/9222-packet-tracer-como-usar-el-comando-ipconfig/15715972 (Accedido: Oct. 14, 2022)

[3] R. Prieto Fernández. “Configuración de VLANs en Packet Tracer”. raulprietofernandez.net. https://www.raulprietofernandez.net/blog/packet-tracer/configuracion-de-vlans-en-packet-tracer (Accedido: Oct. 10, 2022).

[4] W. Odom. "Volumen 1 - Parte V, Capítulo 18.1: Comando Ping". CCNA Desde Cero. https://ccnadesdecero.com/curso/ping/#:~:text=El%20comando%20ping%20prueba%20la,ti%2C%20envía%20una%20respuesta». (Accedido: Oct. 12, 2022)
