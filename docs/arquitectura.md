# Arquitectura publicada de Avora IA

Este documento amplía el diagrama del README con lo que Cortech publica sobre Avora IA. No es un volcado del servidor privado: no hay direcciones de red, rutas internas, credenciales ni datos de clientes.

## Qué se conecta

Avora IA es un CRM inmobiliario con dos frentes publicados:

- **CRM**, para asesores: propiedades, propietarios, interesados, visitas, negocios, contratos, pagos, alertas y reportes.
- **Panel de supervisión (OCP)**, para supervisores: inventario, score de interesados, embudo de negocios, ocupación y cobros.

La captura llega desde **WhatsApp y las redes (Meta)**. La IA **califica a los interesados por presupuesto y zona** y deja un score. El portafolio no nombra el modelo ni el proveedor, así que aquí la pieza se llama IA y no una marca.

El stack publicado del producto es PHP, JavaScript, MySQL, WhatsApp / Meta, n8n, JsSIP y Highcharts. En la hoja de vida, Nginx y PHP 8.5-FPM sirven las demos, y MariaDB 11.8 guarda los datos de las apps PHP del CRM y del OCP.

## Diagrama

```mermaid
flowchart LR
  CH["WhatsApp y redes · Meta"] --> MID["n8n / backend PHP"]
  MID --> IA["IA · score por presupuesto y zona"]
  IA --> DB[("MySQL / MariaDB")]
  DB --> CRM["CRM · asesores"]
  DB --> OCP["OCP · supervisión"]
```

Lectura, de izquierda a derecha, solo con piezas publicadas:

1. **Canales.** El interesado escribe por WhatsApp o por las redes. En la demo pública también se ven llegada por llamada y por portal.
2. **n8n / backend PHP.** n8n está en el stack del producto. El CRM y el OCP son aplicaciones PHP. El [monitor de servicios](https://cortechcol.com/monitor/) vigila, entre otras, la plataforma Avora: webhooks de WhatsApp/Meta y errores de PHP, Nginx y n8n.
3. **IA.** Califica por presupuesto y zona. En la demo, el resultado se agrupa en calientes, tibios y fríos.
4. **Base de datos.** MySQL en la ficha del producto. MariaDB 11.8 es el motor publicado para las apps PHP del CRM y del OCP.
5. **CRM y OCP.** El asesor opera el día a día. El supervisor mira inventario, score, embudo, ocupación y cobros. Hay alertas de renovaciones y de pagos.

JsSIP es la telefonía web del puesto del asesor. Highcharts dibuja las gráficas del panel, incluido el embudo. No forman un paso aparte de la captura: acompañan al CRM y al OCP.

Nginx publica el sitio y las demos. La demo se abre sin registro, marca los datos como ficticios y deja los cambios desactivados.

## Dónde está publicado

| Pieza | Dónde se lee |
| --- | --- |
| CRM: propiedades, arriendos y ventas, captura, visitas y alertas de contratos | [Inicio de Cortech](https://cortechcol.com/), tarjeta Avora IA |
| Panel: inventario, score IA, embudo, ocupación y cobros | [Inicio de Cortech](https://cortechcol.com/), tarjeta Avora IA |
| Módulos, stack y rol de autor | [Hoja de vida](https://cortechcol.com/CV_Nicolas_Oviedo/) |
| Portada: calificación por presupuesto y zona, alertas de renovaciones y pagos | [Avora IA](https://cortechcol.com/Avora/) |
| Demo del CRM, sin registro | [cortechcol.com/Avora/demo.php](https://cortechcol.com/Avora/demo.php) |
| Demo del panel de supervisión | [cortechcol.com/ocp_avora/demo.php](https://cortechcol.com/ocp_avora/demo.php) |
| Avora listada entre las plataformas en operación | [Monitor de servicios](https://cortechcol.com/monitor/) |
| Preguntas sobre los proyectos del portafolio | [Agente de soporte](https://cortechcol.com/soporte/) |

El agente de [soporte](https://cortechcol.com/soporte/) responde sobre los proyectos de Cortech, entre ellos Avora IA, a partir de la documentación del portafolio. Su propio stack (el del agente RAG) no es el stack de Avora IA.

## Qué queda fuera

El código de producción, las claves, los datos reales de operación y la topología interna del servidor no están en este repositorio. [Código fuente privado · Showcase](../NOTICE).
