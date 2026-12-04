# HuertoHogar

Tienda online de frutas, verduras y productos orgánicos — proyecto Full-Stack con **React + Vite**, **API Express** y backend **Spring Boot**.

## Estructura del Proyecto

```text
HuertoHogar/
├── huertohogar-app/   # Frontend React + Vite
├── api/               # API Express ligera (products.json + server.js)
├── backend/           # Backend Java Spring Boot (puerto 8080)
├── Dockerfile         # Build multi-stage React + Nginx
├── nginx.conf         # Proxy /api/ hacia el backend Spring Boot
├── ENDPOINTS.md       # Documentación de endpoints REST
└── USER_MANUAL.md     # Manual de usuario
```

## Inicio Rápido

### Frontend (React + Vite)
```bash
cd huertohogar-app
npm install
npm run dev
```

### API Express (Modo Ligero)
```bash
cd api
npm install
node server.js
```

### Backend Spring Boot
```bash
cd backend
./mvnw spring-boot:run
```
