Pruebas de Carga y Estrés
Siege es una herramienta utilizada para pruebas de carga y estrés en aplicaciones web. Su propósito es evaluar el rendimiento, la escalabilidad y la estabilidad de un servidor o aplicación bajo condiciones de alta demanda.

Una Web stress tool es un tipo de software diseñado para analizar cómo una aplicación web o servidor responde ante cargas pesadas y condiciones extremas. Estas herramientas son fundamentales en la evaluación de infraestructuras tecnológicas que deben soportar grandes volúmenes de tráfico.

Balanceadores de Carga y Seguridad en la Red
Un Load Balancer (balanceador de carga) es un componente esencial en las infraestructuras de red, ya que distribuye el tráfico entrante entre varios servidores. Su función principal es mejorar la disponibilidad, la escalabilidad y el rendimiento de las aplicaciones, evitando la sobrecarga de un solo servidor.

En este contexto, HAProxy (High Availability Proxy) es una solución de código abierto ampliamente utilizada para balanceo de carga y como proxy inverso. Su eficiencia y flexibilidad lo convierten en una herramienta clave en entornos de alta demanda.

Por otro lado, un Honeypot es un recurso de seguridad diseñado para atraer y analizar el comportamiento de posibles atacantes en la red. Es utilizado para estudiar patrones de ataque y fortalecer la seguridad. Algunos de sus elementos clave incluyen:

Hits/Requests: Número de solicitudes registradas.
User Agent: Información sobre el tipo de dispositivo y navegador utilizado en los accesos.
IpSource: Dirección IP de origen del atacante.

Seguridad en la Nube (AWS)
AWS ofrece diversas soluciones para mitigar ataques en entornos en la nube. Entre ellas se encuentran:

AWS Shield: Servicio de protección contra ataques de Denegación de Servicio Distribuido (DDoS).
AWS WAF: Firewall para aplicaciones web que protege contra ataques a nivel de aplicación.
Los ataques de sobrecarga de red (DoS) se presentan en diferentes formas, como:

DDoS (Distributed Denial of Service): Utiliza múltiples máquinas para lanzar ataques simultáneos desde distintas ubicaciones.
Saturación de ancho de banda: Consiste en inundar un sistema con tráfico excesivo hasta colapsar su capacidad de red.
Exhaustión de recursos: Ataca la infraestructura del servidor, consumiendo su memoria, CPU o conexiones disponibles.

Infraestructura y Despliegue con Contenedores
Arquitectura de Alta Disponibilidad (HA)
Se diseñó una arquitectura de tres capas (3-layer architecture), compuesta por:

Balanceador de carga (LB)
Servidor Web y API
Base de datos MySQL
Para mejorar la disponibilidad y escalabilidad, se utilizó un cluster de bases de datos con Galera Cluster, implementado con dos nodos.