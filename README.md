PROYECTO: AUTENTICACIÓN SOCIAL CON GITHUB

Este proyecto implementa un sistema de login utilizando GitHub como proveedor, Strapi 5 para la gestión de usuarios y Next.js 16 para la interfaz de usuario.

CONFIGURACIÓN DEL BACKEND (STRAPI)
Entrar en la carpeta: backend
Instalar dependencias: npm install
Iniciar servidor: npm run develop
Configurar el Proveedor en http://localhost:1337/admin:
Ir a Settings -> Users & Permissions -> Providers -> GitHub.
Activar "Enabled".
Introducir Client ID y Client Secret de GitHub.
Redirect URL de la App: http://localhost:3000/connect/github/redirect
CONFIGURACIÓN DEL FRONTEND (NEXT.JS)
Entrar en la carpeta: frontend
Instalar dependencias: npm install
Crear archivo .env.local con:
NEXT_PUBLIC_BACKEND_URL=http://localhost:1337
HOST=localhost
Iniciar servidor: npm run dev


FUNCIONAMIENTO DEL PROYECTO
Login: El usuario pulsa en "Login con GitHub" y es redirigido a la plataforma de autorización.
Callback: GitHub devuelve un token a Strapi, que a su vez genera un JWT propio.
Sesión: El Frontend recibe el JWT y lo almacena en una cookie HttpOnly para mayor seguridad.
Protección: Se utiliza un Middleware de Next.js para proteger la ruta /dashboard. Si el usuario no tiene token, es redirigido al inicio.
Logout: Se utiliza una Server Action para eliminar la cookie de sesión y desconectar al usuario.


ESTRUCTURA DE ARCHIVOS CLAVE
frontend/src/middleware.ts: Control de acceso y protección de rutas.
frontend/src/services/user-me-loader.ts: Verificación del token con la API de Strapi.
frontend/src/app/connect/[provider]/redirect/route.ts: Manejador de la respuesta de GitHub.
frontend/src/app/page.tsx: Página principal con acceso a login.
frontend/src/app/dashboard/page.tsx: Panel privado del usuario autenticado.
