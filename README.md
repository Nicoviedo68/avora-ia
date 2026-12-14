<p align="center">
  <a href="https://cortechcol.com/Avora/demo.php">
    <img src="assets/banner.svg" alt="Avora IA. Vende y arrienda más rápido, con un CRM que entiende tus propiedades." width="1200">
  </a>
</p>

<h1 align="center">Avora IA</h1>

<p align="center">
  CRM inmobiliario con IA para inmobiliarias, agentes y constructoras.<br>
  Producto de <a href="https://cortechcol.com">Cortech</a> · demo pública con datos ficticios.
</p>

<p align="center">
  <a href="https://cortechcol.com/Avora/demo.php"><img alt="Demo en vivo" src="https://img.shields.io/badge/Demo-en%20vivo-22d3ee?style=flat-square&labelColor=040814"></a>
  <img alt="Estado: En producción" src="https://img.shields.io/badge/Estado-En%20producci%C3%B3n-a78bfa?style=flat-square&labelColor=040814">
  <img alt="PHP" src="https://img.shields.io/badge/PHP-8.5-777BB4?style=flat-square&logo=php&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111827">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white">
  <img alt="n8n" src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square">
  <img alt="WhatsApp" src="https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white">
  <img alt="Meta" src="https://img.shields.io/badge/Meta-0668E1?style=flat-square&logo=meta&logoColor=white">
</p>

<p align="center">
  <a href="https://cortechcol.com/Avora/demo.php">
    <img src="assets/demo.gif" alt="Recorrido de la demo pública de Avora IA: inventario de inmuebles, calificación IA de interesados y alertas. Datos ficticios." width="380">
  </a>
</p>

<p align="center">
  <sub>Demo pública del CRM · datos ficticios · <a href="https://cortechcol.com/Avora/demo.php">abrir en vivo</a></sub>
</p>

## Qué es

Avora IA es el CRM inmobiliario con inteligencia artificial de [Cortech](https://cortechcol.com). Reúne propiedades, interesados, visitas y contratos, y captura desde WhatsApp y las redes.

Sirve a inmobiliarias, agentes y constructoras que venden y arriendan. El asesor entra al CRM. El supervisor entra al panel de supervisión (OCP): inventario, interesados con score de IA, embudo de negocios, ocupación y cobros.

Nicolás Cortés Oviedo lo creó y lo desarrolla —diseño, desarrollo e implementación— en Cortech, donde está en producción. La demo del portafolio se abre sin registro y trabaja con datos ficticios.

## Problema que resuelve

Vender y arrendar pide un solo lugar para las propiedades y para la gente que pregunta. Los interesados llegan por WhatsApp y por las redes; además hay visitas, contratos, renovaciones y pagos que no pueden quedar sueltos.

Avora IA captura ese contacto, la IA lo califica por presupuesto y zona, y el equipo sigue la operación en el CRM. El panel de supervisión muestra el inventario, el score, el embudo, la ocupación y los cobros. Las alertas avisan renovaciones y pagos.

## Funcionalidades clave

Publicadas en el portafolio y en la hoja de vida.

**CRM · asesores**

- Propiedades, propietarios e interesados
- Visitas y negocios
- Contratos, pagos y reportes
- Alertas de renovaciones y de pagos

**Panel OCP · supervisores**

- Inventario
- Score de interesados
- Embudo de negocios
- Ocupación y cobros

**Captura, IA y acceso**

- Captura automática desde WhatsApp y las redes (Meta).
- IA que califica interesados por presupuesto y zona.
- En la demo pública, el inventario distingue disponible, reservada, arrendada y vendida, y tipos como apartamento, casa, oficina, local, lote y bodega.
- En esa misma demo, el score se ve como calientes, tibios y fríos, y el interesado puede llegar por WhatsApp, Facebook, Instagram, llamada o portal.
- Ingreso de asesores y de supervisores. La demo del portafolio no pide registro.

## Cómo funciona

El flujo siguiente usa solo piezas que Cortech publica para Avora IA. El detalle y las fuentes están en [docs/arquitectura.md](docs/arquitectura.md).

```mermaid
flowchart LR
  CH["WhatsApp y redes · Meta"] --> MID["n8n / backend PHP"]
  MID --> IA["IA · score por presupuesto y zona"]
  IA --> DB[("MySQL / MariaDB")]
  DB --> CRM["CRM · asesores"]
  DB --> OCP["OCP · supervisión"]
```

La telefonía web del asesor usa JsSIP. Las gráficas del panel, incluido el embudo, usan Highcharts. Nginx publica el CRM y el OCP. El portafolio no nombra el modelo de IA: el diagrama deja esa pieza como IA, que es lo que está escrito.

## Stack

Tal como figura en la [hoja de vida](https://cortechcol.com/CV_Nicolas_Oviedo/) para Avora IA, y en la nota de infraestructura de las apps PHP del CRM y del OCP:

| Pieza | Para qué está publicada |
| --- | --- |
| PHP 8.5 | Backend del CRM y del OCP |
| JavaScript | Interfaz |
| MySQL · MariaDB 11.8 | Datos de las apps PHP del CRM y del OCP |
| n8n | Automatización dentro del stack del producto |
| WhatsApp / Meta | Captura desde WhatsApp y redes |
| JsSIP | Telefonía web del asesor |
| Highcharts | Gráficas del panel de supervisión |
| Nginx | Publica el sitio y las demos |

## Demo en vivo

La demo no pide cuenta. Avisa que los datos son ficticios y que los cambios están desactivados.

| Destino | Enlace |
| --- | --- |
| CRM | [cortechcol.com/Avora/demo.php](https://cortechcol.com/Avora/demo.php) |
| Panel de supervisión | [cortechcol.com/ocp_avora/demo.php](https://cortechcol.com/ocp_avora/demo.php) |
| Video en el portafolio | [Recorrido de 1:28](https://cortechcol.com/_assets/videos/avora-ia.mp4) · propiedades, score IA y supervisión |
| Portafolio | [cortechcol.com](https://cortechcol.com/) · tarjeta Avora IA |
| Preguntas sobre el proyecto | [Agente de soporte](https://cortechcol.com/soporte/) |

El [monitor de servicios](https://cortechcol.com/monitor/) lista Avora IA entre las plataformas en operación.

## Capturas

El GIF de arriba recorre la [demo pública del CRM](https://cortechcol.com/Avora/demo.php):

1. Inventario de inmuebles y tipos de propiedad.
2. Calificación IA de interesados, con el canal por el que llegaron.
3. Alertas, entre ellas pagos vencidos.
4. La portada del producto: captura, score y alertas de renovaciones y contratos.

Nada de lo que se ve ahí es un cliente real. La propia demo lo marca como datos ficticios.

<p align="center">
  <a href="https://cortechcol.com/Avora/demo.php">
    <img src="assets/demo.gif" alt="Misma demo de Avora IA, repetida en la sección de capturas: inventario, score IA y alertas con datos ficticios." width="380">
  </a>
</p>

## Autor

**Nicolás Cortés Oviedo** · [cortechcol.com](https://cortechcol.com) · [LinkedIn](https://www.linkedin.com/in/nicolas-cortes-oviedo) · [nicolasoviedo@cortechcol.com](mailto:nicolasoviedo@cortechcol.com)

Creador y desarrollador de Avora IA (diseño, desarrollo e implementación), bajo la marca Cortech.

[Perfil en GitHub](https://github.com/Nicoviedo68)

## Código fuente privado · Showcase

Este repositorio es una vitrina. El código de producción no se publica: vive en un servidor privado, con credenciales y datos de operación que no van en un repositorio público.

La nota corta está en [NOTICE](NOTICE). No hay archivo de licencia porque el código fuente no está aquí.
