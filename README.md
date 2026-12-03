<div align="center">

# Veristock

**La red de verificación de stock en tiempo real para el comercio de barrio.**

Antes de salir de casa, revisa qué negocio cercano tiene lo que buscas.

[![Demo](https://img.shields.io/badge/Demo-en%20vivo-2D8B71?logo=githubpages&logoColor=white)](https://felirow196.github.io/veristock-mvp_or/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white)
![Estado](https://img.shields.io/badge/estado-MVP-orange)

### [👉 Probar la demo](https://felirow196.github.io/veristock-mvp_or/)

</div>

---

## El problema

Las apps de compra están pensadas para supermercados y grandes cadenas. Los **comercios de barrio** (ferreterías, almacenes, farmacias, petshops) no tienen una forma simple de mostrar su inventario, y los compradores **pierden tiempo y viajes** recorriendo locales sin saber si encontrarán lo que necesitan.

## La solución

Veristock conecta a tres tipos de usuarios en una misma red local:

| Rol | Qué hace |
|:---|:---|
| 🛒 **Comprador** | Busca un producto, ve en el mapa qué negocios cercanos lo tienen y desbloquea su inventario completo, con precios y horario, por un pago pequeño. |
| 🏪 **Empresa** | Publica su inventario gratis y lo mantiene al día para seguir visible. |
| ✅ **Verificador** | Cualquier persona de la zona confirma en terreno si un producto está disponible y gana puntos canjeables por dinero. |

Además incluye **asistencia en ruta**: grúas y vulcanizaciones cercanas que se pueden contactar desde la app.

## Capturas

<div align="center">
<table>
  <tr>
    <td align="center"><img src="docs/capturas/1-login.png" width="190" alt="Inicio de sesión"><br><sub><b>Inicio de sesión</b></sub></td>
    <td align="center"><img src="docs/capturas/2-mapa.png" width="190" alt="Mapa de negocios"><br><sub><b>Mapa de negocios</b></sub></td>
    <td align="center"><img src="docs/capturas/3-busqueda.png" width="190" alt="Búsqueda de un producto"><br><sub><b>Búsqueda de producto</b></sub></td>
    <td align="center"><img src="docs/capturas/4-empresa.png" width="190" alt="Área de empresa"><br><sub><b>Área de empresa</b></sub></td>
  </tr>
</table>
</div>

## Funcionalidades del MVP

- 🗺️ **Mapa interactivo** de Concepción con 48 negocios de ejemplo, filtrables por categoría: farmacias, ferreterías, almacenes, tiendas, petshops y puntos verdes.
- 🔍 **Búsqueda por producto**: muestra en cuántas tiendas está disponible y las 3 más cercanas según tu ubicación.
- 🔓 **Desbloqueo de inventarios**: ver el stock completo de una tienda cuesta $500 e incluye 3 desbloqueos más; cada tienda cercana adicional cuesta $250.
- 🚗 **Asistencia en ruta**: mapa de grúas y vulcanizaciones, con solicitud en línea o fuera de línea y chat con el proveedor.
- ♻️ **Puntos verdes** con sus beneficios asociados.
- 👤 **Perfiles y roles**: registro de verificador, empresa, grúas y vulcanización, cada uno con su propio panel.
- 💬 Mensajes, reclamos, suscripciones, pagos e invitaciones.
- 🌱 **Impacto comunitario**: CO₂ evitado y viajes ahorrados en tu zona.

## Cómo funciona por dentro

Es una **aplicación web estática** (sin servidor ni base de datos), pensada para verse como una app de celular:

| Archivo | Contenido |
|:---|:---|
| `index.html` | Todas las vistas de la app, los modales y la barra de navegación |
| `app.js` | Lógica: mapa, búsqueda, cálculo de distancias, desbloqueos, roles, asistencia en ruta |
| `data.js` | Negocios de ejemplo con ubicación, horario, inventario y precios |
| `styles.css` | Estilos y temas por rol |
| `img/` | Íconos de categorías e ilustraciones |

El mapa usa [Leaflet](https://leafletjs.com/) con datos de [OpenStreetMap](https://www.openstreetmap.org/), y la distancia a cada negocio se calcula con la fórmula de Haversine.

## Ejecutarlo localmente

No necesita instalación. Clona el repositorio y abre `index.html` en el navegador, o levanta un servidor local:

```bash
git clone https://github.com/FeliRow196/veristock-mvp_or.git
cd veristock-mvp_or
python -m http.server 8000
```

Luego visita <http://localhost:8000>. Permite el acceso a tu ubicación para ver los negocios más cercanos.

## Alcance del prototipo

Este repositorio es un **MVP para validar la experiencia**. Por eso:

- Los negocios, inventarios y precios son **datos de ejemplo**.
- El inicio de sesión, los pagos y el saldo son **simulados**: no se procesa dinero ni se guardan datos en un servidor.

La propuesta completa (modelo de negocio, reglas de verificación y reputación, plan de expansión) está en [`VERISTOCK PROYECTO 1.docx`](VERISTOCK%20PROYECTO%201.docx).

## Autor

**Felipe Rubilar Quiroz** · [@FeliRow196](https://github.com/FeliRow196)
