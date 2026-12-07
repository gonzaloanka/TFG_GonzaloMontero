# StreamFútbol

Plataforma de streaming de fútbol que hice como Trabajo de Fin de Grado en Ingeniería del Software (mención en Ciberseguridad) en la U-tad.

La idea parte de un problema real: para frenar la piratería del fútbol se bloquean direcciones IP, pero con una VPN se esquiva en segundos y, con el CG-NAT de muchas operadoras, al bloquear una IP se bloquea también a gente que no ha hecho nada. Este proyecto controla el acceso por la identidad del usuario y no por su IP. Además vigila cómo se usa cada cuenta y la bloquea sola si detecta que se está compartiendo.

## Cómo detecta las cuentas compartidas

Mientras se ve un partido, el reproductor avisa al servidor cada 15 segundos. Con esos avisos el servidor va sumando puntos de riesgo a la cuenta según lo que detecta:

| Evento | Puntos |
|---|---|
| 2 sesiones a la vez | +10 |
| Sesión desde otra ciudad en menos de 1 hora | +15 |
| Más de 4 dispositivos en 24 horas | +15 |
| Sesión desde un país distinto al habitual | +20 |
| 3 o más sesiones a la vez | +25 |
| Más de 7 dispositivos en 7 días | +25 |

Al pasar de 50 puntos la cuenta se bloquea y el vídeo se corta en todos los dispositivos. Si el mismo evento se repite en menos de 5 minutos, no se cuenta dos veces. En las pruebas, una cuenta usada en dos navegadores a la vez quedaba bloqueada en menos de 15 segundos.

Desde el panel de administración se ven las cuentas bloqueadas y su historial de eventos, y se pueden desbloquear.

> En el código el umbral (`UMBRAL_BLOQUEO`, en `src/app/api/stream/acceso/route.js`) está en 10 para poder repetir las pruebas en un solo ordenador. En un uso real iría en 50.

## Tecnologías

- Next.js 16 (frontend y API en el mismo proyecto)
- React 19 y Tailwind CSS 4
- MongoDB Atlas con Mongoose
- JWT para la autenticación y bcryptjs para las contraseñas
- hls.js para el reproductor
- ip-api.com para la geolocalización por IP

## Cómo arrancarlo

Hace falta Node.js 20 o superior y una base de datos en MongoDB Atlas (con el plan gratuito vale).

```bash
git clone https://github.com/gonzaloanka/TFG_GonzaloMontero.git
cd TFG_GonzaloMontero/tfg-antipirateria/backend
npm install
cp .env.local.example .env.local
npm run dev
```

En `.env.local` hay que rellenar tres variables:

```
MONGODB_URI=<cadena de conexión de MongoDB Atlas>
JWT_SECRET=<un secreto largo y aleatorio>
ADMIN_SECRET_KEY=<clave para crear administradores>
```

La aplicación queda en `http://localhost:3000`.

### Crear el primer administrador

Al registrarse desde la web todos los usuarios son normales. El primer admin se crea con una petición al endpoint protegido por `ADMIN_SECRET_KEY`:

```bash
curl -X POST http://localhost:3000/api/admin/create \
  -H "Content-Type: application/json" \
  -d '{"name":"Admin","email":"admin@ejemplo.com","password":"una_contraseña","secretKey":"<ADMIN_SECRET_KEY>"}'
```

Si ese email ya existe, simplemente se le cambia el rol a admin.

## Estructura

```
backend/
├── lib/mongodb.js            # conexión a MongoDB
├── middleware/auth.js        # protección de rutas con JWT y comprobación de bloqueo
├── models/                   # User (con riesgo y sesiones) y Partido
└── src/
    ├── app/
    │   ├── api/              # login, registro, partidos, admin y stream/acceso
    │   ├── (auth)/           # login y registro
    │   ├── (frontend)/       # cartelera, partido y perfil
    │   └── (admin)/          # panel de administración
    └── components/
        └── HLSPlayer.js      # reproductor, envía los avisos cada 15 s
```

## Qué mejoraría

- Verificación del email al registrarse.
- Un servicio de geolocalización sin límite de consultas.
- Tokens más cortos y que se puedan revocar al momento.
- Cifrar los segmentos de vídeo y firmar la URL por sesión.
- Pruebas de carga con muchos usuarios a la vez.

---

Gonzalo Montero Sierra · Tutor: Bernardo Martínez Gil
