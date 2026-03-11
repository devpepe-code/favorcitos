# Favorcitos - Deploy a Vercel

Plataforma de servicios del hogar para Latinoamérica. Lista para desplegar en Vercel.

## Requisitos previos

1. **Cuenta en Vercel** – [vercel.com](https://vercel.com)
2. **Base de datos PostgreSQL** – Opciones gratuitas:
   - [Vercel Postgres](https://vercel.com/storage/postgres)
   - [Neon](https://neon.tech)
   - [Supabase](https://supabase.com)
   - [Railway](https://railway.app)

## Pasos para desplegar

### 1. Crear base de datos PostgreSQL

Crea una base de datos en cualquiera de los proveedores anteriores y copia la URL de conexión. Debe tener este formato:

```
postgresql://user:password@host:5432/database?sslmode=require
```

### 2. Subir a Vercel

**Opción A: Desde la interfaz de Vercel**

1. Ve a [vercel.com/new](https://vercel.com/new)
2. Importa el repositorio o sube la carpeta `favorcitos-vercel`
3. Configura las variables de entorno (ver paso 3)
4. Haz clic en Deploy

**Opción B: Con Vercel CLI**

```bash
cd favorcitos-vercel
npm i -g vercel
vercel
```

### 3. Variables de entorno en Vercel

En tu proyecto de Vercel → Settings → Environment Variables, añade:

| Variable | Valor | Notas |
|----------|-------|-------|
| `DATABASE_URL` | `postgresql://...` | URL de tu base de datos PostgreSQL |
| `NEXTAUTH_SECRET` | Cadena aleatoria | Genera con: `openssl rand -base64 32` |
| `NEXTAUTH_URL` | `https://tu-dominio.vercel.app` | Tu URL de producción |

### 4. Después del primer deploy

1. Ejecuta el seed para crear usuarios de prueba (opcional):

```bash
# Con DATABASE_URL configurada localmente en .env
cd favorcitos-vercel
npm install
npx prisma db seed
```

2. Credenciales de prueba:
   - **Cliente:** cliente@test.com / password123
   - **Tasker:** tasker@test.com / password123
   - **Admin:** admin@favorcitos.com / password123

## Estructura del proyecto

```
favorcitos-vercel/
├── prisma/           # Schema y migraciones PostgreSQL
├── src/
│   ├── app/          # Rutas Next.js (App Router)
│   ├── components/   # Componentes React
│   └── lib/          # Auth, DB, utils
├── .env.example      # Variables de ejemplo
├── vercel.json       # Configuración Vercel
└── package.json
```

## Solución de problemas

- **Error de build:** Comprueba que `DATABASE_URL` esté configurada en Vercel
- **Error de migración:** Asegúrate de que la base de datos esté accesible desde internet
- **NextAuth:** `NEXTAUTH_URL` debe coincidir con tu dominio de Vercel
