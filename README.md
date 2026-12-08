# Heyters

**Plataforma web para batallas de freestyle rap en tiempo real.** Los MCs crean o se unen a batallas 1 vs 1, 2 vs 2 u Open Mic, compiten por video y audio en vivo, el público vota y chatea durante cada round, y los resultados alimentan rankings y logros.

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js_+_Express-339933?logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socket.io)
![WebRTC](https://img.shields.io/badge/WebRTC-LiveKit-333333?logo=webrtc)
![Mercado Pago](https://img.shields.io/badge/Mercado_Pago-00B1EA?logo=mercadopago&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel)

🔗 **Frontend en producción:** [heyters.vercel.app](https://heyters.vercel.app)

![Portada de Heyters](docs/capturas/home.png)
![Funcionalidades](docs/capturas/features.png)

## Funcionalidades

- **Batallas en vivo** con video y audio por WebRTC (LiveKit), rounds cronometrados y modos 1v1, 2v2 y Open Mic.
- **Tiempo real con Socket.IO:** chat, votación del público y estado de la batalla sincronizados entre todos los participantes, con adaptador Redis para escalar horizontalmente.
- **Cuentas seguras:** registro con verificación de correo, recuperación de contraseña, JWT con refresh tokens y contraseñas con bcrypt.
- **Pagos y suscripciones Pro** con Mercado Pago (checkout y webhooks), con Stripe como alternativa.
- **Rankings, logros y notificaciones**, con roles por batalla (MCs, moderador y espectadores).
- **Panel administrativo** con moderación, estadísticas de la plataforma y reportes en PDF.

## Arquitectura

```mermaid
flowchart LR
  FE[Frontend · React + Vite · Vercel] -- REST + JWT --> API[API · Node.js + Express · Railway]
  FE <-- Socket.IO --> API
  FE <-- WebRTC --> LK[LiveKit]
  API -- tokens de sala --> LK
  API --> PG[(PostgreSQL)]
  API --> RD[(Redis · sesiones y pub/sub)]
  API <-- webhooks --> MP[Mercado Pago]
  API --> MAIL[Correo transaccional · Resend]
```

El backend sigue una separación por capas `routes → controllers → services → db`, con middlewares de validación (`express-validator`), seguridad (Helmet, CORS, HPP, rate limiting, sanitización de entrada) y logging estructurado con Winston.

**Modelo de datos (PostgreSQL):** usuarios, planes, suscripciones, pagos, batallas, participantes, rounds, votos, eventos y entradas, comentarios y reacciones, logros, notificaciones, refresh tokens y registro de auditoría ([`backend/db/schema.sql`](backend/db/schema.sql)).

## Ejecutar localmente

Requisitos: Node.js 20+, PostgreSQL y, opcionalmente, Redis y una cuenta de LiveKit.

```bash
# Backend
cd backend
cp .env.example .env        # completa DATABASE_URL, JWT_SECRET y las claves que uses
npm install
psql "$DATABASE_URL" -f db/schema.sql
npm run dev                 # http://localhost:4000

# Frontend
cd ../frontend
npm install
echo "VITE_API_URL=http://localhost:4000" > .env.local
npm run dev                 # http://localhost:5173
```

## Estructura

```text
backend/
  routes/ controllers/ services/   API REST por recurso (auth, batallas, pagos, eventos, logros…)
  middleware/                      autenticación, validación y seguridad
  db/                              esquema, migraciones y datos semilla
frontend/
  src/pages/                       páginas de la app (batalla, rankings, perfil, pagos, admin…)
  src/api/                         cliente HTTP con interceptores
docs/planificacion/                planificación y carta Gantt del proyecto
```

## Estado

El frontend sigue publicado en Vercel. El backend estuvo desplegado en Railway y hoy no está activo, así que en la versión en línea no se puede iniciar sesión. El proyecto completo funciona en local con los pasos anteriores.

---

Desarrollado por **Carlos González Uribe** · [github.com/colacaino](https://github.com/colacaino)
