<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# 🔔 Nexus Battles VI — Notifications

**Los avisos del juego: la campana, los correos y los anuncios, sin repetir ninguno.**

<img src="https://img.shields.io/badge/Node.js-24-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js 24" />
<img src="https://img.shields.io/badge/TypeScript-7-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 7" />
<img src="https://img.shields.io/badge/MongoDB-datos-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB datos" />
<img src="https://img.shields.io/badge/Amazon%20SQS-eventos-FF4F8B?style=for-the-badge" alt="Amazon SQS eventos" />
<img src="https://img.shields.io/badge/Pruebas-50%20archivos-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Pruebas 50 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Campana de notificaciones con novedades del catálogo y administración de anuncios" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [📨 Entrega](#-de-evento-a-aviso) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

Notifications escucha lo que pasa en los demás servicios y se lo cuenta al jugador. Si algo falla lo reintenta, y si un mensaje llega dos veces **solo avisa una**.

|                          |                                                                       |
| ------------------------ | --------------------------------------------------------------------- |
| 🔔 **Campana**           | Avisos pendientes, leídos e historial                                 |
| 📧 **Correos**           | Bienvenida, compras, sanciones, recuperación y más, con diseño propio |
| 📣 **Anuncios**          | Banners con fechas de vigencia                                        |
| 🔨 **Subastas**          | Puja superada, límite alcanzado y resultado                           |
| 📚 **Catálogo**          | Productos nuevos, suspendidos o reactivados                           |
| 📮 **Mensajes fallidos** | Se apartan para revisarlos, sin frenar la cola                        |

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/notificaciones.webp" alt="Administración de anuncios" /><br /><sub>Administración de anuncios</sub></td>
<td align="center" width="50%"><img src="docs/media/subastas.webp" alt="Subastas activas" /><br /><sub>Las subastas avisan al instante</sub></td>
</tr>
</table>

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Un proceso que consume colas, **sin NestJS**: para este trabajo no hacía falta un framework. Mantiene la misma arquitectura hexagonal que los demás.

```mermaid
flowchart LR
  sqs["📨 Amazon SQS"] -->|"eventos"| entrada
  otros["🔨 Auction · 🛒 Commerce<br/>⚔️ Combat · 🔐 Account"] -->|"HTTP interno"| entrada
  web["🎮 Web"] -->|"campana"| entrada
  subgraph srv["🔔 Notifications"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>aviso, anuncio, plantilla"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> base[("MongoDB")]
  salida -->|"entrega"| mail["📧 Correo<br/>SMTP o Amazon SES"]
  salida -->|"quién tiene el producto"| inv["🎒 Player-Inventory"]
```

- Cada mensaje lleva un identificador: **repetirlo no repite el aviso**.
- El número de intento lo da la cola, no la memoria del proceso: reiniciar no pone el contador a cero.
- Un mensaje mal formado **no se reintenta**; uno que falló por la red, sí.
- Las variables de las plantillas se escapan siempre, para que un apodo no pueda inyectar HTML.

## 📨 De evento a aviso

```mermaid
flowchart LR
  a["Mensaje"] --> b{"¿Bien<br/>formado?"}
  b -->|"no"| x["Apartado"]
  b -->|"sí"| c{"¿Ya se<br/>envió?"}
  c -->|"sí"| y["Se ignora"]
  c -->|"no"| d["Se envía"]
  d -->|"fallo pasajero"| e["Espera<br/>creciente"] --> d
  d -->|"5 intentos"| x
  d -->|"entregado"| z["Se registra"]
```

## 🔧 Cómo se hizo

A cargo de **Team Alfa**. Fue además el banco de pruebas de **TypeScript 7**: compila con la versión nueva y mantiene la 6 para las herramientas que aún la necesitan.

**Lo que se complicó**

- **Un interruptor para dos colas.** Conectar los eventos del catálogo a SQS obligaba a mover también los correos, algo que nadie había aprobado. Se separó en dos configuraciones independientes.
- **No siempre se puede enviar.** AWS no concedió el permiso para escribir a cualquier dirección. El correo funciona con destinatarios verificados y la campana cubre el resto.
- **Un error que no decía nada.** Las confirmaciones de compra fallaban y el registro solo decía «falló». Guardar la causa real fue la mitad del arreglo.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24**. Guarda en memoria y usa un correo ficticio, así que no hace falta Docker ni AWS:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Notifications.git
cd Nexus-Battle-Notifications
npm ci
npm run build
npm start
```

En otra terminal, envía el mismo aviso **dos veces**:

```bash
curl -X POST http://localhost:3001/dev/enqueue \
  -H 'content-type: application/json' \
  -d '{"notificationId":"demo-1","idempotencyKey":"demo-1","templateId":"account-welcome","recipient":"ana@example.com","variables":{"displayName":"Ana"}}'
```

En el registro verás `notification_sent` la primera vez y `notification_duplicated` la segunda.

|                     |                                      |
| ------------------- | ------------------------------------ |
| Estado del servicio | <http://localhost:3001/health/ready> |
| Versión             | <http://localhost:3001/version>      |

La campana y los anuncios se activan con las variables `CATALOG_NOTIFICATIONS_*` de `.env.example`, que requieren MongoDB y Cognito.

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
npm run test:unit
npm run test:integration
npm run test:coverage   # falla por debajo del 80 %
npm run test:db         # MongoDB real con Testcontainers; requiere Docker
```

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/
├── domain/          Aviso, anuncio y reglas de reintento, sin dependencias
├── application/     Casos de uso y puertos
├── adapters/        Colas, correo, plantillas y MongoDB
├── infrastructure/  Configuración, servidores HTTP y arranque
└── worker.ts        Punto de entrada
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): contratos, configuración y detalle de cada historia
- [Arquitectura](docs/architecture.md) · [Confirmación de compra](docs/purchase-confirmation.md)
- [Seguimiento de subastas](docs/HU-68-CHANGELOG.md) · [Confirmaciones de subasta](docs/HU-92.2-confirmaciones-subasta.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                                | Qué hace                                   | Datos / tecnología |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Registro, sesión, roles y sanciones        | PostgreSQL         |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Productos, habilidades y su administración | MongoDB            |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comentarios, reseñas y moderación          | PostgreSQL         |
| 🔔  | **Notifications** ← estás aquí                                             | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/STICHWAR"><img src="https://github.com/STICHWAR.png?size=120" width="64" alt="STICHWAR" /><br /><sub><b>STICHWAR</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/Santiagovi2006"><img src="https://github.com/Santiagovi2006.png?size=120" width="64" alt="Santiagovi2006" /><br /><sub><b>Santiagovi2006</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/guishe2207"><img src="https://github.com/guishe2207.png?size=120" width="64" alt="guishe2207" /><br /><sub><b>guishe2207</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/mateo181230-cmyk"><img src="https://github.com/mateo181230-cmyk.png?size=120" width="64" alt="mateo181230-cmyk" /><br /><sub><b>mateo181230-cmyk</b></sub></a><br /><sub>Team Beta</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Notifications** listens to the other services of Nexus Battles VI and tells players what happened: in-app alerts, emails and announcements.

- **Idempotent consumer:** the same message twice means one alert.
- **Honest retries:** temporary failures back off; malformed messages go straight to the dead-letter list.
- **Safe templates:** variables are always escaped.
- **A plain Node.js worker**, no framework, compiled with TypeScript 7.
- **Clean + Hexagonal**, 50 test files and an 80% coverage floor.

**Run it:** `npm ci && npm run build && npm start` with Node.js 24. It uses in-memory queues and a fake mailer by default; health at <http://localhost:3001/health/ready>.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                                 | What it does                            | Data / tech     |
| --- | -------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | The app: everything the player sees     | React           |
| 🔐  | [Account](https://github.com/Dabji/Nexus-Battle-Account)                   | Sign-up, sessions, roles and sanctions  | PostgreSQL      |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory      | MongoDB         |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Products, skills and their back office  | MongoDB         |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Cart, orders and simulated checkout     | PostgreSQL      |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Turn-based battles, chat and combat AI  | MongoDB         |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Missions, difficulties and rewards      | PostgreSQL      |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Double-elimination tournaments          | PostgreSQL      |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Auctions, bids and auto-bid             | PostgreSQL      |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Credits, holds and stakes               | PostgreSQL      |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comments, reviews and moderation        | PostgreSQL      |
| 🔔  | **Notifications** ← you are here                                           | In-app alerts and emails                | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | In-house Python assistant, no LLM       | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS with Terraform, ADRs and deployment | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, user stories and Scrum         | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
