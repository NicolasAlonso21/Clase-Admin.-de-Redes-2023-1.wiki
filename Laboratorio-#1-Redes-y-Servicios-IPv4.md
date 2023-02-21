# **_INTEGRANTES_**
Nicolas Santiago Alonso Torres

Nicolas David Rincon Canon

Juan Pablo Mateus Pardo

# **_VIDEO_**
https://youtu.be/1K8tOqzqi5E

# **_TOPOLOGÍA_**

Para la ejecución del primer laboratorio de administración de redes fue necesario seguir la misma topología dada por el profesor en donde es fácil de identificar una DMZ con 2 servidores, una zona WAN  y 2 intranets. Gracias a esto pudimos obtener la siguiente topología.

![image](https://user-images.githubusercontent.com/78219039/220161838-d0f1b131-c235-4680-a918-1bb2a2d4d649.png)

# **_Síntesis de la metodología seguida para el montaje_**

En este laboratorio recordaremos los conceptos relacionados con redes LAN e IPv4, se construirán redes LAN-WAN basadas en IPv4 utilizando subnetting-VLSM.
Se implementó los protocolos de enrutamiento EIGRP/OSPF, además de esto se configuró el servicio informático basado en HTTP para contenidos Web y el servicio DNS.

## Materiales
* 1 Pc
* Cisco Packet tracer
# **_Configuración y verificación de la topología_**
Para este laboratorio fue necesario agregar todos los componentes solicitados en la guía del laboratorio 1 en packet tracer.

Dentro del Cisco packet tracer, empleamos los siguientes componentes.
* 8 PC
* 6 Routers (2811-con tarjetas WIC-2T)
* 6 Switches (2960)
* Multilayer switch (3650)
* 3 Servidores


Esta topología nos fue dada en la guía de laboratorio.
En la topología que se obtienen dos intranets, con una de las zonas que vemos similar o se asemeja al internet (zona superior) y otra zona (superior izquierda) es desmilitarizada junto con un  servidor web.

Se procedio a realizar la configuración de los routers R1_ESP y R1_BOG.
![img-2.jpg](https://i.postimg.cc/rwfZrrHd/img-2.jpg)]
![img-3.jpg](https://i.postimg.cc/kGhDSwW1/img-3.jpg)]

Se configuraron junto con un protocolo NAT dinámico, junto con sus rangos de ip, además de las access list que se necesitaron para su correcto funcionamiento.

### Protocolos de enrutamiento.
Se necesito implementar protocolos de enrutamiento dinámicos, en los cuales podíamos elegir dos de ellos, OSPF o EIGRP; en este caso nosotros optamos por elegir el protocolo EIGRP, que usa un algoritmo distinto. Es un algoritmo dual de convergencia rápida, este algoritmo usa solo una IP multicast para enviar sus tablas de enrutamiento a sus vecinos y es capaz de elegir interfaces de redundancia para balancear la carga en la red.

![img-4.jpg](https://i.postimg.cc/gJhPss9t/img-4.jpg)]

### Access list y otros
Para aclarar y que no haya confusiones; access list es una serie de comandos del IOS que controlan si un router reenvía o descarta paquetes según la información que se encuentra en el encabezado del paquete.

![img-5.jpg](https://i.postimg.cc/7hs8YWS6/img-5.jpg)]

El departamento de tecnología necesita bloquear ciertos protocolos HTTP inseguros y tecnologías web en la red de la empresa, por lo que se utilizó una lista de acceso en modo de entrada para restringir a los nodos terminales el envío de estas solicitudes. Además, esta configuración debe aplicarse al router de borde de la red interna.


# **_Resultados de configuración y verificación de la topología_**
Como resultado de la topología montada y como anteriormente ya fue explicada, se logra demostrar que; la comunicación entre paquetes de datos es totalmente correcta, funcionando la inter e intra vlan, mostrando que la comunicación entre paquetes que tienen la misma vlan es satisfactoriamente correcta lo cual significa que hay un excelente relacionamiento intra vlan.
![imag1.png](https://i.postimg.cc/htSdgv2j/imag1.png)

Ahora, si relacionamos dos PC's de vlans distintas obtenemos que el flujo de paquetes es correctamente correspondido con éxito, tenemos que la comunicación inter vlan es correcta. 

### VLANS Router R1_BOG
![image](https://user-images.githubusercontent.com/78420439/220227622-6d7cd5f5-df55-4e36-9c1c-7296cecbc4bc.png)

### VLANS Router R1_ESP
![image](https://user-images.githubusercontent.com/78420439/220228526-65a6fb45-2c4b-4284-a8ae-7129b74a3219.png)

### Switches (esto se repite en los demás)
![image](https://user-images.githubusercontent.com/78420439/220229008-66f9727a-2f12-4beb-9dd7-ccdcc15f8237.png)
### Pc
![image](https://user-images.githubusercontent.com/78420439/220229191-40f12272-a5c2-4ac9-a870-ed029676efaf.png)
### Server
![image](https://user-images.githubusercontent.com/78420439/220229496-ff71e86a-da60-427f-9485-7af1ce94ccd4.png)
### NAT de R1_ESP
![image](https://user-images.githubusercontent.com/78420439/220234950-b8f12613-5b6a-4901-82da-979c6aca3416.png)
### EIGRP de R1_BOG
![image](https://user-images.githubusercontent.com/78420439/220235221-8fc9c5ef-fbdf-49ea-816f-bbf3ea94f86c.png)
### Access list R1_ESP
![image](https://user-images.githubusercontent.com/78420439/220236661-ce9c411a-bc3a-42ca-8bf0-892fcd18808d.png)



Al utilizar una lista de acceso en modo de entrada en Packet Tracer, se observó que los paquetes no son permitidos a través de la interfaz "inside" de la red interna, lo que provoca una respuesta de "HOST UNREACHABLE" ( el host al que intenta hacer ping está inactivo o no está funcionando en la red). Cuando un PC intenta acceder al servidor a través de los puertos 80/443, reenvía la solicitud, mientras que en el caso del ping, que está permitido, el router enruta la solicitud ICMP de manera similar a como lo haría con una solicitud a los puertos 443/80 si no hubiera una lista de acceso. En conclusión, los routers son dispositivos de capa 3 que facilitan la gestión de redes informáticas.




 

# **_Preguntas y respuestas del proceso_**
### 1.¿Se requiere asignación dinámica y/o estática?¿Dónde?¿Traducción de direcciones de forma dinámica y/o estático y/o por puertos? ¿En qué terminales se deben configurar los servicios requeridos?

Para la estructura trabajada optamos por utilizar la asignación dinámica (NAT) para los nodos terminales, ya que se decidió que las IPs publicas fueran grandes, además en cuyo caso que un nodo terminal (PC) no este usando internet su IP pública quedara libre, permitiendo el acceso a otro PC.
Se utiliza NAT estático para la DMZ porque para los servidores es importante conocer su IP fácilmente.

### 2.¿Dónde se deben ubicar los ACLs?

Antes que nada es importante aclarar que los access list permiten crear permisos para permitir o denegar el acceso a un protocolo, redes o paquetes; para esto existen dos tipos, la primera se denomina como INBOUND y OUTBOUND.
Es necesario asignar el access list a la interfaz de las vlans para que se aplique a los PCs.

### 3.¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP) y/o rutas estáticas?

La OSPF y la EIGRP son protocolos de enrutamiento modernos basados en Link-State y Distance vector dual, algoritmos muy usados actualmente.
La EIGRP fue utilizada en los routers en este laboratorio, esto con el fin de facilidad en la configuración de los routers y por su rápida convergencia.


# _**Retos presentados**_

Para este laboratorio fue un reto necesario recordar los temas vistos el semestre pasado en comunicación de redes, más que todo el tema de subneteo y sus tablas, también investigar sobre la asignación dinámica y estática y profundizar un poco más sobre el tema de access list para identificar en que lugar se debe ubicar.
# **_Conclusiones_**

En el laboratorio se llegó a la conclusión de que uno de los retos más complicados fue retomar, repasar y aprender más sobre los temas vistos en comunicación de redes del semestre pasado, además de investigar por nuestra cuenta los temas vistos en estos días con el fin de profundizar más el conocimiento adquirido, pero gracias a esto podemos decir que nos sentimos más preparados para retomar estos temas.
La toma de decisiones entre los integrantes del grupo es una de las capacidades como ingenieros que logramos afianzar en este laboratorio.  

# _**Recomendaciones y Referencias**_
* https://www.cisco.com/c/en/us/td/docs/routers/access/800M/software/800MSCG/IP_IP_Services.html?bookSearch=true 

* https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html#req
