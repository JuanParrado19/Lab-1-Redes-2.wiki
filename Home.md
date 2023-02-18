#Presentacion Laboratorio #1 - Gestión de Redes#

##Solución##

###Procedimiento###

##1##

El esquema de direccionamiento que se realizo para este laboratorio, fue el siguiente, se mostrara a continuación:
![image](https://user-images.githubusercontent.com/63116950/219531179-36184670-43f1-4d57-a838-96f6ed532d3e.png)

![image](https://user-images.githubusercontent.com/63116950/219531250-2c2a49e5-7bc4-4825-afc4-efec26fd41ef.png)

Este direccionamiento es sobre el cual se basa todo el laboratorio. Para para intranet, una en Bogotá, y otra en Madrid se hizo su respectivo Subneteo, el cual se mostrara mas adelante en la solución de este laboratorio.

##2##
La topología implementada en cisco packet tracer
![image](https://user-images.githubusercontent.com/63116950/219531630-8f28fcca-cd05-4dc6-a959-0f965112b941.png)

##3##
La configuración que se realizo contiene ambos tipos de asignaciones, tanto dinámicas como estáticas, la parte estática se utilizo para configurar la zona de DMZ, WAN, y las diferentes direcciones de los switches y routers de la intranet tanto de Bogotá como de los enlaces de ISP, también estas direcciones estáticas se usaron en la red de intranet de Madrid, y sus respectivos Pc´s.

Por su parte el direccionamiento dinámico fue otorgado a los Pc´s de la red de Bogotá, por medio del servidor DHCP que se encuentra en esa intranet, en los terminales que se debe configurar son en los propios que la vlan que necesítele direccionamiento dinámico este utilizando.

##4##

Cesar 🚨 

##5##

El protocolo utilizado para la intercomunicación entre vlans e intra vlans fue "OSPF", esto para poder conectar los diferentes routers ISP, y las vlans en cada intranet (Bogotá y Madrid). 

De igual manera, se utilizaron rutas estáticas, como la salida de la red DMZ a el router R1_Bog, o las correspondientes salidas a sus border routers de las intranet. Se adjunta evidencia de la configuración OSPF de todos los routers de la red

##6##

No se necesitaron servicios adicionales para el correcto funcionamiento de la red.

##7##

Para verificar que los servicios se han configurado correctamente, se adjunta evidencia de una captura de un computador de la intranet de Bogotá utilizando DHCP, el border router de la intranet de Bogotá, el servidor DNS de DMZ, un router de ISP, y finalmente el router border de intranet de Madrid.

##8##
Prueba de conexión entre el Pc 1 de intranet Bogotá y el Pc 6 de intranet Madrid:

![image](https://user-images.githubusercontent.com/63116950/219828406-a1b36404-8bea-4e9f-aa08-29bac40efc0b.png)

Prueba de conexión entre el Pc 1 de intranet Bogotá y el Pc 2 de intranet Bogotá, los cuales son de diferente vlan:

![image](https://user-images.githubusercontent.com/63116950/219828783-9e361520-7550-45bf-8377-27a0d3ba0245.png)

Y finalmente, la conexión entre el Pc 1 de intranet Bogotá y el servidor web, por medio del puerto HTTPS:

Cesar

##9##

Para la configuración de los routers y los switches, se enviara un archivo en la carpeta del proyecto .txt en Word, donde se mostrara toda la configuración con la que corren los dispositivos de la red

###Resultados y Análisis###

