# **_INTEGRANTES_**
Nicolas Santiago Alonso Torres

Nicolas David Rincon Canon

Juan Pablo Mateus Pardo

# **_VIDEO_**

# **_TOPOLOGIA_**

Para la ejecución del primer laboratorio de administración de redes fue necesario seguir la misma topologia dada por el profesor en donde es facil de identificar una DMZ con 2 servidores, una zona WAN  y 2 intranets. Gracias a esto pudimos obtener la siguiente topologia.

![image](https://user-images.githubusercontent.com/78219039/220161838-d0f1b131-c235-4680-a918-1bb2a2d4d649.png)

# **_Síntesis de la metodología seguida para el montaje_**
En este laboratorio recordaremos los conceptos relacionados con redes LAN y IPv4, se construirán redes LAN-WAN basadas en IPv4 utilizando subnetting-VLSM.
Se implemento los protocolos de enrutamiento EIGRP/OSPF, además de esto se configuro el servicio informático basado en HTTP para contenidos Web y el servicio DNS.
## Materiales
* 1 Pc
* Cisco Packet tracer
# **_Configuración y verificación de la topología_**
Para este laboratorio fue necesario agregar todos los componentes solicitados en la guia del laboratorio 1 en packet tracer.

Dentro del Cisco packet tracer, empleamos los siguientes componentes.
* 8 PC
* 6 Routers (2811-con tarjetas WIC-2T)
* 6 Switches (2960)
* Multilayer switch (3650)
* 3 Servidores


Está topología nos fue dada en la guía de laboratorio.
En la topología que se obtienen dos intranets, con una de las zonas que vemos similar o se asemeja al internet (zona superior) y otra zona (superior izquierda) es desmilitarizada junto con un  servidor web.

# **_Resultados de configuración y verificación de la topología_**
Como resultado de la topología montada y como anteriormente ya fue explicada, se logra demostrar que; la comunicación entre paquetes de datos es totalmente correcta, funcionando la inter e intra vlan, mostrando que la comunicación entre paquetes que tienen la misma vlan es satisfactoriamente correcta lo cual significa que hay un excelente relacionamiento intra vlan.

Ahora si relacionamos dos pc's de vlans distintas obtenemos que el flujo de paquetes es correctamente correspondido con éxito, tenemos que la comunicación inter vlan es correcta. 

En cuanto a los routers 

# **_Preguntas y respuestas del proceso_**
### 1.¿Se requiere asignación dinámica y/o estática?¿Dónde?¿Traducción de direcciones de forma dinámica y/o estático y/o por puertos? ¿En qué terminales se deben configurar los servicios requeridos?

Para la estructura trabajada optamos por utilizar la asignacion dinamica (NAT) para los nodos terminales ya que se decidio que las IPs publicas fueran grandes, además en cuyo caso que un nodo terminal (PC) no este usando internet su IP publica quedara libre, permitiendo el acceso a otro PC.
Se utiliza NAT estático para la DMZ ya que para los servidorees es importante conocer su IP facilmente.

### 2.¿Dónde se deben ubicar los ACLs?

Antes que nada es importante aclarar que los access list permiten crear permisos para permitir o denegar el acceso a un protocolo, redes o paquetes; para esto existen dos tipos, la primera se denomina como INBOUND y OUTBOUND.
Es necesario asignar el access list a la interfaz de las vlans para que se aplique a los PCs.

### 3.¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP) y/o rutas estáticas?

# **_Resultados y análisis_**
# _**Retos presentados**_
# **_Conclusiones_**
# _**Recomendaciones y Referencias**_
* https://www.cisco.com/c/en/us/td/docs/routers/access/800M/software/800MSCG/IP_IP_Services.html?bookSearch=true 

* https://www.cisco.com/c/en/us/support/docs/security/ios-firewall/23602-confaccesslists.html#req
