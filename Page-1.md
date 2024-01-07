# Manifiesto Reactivo

Los sistemas reactivos son sistemas que se diseñan utilizando principios reactivos para ser más responsivos, resilientes,
elásticos y orientados a mensajes.

Los sistemas construidos basándose en los principios Reactivos son más flexibles, con bajo acoplamiento y escalables. Esto
hace que sean más fáciles de desarrollar y abiertos al cambio. Son bastante más tolerantes a los fallos, y cuando estos ocurren
responden de mejor manera y sin estropear nada. Estos sistemas son altamente responsivos, dando a los usuarios una retroalimentación
efectiva e interactiva.

### **Responsivos:**
El sistema permanece responsivo el mayor tiempo posible. La capacidad de respuesta es la piedra angular del uso y la utilidad,
pero más allá de eso, la capacidad de respuesta significa que los problemas pueden identificarse rápidamente y abordarse de
manera efectiva. Los sistemas responsivos se centran en proporcionar tiempos de respuesta rápidos y consistentes y en establecer
límites superiores confiables para garantizar una calidad de servicio constante. Este comportamiento consistente, a su vez,
simplifica el manejo de errores, garantiza la seguridad para el usuario final y promueve una mejor comunicación.

### **Resilientes:**
El sistema responde a los errores. Esto no se aplica sólo a los sistemas de alta disponibilidad o de misión crítica: cualquier
sistema que no sea resistente no responderá después de una falla. La flexibilidad se logra mediante la replicación, el aislamiento
y la delegación. Las fallas se manejan dentro de cada componente, aislando cada componente de los demás, asegurando que cualquier
parte del sistema pueda fallar y recuperarse sin dañar el sistema en su conjunto. La recuperación de cada componente se transfiere
a otro componente (externo) y la replicación garantiza una alta disponibilidad si es necesario. El cliente del componente no es
responsable de su fallo.

### **Elásticos:**
El sistema sigue siendo sensible a las fluctuaciones de la carga de trabajo. Los sistemas reactivos pueden responder a cambios en
la frecuencia de las solicitudes aumentando o disminuyendo los recursos asignados a las solicitudes de servicio. Esto significa
diseños sin puntos de discordia centralizados ni cuellos de botella, lo que da como resultado la capacidad de dividir o duplicar
componentes y compartir solicitudes entre ellos. Los sistemas reactivos admiten algoritmos de escalamiento tanto predictivos como
reactivos, lo que proporciona métricas de rendimiento significativas en tiempo real. La flexibilidad se logra de manera rentable
mediante el uso de plataformas con hardware y software compartidos.

### **Orientado a mensajes:**
Los sistemas reactivos se basan en mensajes asincrónicos para marcar componentes, lo que proporciona un bajo acoplamiento, aislamiento
y transparencia de ubicación. Estas restricciones también proporcionan un medio para pasar errores a los mensajes. El uso de mensajes
explícitos permite la gestión de carga, la flexibilidad y el control de flujo mediante el modelado y el seguimiento de las colas de
mensajes del sistema y el uso de contrapresión cuando sea necesario. La comunicación transparente basada en la ubicación como herramienta
de comunicación permite que la gestión de fallas funcione con los mismos bloques y semántica en un clúster o un solo nodo. La
transferencia de datos fluida permite a los destinatarios consumir recursos sólo cuando están activos, lo que reduce la sobrecarga
del sistema.