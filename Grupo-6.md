
## Integrantes:

* Edna Katherine Conde Vega​ - [e.condev@uniandes.edu.co](mailto:e.condev@uniandes.edu.co)
* Santiago Patiño Hernandez​ - [s.patino@uniandes.edu.co](mailto:s.patino@uniandes.edu.co)
* Nicolas Alexander Ibarra Portilla​ - [n.ibarra@uniandes.edu.co](mailto:n.ibarra@uniandes.edu.co)
* Felipe Villalba Gil - [g.villalbag@uniandes.edu.co](mailto:g.villalbag@uniandes.edu.co)

# Semana 1: Historias de usuario de arquitectura.

## [Backlog](https://github.com/users/gvillalbag94/projects/1/views/1)

### Historias de usuario

| Código | Nombre | Descripción |
|-------------------|----------------------|----------------------|
| [ARQ001](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/1)    |  Escalabilidad del sistema |  Como administrador, cuando el sistema reciba hasta 500 llamadas por minuto dado que el sistema opera en sobrecarga quiero que el sistema maneje todas las llamadas sin interrupciones  para asegurar todas las llamadas sean atendidas eficientemente.  Esto debe suceder el 100% de las veces.  | 
| [ARQ002](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/2)    |  Alta disponibilidad |  Como cliente, cuando un usuario acceda a los canales dado que el sistema opera normalmente quiero que el sistema se encuentre disponible para que el usuario pueda utilizar el servicio. Esto debe suceder 7x24x365 | 
| [ARQ003](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/3)    |  Seguridad de datos | Como cliente, cuando registro información sensible dado que el sistema opera normalmente quiero que el sistema almacene de manera segura la información para evitar accesos no autorizados. Esto debe suceder el 100% de las veces.  | 
| [ARQ004](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/4)    |  Integración de APIs |  Como cliente, cuando consulto la información de un usuario dado que el sistema opera normalmente quiero que el sistema entregue la información solicitada para brindar una mejor atención a los usuarios. Esto debe suceder el 100% de las veces. | 
| [ARQ005](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/5)    |  Optimización de Latencia |  Como gestor del callcenter, cuando consulto la información de un usuario dado que el sistema opera normalmente quiero identificar el indicador de importancia del usuario para darle la atención que requiere. Esto debe suceder en menos de 1.5 segundos. | 
| [ARQ006](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/6)    |  Gestión de Carga |  Como administrador, cuando el sistema reciba hasta 100 llamadas por minuto dado que el sistema opera normalmente, quiero que el sistema maneje las llamas entrantes para que los usuarios reciban una respuesta. Esto debe suceder el 100% de las veces. | 
| [ARQ007](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/10)    |  Almacenamiento y recuperación de datos |  Como cliente, cuando un usuario realiza una llamada dado que el sistema opera normalmente quiero que el sistema grabe y almacene la llamada para tener un registro histórico de los últimos 10 años. Esto debe suceder el 100% de las veces. | 
| [ARQ008](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/9)    |  Almacenamiento y recuperación de datos |  Como administrador, cuando solicite los audios de llamadas de un gestor dado que el sistema opera normalmente quiero que el sistema realice la búsqueda para detectar fallas en la atención ofrecida por el gestor. Esto debe suceder en menos de 2 segundos. | 
| [ARQ009](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/8)    |  Configuración del sistema |  Como administrador, cuando un cliente desee personalizar la atención al usuario dado que el sistema opera normalmente quiero que el sistema permita la configuración de los textos de saludo y cierre que los gestores utilizan en las llamadas  para ofrecer un servicio personalizado. Esto debe suceder el 100% de las veces.  | 
| [ARQ010](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/7)    |  Monitoreo en tiempo real |  Como administrador, cuando ingrese al sistema dado que el sistema opera normalmente quiero monitorear los servicios para garantizar que estén disponibles para los usuarios. Esto debe suceder 7x24x365. | 


# Semana 2: Historias de usuario de disponibilidad.

## [Backlog](https://github.com/users/gvillalbag94/projects/1/views/8)

### Historias de usuario

| Código | Nombre | Descripción |
|-------------------|----------------------|----------------------|
| [ARQ-DIS-001](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/12)    |  Detección de Falla en la Consulta de Información de Usuario |  Cuando falla la consulta de información de un usuario   dado que el sistema opera normalmente  quiero detectar la falla en el componente de consulta   para tomar las acciones correctivas.    Esto debe suceder en menos de 1 segundo.   | 
| [ARQ-DIS-002](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/14)    |  Recuperación del Componente de Facturación |  Cuando se detecta una falla en el componente de facturación de un cliente dado que el sistema opera normalmente quiero recuperar el sistema de esa falla para que continue gestionando sus pagos. Esto debe suceder el 99.9% de las veces. | 
| [ARQ-DIS-003](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/16)    |  Detección de Falla en el Componente de Informes | Cuando falla el envío de un informe desde la aplicación web dado que el sistema opera normalmente quiero detectar la falla en el componente de informes para tomar las acciones correctivas. Esto debe suceder en menos de 1 segundo.  | 
| [ARQ-DIS-004](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/18)    |  Detección de Falla en el Servicio de Inteligencia Artificial |  Cuando el servicio de inteligencia artificial generativa deje de enviar soluciones a los clientes dado que el sistema opera normalmente quiero que el sistema de monitoreo detecte la falla para tomar las acciones correctivas Esto debe suceder en 0.5 segundos. | 
| [ARQ-DIS-005](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/19)    |  Detección de Falla en el Tablero de Control |  Cuando accedo al tablero de control de la aplicación y no muestra los reportes completos dado que el sistema opera normalmente quiero que el sistema detecte la falla para tomar las acciones correctivas Esto debe suceder en menos de 1 segundo | 
| [ARQ-DIS-006](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/21)    |  Recuperación del Componente de PQR |  Cuando se detecten fallas en el componente de PQR, dado que el sistema opera normalmente quiero que el sistema se recupere de la falla para asegurar que las solicitudes sean respondidas. Esto debe suceder el 99.9% de las veces. | 
| [ARQ-DIS-007](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/22)    |  Recuperación de Falla en Canales de Comunicación |Cuando se detecte una falla por canales de comunicación diferentes a llamadas dado que el sistema opera normalmente quiero que el sistema se recupere de la falla para evitar exceder el tiempo acumulado fuera de servicio. Esto debe suceder el 99.9% de las veces. | 
| [ARQ-DIS-008](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/20)    |  Recuperación del Componente de Tableros e Informes |Cuando se detecte una falla que impida el procesamiento de reportes en el componente de tableros e informes dado que el sistema opera normalmente quiero que el sistema se recupere para continuar con el procesamiento del número de reportes establecido. Esto debe suceder el 99.9% de las veces. | 
| [ARQ-DIS-009](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/17)    |  Detección de Falla en el Registro de PQR |  Cuando falla el registro de un PQR dado que la plataforma opera normalmente quiero que el sistema detecte la falla para tomar acciones correctivas. Esto debe suceder en menos de 1 segundo.  | 
| [ARQ-DIS-010](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/15)    |  Detección de Desconexión de Servidor |  Cuando un servidor se desconecta o deja de responder dado que la plataforma opera normalmente quiero que el sistema identifique la desconexión del servidor para tomar acciones correctivas Esto debe suceder en menos de 1 segundo. | 
| [ARQ-DIS-011](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/13)    |  Detección de Falla por Sobrecarga de Llamadas |  Cuando se detecta una falla en un servidor dado que la plataforma opera normalmente quiero que el sistema inicie un protocolo de recuperación para que la operación de la plataforma no se vea interrumpida. Esto debe suceder el 99.9% de las veces. | 
| [ARQ-DIS-012](https://github.com/gvillalbag94/MSIW4202-AADS-ABCall/issues/11)    |  Detección de Falla por Sobrecarga de Llamadas |  Cuando el sistema genere errores al recibir más de 300 llamadas dado que el sistema opera en sobrecarga quiero que el sistema detecte el tipo de falla para tomar acciones correctivas. Esto debe suceder en menos de 1 segundo. | 