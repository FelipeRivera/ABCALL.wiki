### Listado de historias de arquitectura

| Identificador | Nombre | Descripción | Atributo de Calidad |
|---------------|--------|-------------|---------------------|
| HU01 | Identificación de clientes importantes para la empresa | Como gestor de ABCall, cuando se debe identificar rápidamente a los clientes importantes para la empresa, dado que el sistema opera normalmente, quiero ver los datos de los clientes importantes para brindar un trato preferencial. Esto debe cargarse en un máximo de 1.5 segundos desde que se ingresa la identificación del usuario. | Latencia |

| HU02 | Aislamiento de la información de los usuarios de los clientes | Como gestor de ABCall, cuando un sistema externo a la organización intenta atacar para capturar datos de los usuarios dentro del sistema, dado que el sistema opera normalmente, quiero que los datos estén protegidos contra accesos no autorizados. El porcentaje de datos vulnerables debe ser inferior al 2%. | Seguridad |

| HU03 | Capacidad de manejar 100 llamadas por minuto | Como gestor de ABCall, cuando aumente la demanda de llamadas, dado que el sistema opera normalmente, quiero que el sistema sea capaz de incrementar su capacidad de manejo de llamadas, el sistema debe escalar de 50 a 100 llamadas por minuto, garantizando así que la experiencia del cliente no se vea afectada. | Escalabilidad |

| HU04 | Capacidad de manejar 500 llamadas por minuto | Como gestor de ABCall, cuando aumente la demanda de llamadas, dado que el sistema está operando bajo una falla, quiero que el sistema sea capaz de incrementar su capacidad de manejo de llamadas, el sistema debe escalar de 100 a 500 llamadas por minuto, garantizando así que la experiencia del cliente no se vea afectada. | Escalabilidad |

| HU05 | Capacidad de manejar 500 llamadas por minuto | Como gestor de ABCall, cuando aumente la demanda en caso de promociones, dado que el sistema opera normalmente, quiero que el sistema sea capaz de incrementar su capacidad de manejo de llamadas, el sistema debe escalar de 100 a 500 llamadas por minuto, garantizando así que la experiencia del cliente no se vea afectada. | Escalabilidad |

| HU06 | Automatización de la recepción de PQRs y correos electrónicos | Como gestor de ABCall, cuando el canal de recepción de PQRs y correos electrónicos sea procesado, dado que el sistema opera normalmente, quiero que sea de la forma más automática posible, evitando la intervención de un gestor siempre que sea viable. Además, este procesamiento debe realizarse en menos de 0.5 segundos. | Latencia |

| HU07 | Búsqueda de audio y video de una llamada | Como operario del sistema, cuando se requiera de buscar un audio o un video de una llamada, dado que el sistema opera normalmente, quiero poder visualizar el detalle de los datos retornados por la búsqueda, esto debe suceder en menos de 2 segundos, garantizando así una respuesta rápida y eficiente para mejorar la experiencia del usuario. | Latencia |

| HU08 | Protección de canales de comunicación | Como gestor de ABCall, cuando toda la información en la comunicación a través de otros canales, como correo, chatbot o chat con un gestor sea almacenada, dado que el sistema opera normalmente, quiero que esta información sea protegida contra ataques externos que intenten modificar o borrar datos. Los datos no deben poder ser manipulados sin autorización, y el porcentaje de datos comprometidos en caso de un ataque debe ser inferior al 1%, garantizando así la integridad y seguridad de la información. | Seguridad |

| HU09 | Alta disponibilidad de los servicios | Como cliente, cuando deseo interactuar con el sistema de gestión de clientes de ABCall, dado que el sistema opera normalmente, quiero que este garantice una alta disponibilidad en todos los canales de comunicación posibles. El sistema no debe estar fuera de servicio y debe estar disponible el 99.99% del tiempo, asegurando así un servicio continuo 7x24x365. | Disponibilidad |

| HU10 | Acceso al detalle de facturación de un cliente | Como cliente, cuando deseo poder acceder a mi facturación, dado que el sistema opera normalmente, quiero que al interactuar con el sistema de gestión de clientes de ABCall, el detalle de mi facturación, incluyendo el monto adeudado y los cargos realizados se muestren, esto debe suceder en menos de 2 segundos. | Latencia |

| HU11 | Envió de informes consolidados a los clientes | Como cliente, cuando deseo solicitar el envío de informes consolidados o con filtros particulares en cualquier momento del día, dado que el sistema opera normalmente, quiero que al interactuar con el sistema de gestión de clientes de ABCall, el reporte solicitado sea generado y enviado por el medio elegido, esto debe suceder en menos de 2 segundos. | Latencia |

| HU12 | Procesamiento de 50 informes por minuto | Como gestor de ABCall, cuando se solicite el envío de informes consolidados o con filtros particulares, dado que el sistema opera normalmente, quiero que al interactuar con el sistema de gestión de clientes de ABCall, este debe poder incrementar el procesamiento de los informes, debe de pasar de procesar 10 informes a 50 informes por minuto. | Escalabilidad |

| HU13 | Procesamiento de 100 reportes en intervalos de tiempo | Como gestor de ABCall, cuando se solicite el envío de informes consolidados o con filtros particulares, dado que el sistema está trabajando durante intervalos de 30 minutos, quiero que al interactuar con el sistema de gestión de clientes de ABCall, este debe poder incrementar el procesamiento de los informes, este debe ser capaz de pasar de procesar 50 a 100 informes por minuto. | Escalabilidad |

| HU14 | Almacenamiento e integridad de llamadas de usuarios | Como gestor de ABCall, cuando un usuario no autorizado intente modificar o eliminar información relacionada con las llamadas, dado que el sistema opera normalmente, quiero que se genere una notificación del intento y se protejan los datos. La integridad de esta información debe mantenerse intacta hasta 10 años. | Seguridad |

| HU15 | Disponibilidad ante sobrecarga | Como operador del sistema, cuando las peticiones comiencen a ser omitidas, dado que el sistema opera en sobrecarga, quiero que el sistema sea capaz de notificar las fallas. El tiempo de detección de estas fallas debe ser inferior a 2 segundos. | Disponibilidad |

| HU16 | Disponibilidad ante operación degradada | Como operador del sistema, cuando las peticiones empiecen a mostrar tiempos de respuesta no deseados o respuestas incorrectas, dado que el sistema opera en forma degradada, quiero que el sistema sea capaz de notificar las fallas. El tiempo máximo en que el sistema puede operar en esta situación degradada no debe superar los 2 minutos. | Disponibilidad |
