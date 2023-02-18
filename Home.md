# Presentación Laboratorio #1 - Gestión de Redes

## Solución 

### Procedimiento 

**_1. Esquema de Direccionamiento_**

El esquema de direccionamiento que se realizo para este laboratorio, fue el siguiente, se mostrara a continuación:
![image](https://user-images.githubusercontent.com/63116950/219882604-a0113288-0447-4a40-8efa-1c1c28fd7409.png)


![image](https://user-images.githubusercontent.com/63116950/219531250-2c2a49e5-7bc4-4825-afc4-efec26fd41ef.png)

Este direccionamiento es sobre el cual se basa todo el laboratorio. Para intranet, una en Bogotá, y otra en Madrid se hizo su respectivo Subneteo, el cual se mostrara mas adelante en la solución de este laboratorio.

_**2.**_
_**La topología implementada en Cisco Packet Tracer**_

![topologia](https://user-images.githubusercontent.com/88839008/219881717-03808680-bdc2-4502-844f-6f0bdc1d9995.png)

**_3. Configuraciones_**

La configuración que se realizo contiene ambos tipos de asignaciones, tanto dinámicas como estáticas, la parte estática se utilizo para configurar la zona de DMZ, WAN, y las diferentes direcciones de los switches y routers de la intranet tanto de Bogotá como de los enlaces de ISP, también estas direcciones estáticas se usaron en la red de intranet de Madrid, y sus respectivos Pc´s.

Por su parte el direccionamiento dinámico fue otorgado a los Pc´s de la red de Bogotá, por medio del servidor DHCP que se encuentra en esa intranet, en los terminales que se debe configurar son en los propios que la vlan que necesítele direccionamiento dinámico este utilizando.


_**4. Access List Control**_

Para la configuración de las Access List Control (ACL) debíamos de tener en cuenta algunos conceptos, el protocolo HTTPs y el HTTP se diferencian por factores de seguridad y el puerto por el que se accede a estos, en el caso del puerto 80, se usa HTTP, mientras que HTTPs el 443. Con esto en mente, debemos usar ACL extendido por que este es el que nos da mucha mas libertad a la hora de poner filtros, como necesitamos un filtro de puerto, esto debe ser TCP además de usar de ‘eq’ con referencia a equals. La ubicación de estos deben ser en puntos estratégicos, nosotros lo ubicamos de la siguiente forma:

![SCR-20230218-gwb](https://user-images.githubusercontent.com/88839008/219881256-2f8219af-f9ac-495c-9327-0db693cb4d3b.png)


En el R1, ACL está ubicado de salida ya que no debe dejar que algunos paquetes específicos lleguen al servidor. Esto se logra mediante el comando

`Access-list 100 deny tcp 172.21.4.0 0.0.3.255 any eq 80` 

`Access-list 100 permit ip any any`

Donde creamos un grupo de Access-list este está numerado con el 100, ya que indica que se trata de un ACL extendido, estos van de los rangos de 100-199, en el caso de realizar uno estándar, debe ir del 1-99. Luego indicamos la ip de la Vlan que restringimos con su respectiva wildcard, en este caso la única que tenía restricciones en la Intranet-Bog era la Vlan de ingeniería, donde debía acceder únicamente por el puerto 80 (HTTP) por esto todos los puertos (any) que sean iguales (eq) al 80. El resto de host debia acceder sin problema al servidor, por lo que el siguiente comando permite cualquier origen, a cualquier destino. Finalmente se le asigna a la interfaz del router del fa0/0 el ACL 100, de salida con este comando.

`Ip access-group 100 out`

Por parte del segundo filtro se realiza también de salida pero del router de Madrid, aumentamos el grupo de AC, para evitar cualquier posible conflicto. Se deniega el acceso al mismo server por puerto 80 a los hosts de Tesoreria, luego se bloquea el acceso de Vicepresidencia a todo el server, por lo que se bloquea toda la ip, no un puerto de ella. Luego los restantes pueden tener acceso.
  
`Access-list 101 deny tcp 10.115.2.0 0.0.1.255 any eq 80 `

`Access-list 101 deny ip 10.115.4.0 0.0.1.255 host 161.125.10.14 `

`Access-list 101 permit ip any any `

Por ultimo le asignamos a la interfaz se0/0/0 el ACL de salida.

`Ip access-group 101 out`

Para esto no se hizo uso de algún servicio IPv4 adiciona, solo usamos de los puertos del servidor, las vlans y sus wildcards y ACL.

_**5. Protocolo**_

El protocolo utilizado para la intercomunicación entre vlans e intra vlans fue "OSPF", esto para poder conectar los diferentes routers ISP, y las vlans en cada intranet (Bogotá y Madrid). 

De igual manera, se utilizaron rutas estáticas, como la salida de la red DMZ a el router R1_Bog, o las correspondientes salidas a sus border routers de las intranet. Se adjunta evidencia de la configuración OSPF de todos los routers de la red:

Router Bogotá:

![image](https://user-images.githubusercontent.com/63116950/219882807-2cc3248e-dda3-4c85-8091-0fd730b103a8.png)

Routers ISP:

![image](https://user-images.githubusercontent.com/63116950/219882824-966e3535-8a97-48e8-9cb3-10e8c0f74f6d.png)
![image](https://user-images.githubusercontent.com/63116950/219882841-51a0fbe9-1d5d-4725-91b3-b17bcdd9acda.png)
![image](https://user-images.githubusercontent.com/63116950/219882862-ab189356-61e8-4945-a660-706595bec8fc.png)
![image](https://user-images.githubusercontent.com/63116950/219882878-6f9f5159-5631-4526-8c6b-c08f23b2cb97.png)

Router Madrid:

![image](https://user-images.githubusercontent.com/63116950/219882884-8b22c059-e496-48aa-83fc-992e2a7a883e.png)


_**6. Adicionales**_

No se necesitaron servicios adicionales para el correcto funcionamiento de la red.

_**7. Verificaciones**_

Para verificar que los servicios se han configurado correctamente, se adjunta evidencia de una captura de un computador de la intranet de Bogotá utilizando DHCP, el border router de la intranet de Bogotá, el servidor DNS de DMZ, un router de ISP, y finalmente el router border de intranet de Madrid.

Pc:

![image](https://user-images.githubusercontent.com/63116950/219882637-652b58fd-06c9-4bae-8e29-472d9c7e777a.png)

Router borde intranet Bogotá:

![image](https://user-images.githubusercontent.com/63116950/219882678-450ef522-d5a6-4ed2-b9f4-8b4674e02b6d.png)
![image](https://user-images.githubusercontent.com/63116950/219882689-e4d6c1c7-4a27-47af-b0e0-327097511c7d.png)

Servidor DNS:

![image](https://user-images.githubusercontent.com/63116950/219882708-bea8e7ad-fd43-4fbb-891a-7606a4f356ba.png)


Router borde intranet Madrid:

![image](https://user-images.githubusercontent.com/63116950/219882736-31f4f52b-9bba-4342-aa30-f0d2c13b380b.png)
![image](https://user-images.githubusercontent.com/63116950/219882739-aabbf517-5910-4ce1-b9a0-564b5a919336.png)
 

_**8. Pruebas**_

Prueba de conexión entre el Pc 1 de intranet Bogotá y el Pc 6 de intranet Madrid:

![pc1apc6](https://user-images.githubusercontent.com/88839008/219884898-46499b38-4b34-42cd-992a-347bbc49964d.png)


Prueba de conexión entre el Pc 1 de intranet Bogotá y el Pc 2 de intranet Bogotá, los cuales son de diferente vlan:

![pc1apc2](https://user-images.githubusercontent.com/88839008/219884908-772ba88d-d691-4f41-90e5-d6b0f00bfac7.png)


Y finalmente, la conexión entre el Pc 1 de intranet Bogotá y el servidor web, por medio del puerto HTTPS:

![pc1aweb](https://user-images.githubusercontent.com/88839008/219884915-7c13d818-a1fb-47ec-98fc-21fafc3a2f17.png)

![pc1awebHTTPS](https://user-images.githubusercontent.com/88839008/219884938-40a322a3-d862-4bea-b576-6f5bec16abaa.png)

En el caso de usar el puerto 80, obtenemos los siguiente
![pc1awebHTTP](https://user-images.githubusercontent.com/88839008/219884930-d6120928-b0a6-468f-83e5-a1f63d22e798.png)




_**9.**_

Para la configuración de los routers y los switches, se enviara un archivo en la carpeta del proyecto .txt en Word, donde se mostrara toda la configuración con la que corren los dispositivos de la red

### Resultados y Análisis

_**1.Diseño estructurado y desarrollo**_

Como se mostro anteriormente, se respondió a las preguntas propuestas en para el desarrollo del laboratorio, y se documento todo el proceso de verificación de configuración de cada protocolo o servicio usado.

_**2. Servicios de red**_

Para poder desarrollar el servicio de enrutamiento OSPF para el correcto funcionamiento, tuvimos que configurar toda la red de ISP, en donde a cada uno le asignamos una IP dentro de las subredes correspondientes para cada router, después de esto se configuro mediante el terminal el protocolo asignándole a este mismo los IP´s de cada uno de los ISP. Además al R1_BOG Y R1_ESP se le configuraron las IP´s del DMZ y la intranet. Analizando el trafico, podemos ver que con el protocolo OSPF hay un enrutamiento de los paquetes más eficiente dentro de los ISP y este protocolo es el que nos permite la conexión entre las redes de la intranet de MAD y la BOG además de los servicios web que también se pueden acceder desde ambas redes.

También, como se mencionaba anteriormente, se utilizaron los servicios de DHCP, y DNS. El primer servicio le permitió a la red la distribución automática y dinámica de direcciones IP en la red de intranet de Bogotá, dando facilidad a la hora de conectarse a la red si llega un nuevo computador. Sin este servicio, la asignación de direcciones hubiera sido muchísimo mas lenta en esa intranet.

Y el servidor DNS permite traducir la direccion del servidor web, a todos aquellos que necesitan encontrar la pagina web en la red de una formas mas sencilla, dando la capacidad a todos los computadores de las diferentes intranets de encontrar y ver la pagina web. Es por esto que este servicio es bastante importante en la configuración de esta red.

_**3. Análisis bidireccional del tráfico de la red**_

_Puerto 80_
En este caso, para en análisis del tráfico, planteamos un DPU con filtros para los paquetes, en este caso es exactamente con un ping, y tiene la ventaja de poder especificar el puerto en el que estamos trabajando, algo que no logramos desde un ping directo. 

![DPU 80](https://user-images.githubusercontent.com/88839008/219901514-c1116d19-b048-45ab-bc0a-9a6af3b65151.png)

Al iniciar la simulación el paquete sale del PC1, llega a los switch 1, donde viaja al 3 y luego al 2, esto por se da por el protocolo STP, luego llega al router donde ACL no le permite sacar el paquete, ya que fue configurado para que al intentar sacar paquetes por el Fa0/0 haga la comprobación, y ya que nuestro PC se encuentra en las VLANS vetadas del acceso por el puerto 80, convierte el tipo a ICMP, que es un protocolo para diagnosticar problemas, este viaja devuelta a los switches y por la misma trayectoria llega al PC1, denegándole el acceso a la página web.

![Flujo Bi 80](https://user-images.githubusercontent.com/88839008/219901534-3b4fd4db-5775-488d-9510-511f3763eac0.png)


<img width="132" alt="80 not entering" src="https://user-images.githubusercontent.com/88839008/219901538-b096f805-3e0f-4580-b6d8-d67030067a1c.png">

_Puerto 443_

Para este modificamos el PDU que ya habíamos planteado para hacer ping a la página web, pero modificamos el puerto de llegada para poder usar de HTTPS.

![DBU 443](https://user-images.githubusercontent.com/88839008/219901564-2fb8f3c2-9630-4a90-aac1-e366d56d3db3.png)

En este caso ocurre lo mismo, el paquete sale del PC1, viaja por ese orden de switches por el STP entre ellos, y al llegar al Router pasa al switch de DMZ sin ningún inconveniente, ya que aun siendo perteneciente a la VLAN 50, por el puerto 443 puede acceder al servidor web, una vez llega la solicitud el PDU se devuelve por el mismo recorrido hasta el PC1, dejándonos acceder al contenido del servidor web.

![Flujo 443](https://user-images.githubusercontent.com/88839008/219901577-6aa4ff75-798e-402a-a8a5-09ea1a0772a9.png)

### Retos

Los retos que se tuvieron al momento de configurar el OSPF fueron las asignaciones de las IP´s que se configuraban en cada serial de los routers ya que se tuvo que realizar cada una de estas asignaciones dentro de diferentes subredes. Además tuvimos un reto configurando el OSPF en los  routers de BOG Y ESP ya que estos se conectaban a la intranet y el DMZ por lo que las direcciones IP´s que se tenían que poner ahí para que funcionara el protocolo chocaban con algunas subredes ya utilizadas.

Ahora al sobrepasar el momento de crear la topología y las diferentes vlans fueron, el cuidado que se tuvo que tener al hacer la configuración de los switches o routers de las intranets, ya que cualquier mala configuración, o mínima equivocación en el direccionamiento de vlans, default Gateway, o demás servicios que necesitaba la red, podían llevar a que esta no funcionara correctamente.

Para el desarrollo de los ACL nos tocó investigar mucho sobre como funcionaban los filtros, ya que teníamos una situación muy única ya que el filtro era para vlans, y definian los puertos del servidor web, además la ubicación de la ACL si era origen o destino cambiaba completamente la configuración por lo que mientras descubrimos la ubicación, los filtros no funcionaban.
### Conclusiones

Concluyendo podemos ver que el protocolo de enrutamiento OSPF nos ayudo a conectar las Intranets y tener conexión hacía los servidores del DMZ, además podemos ver una gran mejora en redes grandes frente al protocolo de RIP ya que no tenemos una limitación en el conteo de saltos y el tema de costos.

Por otra parte la creación de vlans, se puede restringir de una forma mucho mas controlada el acceso por ciertos puertos a características de la red, ya que sin la creación de subredes, se tendría que aplicar este control a todos los hots, lo cual no seria muy conveniente

Por último el uso de los ACL nos ofrece la oportunidad de crear redes mucho más únicas y con especificaciones que nos dan redes robustas, que cada vez se parecen a las de infraestructuras de red que usamos día a día. Además, mientras se respete el orden con el que se configura, es muy sencilla su configuración. 


### Bibliografía

Choque, R. C. (2020, 18 marzo). Configurar OSPF en cisco packet tracer [Vídeo]. YouTube. https://www.youtube.com/watch?v=dP8zCQGQZv0&feature=youtu.be

danscourses. (2012, 29 febrero). Extended Access List (ACL) for the Cisco CCNA – Part 1 [Vídeo].YouTube. https://www.youtube.com/watch?v=FIVJUx1k3xA 

kalerolinex. (2014, 3 junio). ACL04. Cisco Systems. Repaso de clase sobre ACL STANDARD. Ejemplo2 básico.[Vídeo]. YouTube. https://www.youtube.com/watch?v=DnWufSCX0yU


Configure Commonly Used IP ACLs. (2022, 4 octubre). Cisco. https://www.cisco.com/c/en/us/support/docs/ip/access-lists/26448-ACLsamples.html




