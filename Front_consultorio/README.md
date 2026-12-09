# Front Consultorio - Aplicacion Web

Frontend academico para la gestion de un consultorio fisioterapeutico.

La aplicacion permite autenticar usuarios, administrar pacientes y turnos, visualizar reportes, subir imagenes y realizar consultas asistidas por IA, todo sobre una experiencia SPA construida con React.

## Objetivo del proyecto

Desarrollar una interfaz moderna de gestion clinica, conectada a una API propia, que demuestre competencias de frontend profesional:

- consumo de API con manejo de estado global,
- validacion de formularios,
- rutas protegidas,
- UX con feedback en tiempo real,
- integracion con modulos de analitica y utilidades IA.

## Stack tecnico

- React 19 + Vite
- Redux Toolkit + React Redux
- React Router
- Axios
- React Hook Form + Joi
- React Toastify
- Recharts + Chart.js
- Bootstrap 5

## Modulos funcionales

- Auth:
  - Login y registro con validacion de formularios.
  - Persistencia de sesion con token JWT en localStorage.
- Dashboard:
  - Vista de estado general del consultorio.
- Turnos:
  - Alta, edicion, eliminacion y cambio de estado.
  - Filtros por fecha y estado, con paginacion.
- Pacientes:
  - Gestion de datos y seguimiento basico.
- Especialidades:
  - Administracion de especialidades de atencion.
- Reportes:
  - Resumen de estados y visualizaciones.
  - Cambio de plan (plus/premium).
- Uploads:
  - Subida de imagenes conectada al backend.
- Groq:
  - Consultas de IA desde la interfaz.

## Arquitectura (resumen)

```text
Front_consultorio/
	src/
		api/
		components/
		features/
		pages/
		routes/
		store/
		validators/
```

## Configuracion local

### 1) Instalar dependencias

```bash
npm install
```

### 2) Configurar entorno

Crear archivo .env en Front_consultorio:

```env
VITE_API_BASE_URL=http://localhost:3000/v1
```

### 3) Ejecutar

```bash
npm run dev
```

## Scripts disponibles

- npm run dev: servidor de desarrollo.
- npm run build: build de produccion.
- npm run preview: previsualizacion del build.
- npm run lint: analisis estatico con ESLint.

## Integracion con backend

El frontend consume la API del modulo SERVIDOR.

- Base URL configurable por VITE_API_BASE_URL.
- Interceptor Axios para agregar Authorization: Bearer token.
- Manejo automatico de 401 para cierre de sesion.

## Estado actual

Proyecto funcional para entorno academico y portafolio, con orientacion a buenas practicas de desarrollo.

Ideal para presentar en LinkedIn y GitHub como demostracion de:

- desarrollo SPA con React,
- integracion API REST,
- manejo de estado global,
- validacion y experiencia de usuario.
