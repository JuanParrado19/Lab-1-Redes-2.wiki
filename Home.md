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