## Introducción:

Por medio de este laboratorio buscamos afianzar los conceptos relacionados con redes LAN, VLAN, IPv4 y Subneteo para conseguir una solución para la división de redes. Utilizar Cisco Packet Tracer para construir la sala de redes con la configuración básica de dispositivos de red, VLAN y el protocolo Spanning Tree (STP, 802.1D). Analizar el tráfico generado dentro de la LAN al diagnosticar la conectividad entre PCs y estos con su puerta de enlace.

## Procedimiento:

### 1. Topología Lógica: 
### 2. División de Redes:
### 3. Tabla de Direccionamiento: 
### 4. Configuración Básica: 
### 5. Verificación Direcciones IP a interfacez NIC:

Para esto vamos a hacer la verificación desde el router para conocer el estado de las direcciones IP. Primero que nada debemos habilitarlo por medio de la contraseña y luego con el comando #show ip interface brief verificamos el estado de las configuraciones realizadas como se muestra en [1].

![image](https://user-images.githubusercontent.com/84819474/195880643-f2d89022-5f44-402c-b9d6-bc34b47311b3.png)

### 6. Creación Vlan:
### 7. Verificar Creación de Vlan:

Volvemos a habilitar el Switch de la misma forma que en el paso 3. Una vez habilitada y según el procedimiento en [2] utilizaremos el comando “show vlan” para verificar el estado de las redes:

![image](https://user-images.githubusercontent.com/84819474/195881829-3ab1a11d-05ca-42b9-b796-469792274a2f.png)


### 8. Configuración Comunicación interVLANs:
### 9. Verificar Conectividad en PC de la misma VLAN:

Para verificar la conectividad entre PCs pertenecientes a la misma VLAN podemos hacerlo desde el cmd de uno de los computadores y hacer un ping a otro dentro de la misma VLAN conociendo su IP [3]. Como ejemplo utilizaremos al PC6 y PC16, ambos pertenecientes a la VLAN 35:Biblioteca.

![image](https://user-images.githubusercontent.com/84819474/195884047-54d4f73f-beee-4728-a971-b92c0ac70a31.png)

### 10. Verificar Telnet:
### 11. Análisis Trafico en la LAN: 

* **De un PC a Otro de la Misma VLAN:**

![image](https://user-images.githubusercontent.com/84819474/195891527-6becf342-ae24-4a92-a187-bf18d3c3da5e.png)
![image](https://user-images.githubusercontent.com/84819474/195894218-d5184f63-8a10-4e1b-8a36-f5b8e2bfdb03.png)
![image](https://user-images.githubusercontent.com/84819474/195893235-983157da-1836-43b1-afed-82eb7fd2a7d8.png)

* **De un PC al Gateaway:**



* **De un PC a Otro en Distinta VLAN:**
![image](https://user-images.githubusercontent.com/84819474/195894515-96f243d4-c73c-4b15-9aee-a2073ced082b.png)
![image](https://user-images.githubusercontent.com/84819474/195894691-7ed92405-629b-4198-8b58-87fdbbbdd37e.png)
![image](https://user-images.githubusercontent.com/84819474/195895459-c1d58cd3-59a7-48b3-8bfb-291db26c30a1.png)



## Análisis:



## Conclusión:



## Referencias: 

[1] Giret. "Uso del comando show ip interface brief". ufps.edu. http://giret.ufps.edu.co/cisco/modulos/5.0/m1/course/module11/11.3.4.4/11.3.4.4.html (Accedido: Oct. 10, 2022)

[2] R. Prieto Fernández. “Configuración de VLANs en Packet Tracer”. raulprietofernandez.net. https://www.raulprietofernandez.net/blog/packet-tracer/configuracion-de-vlans-en-packet-tracer (Accedido: Oct. 10, 2022).

[3] W. Odom. "Volumen 1 - Parte V, Capítulo 18.1: Comando Ping". CCNA Desde Cero. https://ccnadesdecero.com/curso/ping/#:~:text=El%20comando%20ping%20prueba%20la,ti%2C%20envía%20una%20respuesta». (Accedido: Oct. 12, 2022)
