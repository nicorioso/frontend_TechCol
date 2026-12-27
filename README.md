# TechCol · Frontend

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20.19%2B-5FA04E?logo=nodedotjs&logoColor=white)

Aplicación web de **TechCol**, una tienda en línea de componentes de computador orientada a Colombia. Incluye la tienda pública, la cuenta del cliente y un panel de administración.

La API que consume vive en un repositorio aparte: [Backend_TechCol](https://github.com/nicorioso/Backend_TechCol).

## Contenido

- [Funcionalidades](#funcionalidades)
- [Tecnologías](#tecnologías)
- [Arquitectura](#arquitectura)
- [Rutas](#rutas)
- [Puesta en marcha](#puesta-en-marcha)
- [Variables de entorno](#variables-de-entorno)
- [Comandos](#comandos)
- [Sesión y permisos](#sesión-y-permisos)
- [Carrito y pago](#carrito-y-pago)
- [SEO](#seo)
- [Despliegue](#despliegue)
- [Limitaciones conocidas](#limitaciones-conocidas)
- [Equipo](#equipo)

## Funcionalidades

**Tienda**

- Inicio, catálogo y detalle de producto.
- Búsqueda, filtros por categoría, precio y disponibilidad, y ordenamiento.
- Carrito disponible con o sin sesión iniciada.
- Pago con PayPal y precios en pesos colombianos y dólares.
- Tema claro y oscuro, según la preferencia del sistema o la elección del usuario.

**Cuenta**

- Registro e inicio de sesión con código de verificación por correo o SMS.
- Acceso con Google y recuperación de contraseña.
- Perfil, historial de pedidos y descarga de facturas en PDF.

**Administración**

- Indicadores, gráfico de ventas, productos más vendidos y registro de auditoría.
- Gestión de clientes, administradores, productos y pedidos, y consulta de carritos.

## Tecnologías

| Área | Herramienta |
|---|---|
| Interfaz | React 19, Tailwind CSS 3.4, Lucide |
| Construcción | Vite 7, vite-prerender-plugin |
| Navegación | React Router 7 |
| Estado | Hooks y contexto de React, Zustand |
| Comunicación con la API | Axios |
| Gráficos y documentos | Recharts, jsPDF |
| SEO | react-helmet-async |
| Calidad | ESLint 9 |
| Despliegue | Docker, Nginx |

## Arquitectura

Todas las llamadas a la API pasan por una instancia compartida de Axios, cuyos interceptores agregan el token y renuevan la sesión. La mayoría se agrupa en servicios; algunas consultas del panel de administración usan la instancia directamente.

```mermaid
flowchart LR
    P[Páginas] --> C[Componentes]
    P --> H[Hooks]
    C --> H
    H --> S[Servicios]
    C --> S
    S --> X[Axios e interceptores]
    H --> X
    X --> B[API de TechCol]
    S --> N[Servicio de analítica]
    S --> E[Tasa de cambio]
```

```text
src/
├── assets/       Imágenes e iconos
├── components/   Componentes de interfaz, autenticación, catálogo y paneles
├── config/       Entorno, reCAPTCHA y cabeceras de seguridad
├── context/      Contexto de autenticación
├── hooks/        Lógica reutilizable de sesión, entidades, pedidos y tema
├── layouts/      Páginas completas
├── routes/       Protección de rutas por sesión y rol
├── seo/          Metadatos, datos estructurados y prerenderizado
├── services/     Acceso a la API y a servicios externos
├── store/        Estado global con Zustand
├── utils/        Sesión, moneda, teléfono y almacenamiento
└── routes.jsx    Definición de rutas
```

Cada entidad del panel de administración se define en `src/services/entities/definitions/`, donde se declaran sus campos y operaciones.

## Rutas

| Ruta | Acceso | Página |
|---|---|---|
| `/` | Público | Inicio |
| `/products` | Público | Catálogo |
| `/products/:id` | Público | Detalle de producto |
| `/contact` | Público | Contacto |
| `/cart` | Público | Carrito |
| `/checkout` | Público; pagar exige una cuenta de cliente | Pago |
| `/auth/login` | Público | Inicio de sesión |
| `/auth/register` | Público | Registro |
| `/auth/password-recovery` | Público | Recuperación de contraseña |
| `/user/profile`, `/user/settings` | Cliente | Perfil y configuración |
| `/user/entities`, `/user/entities/:entity` | Cliente | Información de la cuenta |
| `/admin/profile`, `/admin/settings` | Administrador | Panel y configuración |
| `/admin/entities`, `/admin/entities/:entity` | Administrador | Gestión de entidades |

Las páginas se cargan de forma diferida, excepto el inicio. Una ruta desconocida redirige al inicio.

## Puesta en marcha

### Requisitos

- Node.js 20.19 o superior de la versión 20, o 22.12 en adelante
- La [API de TechCol](https://github.com/nicorioso/Backend_TechCol) en ejecución

### Instalación

```bash
git clone https://github.com/nicorioso/frontend_TechCol.git
cd frontend_TechCol
npm ci
npm run dev
```

La aplicación queda disponible en `http://localhost:5173` y busca la API en `http://localhost:8080/api`.

El repositorio incluye un `.env` con valores de desarrollo. Para usar los tuyos, crea un archivo `.env.local`: Vite le da prioridad y Git lo ignora.

## Variables de entorno

La plantilla está en [`.env.example`](.env.example).

| Variable | Momento | Uso |
|---|---|---|
| `VITE_API_URL` | Compilación | Dirección de la API. Por defecto, `http://localhost:8080/api` en desarrollo y `/api` en producción |
| `VITE_RECAPTCHA_SITE_KEY` | Compilación | Clave pública de reCAPTCHA v2. Debe corresponder a la clave secreta de la API |
| `VITE_SITE_URL` | Compilación | Dirección pública del sitio, usada en los metadatos |
| `VITE_UPLOADS_PATH` | Compilación | Ruta de las imágenes de productos |
| `VITE_ANALYTICS_API_URL` | Compilación | Dirección del servicio de analítica |
| `VITE_DEBUG` | Compilación | Muestra la configuración en la consola |
| `BACKEND_UPSTREAM` | Ejecución | Servidor al que Nginx reenvía `/api` |
| `PORT` | Ejecución | Puerto en el que escucha Nginx |

Las variables de compilación quedan incluidas en el JavaScript público. **No guardes secretos en ellas.**

## Comandos

| Comando | Acción |
|---|---|
| `npm run dev` | Inicia el servidor de desarrollo |
| `npm run build` | Genera la versión de producción en `dist/` |
| `npm run preview` | Sirve `dist/` en local, con las cabeceras de seguridad |
| `npm run lint` | Analiza el código con ESLint |

`npm run preview` usa el puerto 4173. Para que la API acepte sus peticiones, agrega `http://localhost:4173` a `CORS_ALLOWED_ORIGINS` en el backend.

## Sesión y permisos

- El token de acceso y los datos del usuario se guardan en `localStorage`. El token de renovación permanece en una cookie `HttpOnly` que JavaScript no puede leer.
- Si al token le quedan 60 segundos o menos, se renueva antes de enviar la petición. Las peticiones simultáneas comparten una sola renovación.
- Ante una respuesta `401` o `403`, se renueva la sesión y se reintenta una vez. Si la renovación falla, se vuelve al inicio de sesión.
- `RequireAuth`, `RequireAdmin` y `RequireUser` controlan el acceso a las rutas privadas. La autorización definitiva siempre la aplica la API.

## Carrito y pago

1. El carrito se guarda en el navegador, separado por usuario. Con la sesión iniciada, los productos agregados también se envían a la API.
2. El resumen calcula un IVA del 19 % y un envío de $15.000 COP, gratuito cuando el subtotal supera $250.000 COP.
3. Al confirmar, el carrito se sincroniza con la API y se crea la orden de PayPal.
4. El cliente aprueba el pago en PayPal y vuelve a `/checkout`, donde se captura la orden y se muestra el resultado.

Los valores en dólares usan una tasa de cambio externa que se consulta cada minuto. Si no está disponible, se aplica una tasa de referencia de 4.000 COP por dólar.

## SEO

- Las rutas `/` y `/products` se prerenderizan durante la compilación, con título, descripción, URL canónica y etiquetas para redes sociales.
- Cada página actualiza sus metadatos con `SeoHead`. Las páginas privadas, el carrito y el pago se excluyen de los buscadores.
- `public/` contiene `robots.txt` y `sitemap.xml`.

## Despliegue

El [`Dockerfile`](Dockerfile) compila la aplicación con Node.js y la sirve con Nginx, que además reenvía `/api` al backend. Así, el navegador usa un solo dominio.

```bash
docker build \
  --build-arg VITE_RECAPTCHA_SITE_KEY=<clave-pública> \
  --build-arg VITE_SITE_URL=https://tu-dominio.com \
  -t techcol-frontend .

docker run --rm -p 8081:8080 \
  -e PORT=8080 \
  -e BACKEND_UPSTREAM=http://<servidor-backend>:8080 \
  techcol-frontend
```

La configuración de Nginx está preparada para Railway en [`nginx.railway.conf.template`](nginx.railway.conf.template). El repositorio también define cabeceras de seguridad para Vercel (`vercel.json`) y para plataformas compatibles con `public/_headers`. En esos casos, `VITE_API_URL` debe apuntar a la dirección completa de la API.

## Limitaciones conocidas

- **Importe del pago:** el total de esta aplicación incluye IVA, envío y conversión a dólares, pero la API crea la orden de PayPal con el subtotal del carrito y sin convertir la moneda. Debe corregirse antes de aceptar pagos reales.
- **Contacto:** el formulario valida los datos, pero todavía no los envía.
- **Analítica:** el servicio que alimenta el panel y las exportaciones a Excel y CSV no forma parte de este repositorio. Sin él, el panel calcula los indicadores con los pedidos y productos de la API, y las exportaciones no están disponibles.
- **Medios de pago:** solo está disponible PayPal.
- **Calidad:** no hay pruebas automatizadas y ESLint informa errores pendientes de corregir.

## Equipo

TechCol es un proyecto desarrollado en equipo entre agosto de 2025 y abril de 2026. Consulta las [personas que contribuyeron](https://github.com/nicorioso/frontend_TechCol/graphs/contributors).
