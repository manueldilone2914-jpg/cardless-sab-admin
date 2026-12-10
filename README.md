# Plataforma Cardless SAB

Operaciones sin tarjeta (retiro, envío y depósito con token) para Banreservas.

```
cardless-sab/
├── backend/        API Node.js + TypeScript (hexagonal, TypeORM + Oracle)
├── front/          App Expo / React Native: portal, FrontOffice y BackOffice
├── scripts/dev.js  Arranque local de backend y front
└── package.json    Comandos de instalación, desarrollo, tests y build de todo el proyecto
```

- **backend**: un solo servicio con dos módulos: administración (CRUD de perfiles y asignaciones) y transacciones (generación de tokens).
- **front**: una sola app con FrontOffice (clientes) y BackOffice (administración).

Todos los comandos se ejecutan desde la raíz.

## Instalación

Requiere Node.js 22 o superior.

| Comando | Qué instala |
|---|---|
| `npm run install:all` | Backend y front |
| `npm run install:backend` | Solo el backend |
| `npm run install:front` | Solo el front |

## Desarrollo local

```powershell
npm run dev
```

Levanta a la vez el backend (http://localhost:3000/api, se recarga al guardar) y el front en el navegador (http://localhost:8081, o el siguiente puerto libre), ya conectados entre sí.

En local el backend usa **SQLite** (`.local/cardless.sqlite`, sin instalar nada nativo) con datos de ejemplo: los perfiles 1 y 2, y los clientes `C-00100000001` y `C-00100000002`. El BackOffice entra con `admin` / `Admin123*` (credencial temporal; se reemplaza en la Fase 2).

| Comando | Qué hace |
|---|---|
| `npm run dev` | Backend (SQLite) + front web |
| `npm run dev:backend` | Solo el backend (SQLite) |
| `npm run dev:front` | Solo el front web, apuntando al backend local |
| `npm run dev:oracle` | Backend contra Oracle real + front web (copia `backend/.env.example` como `backend/.env` y completa `DB_*`) |
| `npm run dev:reset` | Borra la base local; se vuelve a sembrar al arrancar |

**Desde un teléfono con Expo Go:** corre `npm run dev:backend` y, en otra terminal:

```powershell
$env:EXPO_PUBLIC_API_MODE='local'; npm run front:start
```

La app detecta sola la IP de tu PC; si no, fíjala con `EXPO_PUBLIC_API_HOST=http://<tu-ip>`. El teléfono y la PC deben estar en la misma red.

## Backend

| Comando | Qué hace |
|---|---|
| `npm test` | Tests (dominio, mapeo ORM y API completa sobre SQLite en memoria) |
| `npm run typecheck` | Verificación de tipos (backend y front) |
| `npm run build` | Compila a `backend/dist` |
| `npm run backend:start` | Arranca la versión compilada (necesita las variables de entorno de ARO) |

## Front

Sin `EXPO_PUBLIC_API_MODE=local`, el front apunta al backend en ARO.

| Comando | Qué hace |
|---|---|
| `npm run front:start` | Expo (QR para Expo Go) |
| `npm run front:web` | Expo en el navegador |
| `npm run front:android` / `npm run front:ios` | Emulador Android / simulador iOS |
| `npm run front:typecheck` | Verificación de tipos del front |

App en TypeScript con la identidad visual de Banreservas (tomada de banreservas.com):

```
front/
├── App.tsx                   Navegación entre vistas (enum Vista)
├── app.json                  Nombre, icono, favicon y colores de la app
├── assets/brand/             Logo a color, logo blanco (fondos oscuros) e icono
└── src/
    ├── config.ts             URL del backend, x-api-key y credencial temporal del BackOffice
    ├── constants/
    │   ├── enums.ts          Enums con sus etiquetas e iconos (ver abajo)
    │   ├── camposPerfil.ts   Secciones y campos del formulario de perfiles, validación
    │   └── formato.ts        Montos (RD$ 1,525.00) y token
    ├── theme/                Colores, espacios, radios y tipografía
    ├── types/models.ts       Contratos JSON de la API
    ├── services/api.ts       Cliente HTTP tipado (ApiError con errores por campo)
    ├── components/           Botón, campo de texto, selector, tarjeta, insignia,
    │                         encabezado/pie de marca, avisos (toast) y modal de confirmación
    └── screens/              Portal, Login, FrontOffice y BackOffice (perfiles / asignaciones)
```

**Enums.** `Operacion`, `SiNo`, `TipoIdentificacion` y `EstadoTransaccion` existen en `backend/src/domain/enums.ts` y en `front/src/constants/enums.ts` con los mismos valores (los que viajan en la API). El front agrega los suyos: `Vista`, `SeccionBackOffice`, `TipoCampo`, `TipoAviso` y `VarianteBoton`. Las etiquetas e iconos de cada valor viven junto al enum.

**Marca.** Azul institucional `#264E72` (barra superior, títulos, pie), celeste `#00AEF0` (barra de navegación), naranja `#F89420` (acciones principales y acentos), texto `#212529`, gris `#63666A`, bordes `#BDCAD4` y fondo `#F1F3F6`. El sitio usa la fuente **Freight Sans**, que es comercial; la app usa la fuente del sistema. Si el equipo de marca entrega los archivos licenciados, se cargan con `expo-font` y se asignan en `src/theme/index.ts` (`fuentes`).

## Arquitectura del backend

```
backend/src
├── domain/                 Reglas de negocio puras (sin dependencias)
│   ├── perfil.ts           Perfil y reglas por operación
│   ├── asignacion.ts       Cliente → perfil
│   ├── cotizacion.ts       Validación de monto, denominación y comisión (en centavos)
│   └── errores.ts          NoEncontrado, Conflicto, Validacion, ReglaNegocio
├── application/            Casos de uso + puertos (interfaces)
│   ├── ports.ts            PerfilRepository, AsignacionRepository, UnidadDeTrabajo, GeneradorToken
│   ├── perfiles.casos-uso.ts
│   ├── asignaciones.casos-uso.ts
│   └── transacciones.casos-uso.ts
├── config/                 Propiedades y conexiones
│   ├── env.ts              Lee y valida las propiedades (backend/.env o variables de ARO)
│   └── database.config.ts  Definición de las conexiones TypeORM (Oracle / SQLite local)
├── infrastructure/         Adaptadores
│   ├── persistence/
│   │   ├── entities/       Entidades TypeORM (@Entity) = tablas Oracle
│   │   │   ├── perfil.entity.ts       CARDLESS_PROFILES_SAB
│   │   │   └── asignacion.entity.ts   CARDLESS_USER_PROFILE_SAB
│   │   ├── repositorios.ts        Implementación de los puertos con TypeORM
│   │   ├── unidad-de-trabajo.ts   Transacciones y traducción de errores ORA
│   │   ├── data-source.ts         Abre la conexión
│   │   └── semilla.ts             Datos de ejemplo (solo SQLite local)
│   ├── http/               Express: rutas, validación zod, Swagger/OpenAPI, errores
│   ├── seguridad/          Generador de token (crypto)
│   ├── legado.ts           Nombres de los campos JSON (= columnas Oracle)
│   └── logger.ts
├── contenedor.ts           Raíz de composición: conecta adaptadores con casos de uso
└── main.ts                 Arranque y apagado ordenado
```

Reglas de dependencia: `domain` no importa nada; `application` solo importa `domain`; `infrastructure` implementa los puertos. Para cambiar de ORM o de framework HTTP basta con escribir otro adaptador.

## Propiedades y conexiones

Las propiedades del backend (el equivalente a `application.properties`) son variables de entorno:

- **En local:** copia [backend/.env.example](backend/.env.example) como `backend/.env` y complétalo. El backend lo carga al arrancar. `backend/.env` no se sube a git.
- **En ARO:** las mismas variables, en un ConfigMap (las no sensibles) y un Secret (`API_KEY`, `DB_USER`, `DB_PASS`).

Una variable ya definida en el entorno tiene prioridad sobre el archivo. Todas se validan al arrancar en [config/env.ts](backend/src/config/env.ts): si falta una obligatoria, el servicio no levanta.

Las conexiones se definen en [config/database.config.ts](backend/src/config/database.config.ts):

- **Oracle** (`DB_MODE=oracle`): pool de conexiones a `DB_CONNECT`, opcionalmente con el esquema `DB_SCHEMA`.
- **SQLite** (`DB_MODE=sqlite`): base local para desarrollo y tests.

**Entidades:** cada tabla es una clase con `@Entity` en [persistence/entities/](backend/src/infrastructure/persistence/entities/). El `name` de cada `@Column` es la columna real de Oracle. Para mapear una tabla nueva, crea su entidad y agrégala a `ENTIDADES` en `entities/index.ts`. Un test verifica que las entidades usen exactamente las tablas y columnas existentes.

**Persistencia:** TypeORM genera todo el SQL con parámetros enlazados y solo escribe las columnas mapeadas, así que no hay forma de inyectar nombres de columna. En Oracle `synchronize` está **desactivado**: el ORM nunca crea ni altera tablas. Los errores de restricción (ORA-00001, ORA-02292…) se traducen a errores de dominio.

## API y Swagger

La documentación interactiva está en **http://localhost:3000/docs** (Swagger UI). `npm run dev` la abre sola en el navegador cuando el backend está listo; para que no la abra, define `DEV_OPEN_SWAGGER=false`.

Para probar las rutas desde Swagger, pulsa **Authorize** e ingresa la API key (`dev-local-key` en local). El documento OpenAPI 3.1 está en `/docs.json` y sirve para importarlo en Postman.

Los esquemas de Swagger se generan desde los mismos esquemas zod que validan cada petición, así la documentación no se desalinea del código. Swagger está activo fuera de producción y apagado en producción, salvo que se defina `SWAGGER_ENABLED=true`.

Todas las rutas bajo `/api` exigen el header `x-api-key`. El JSON usa los nombres de columna Oracle (`ID_PERFIL`, `NOMBRE_PERFIL`…), igual que antes.

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/perfiles` | Lista perfiles |
| POST | `/api/perfiles` | Crea perfil (409 si el ID ya existe) |
| PUT | `/api/perfiles/:id` | Modifica campos del perfil (la clave no cambia) |
| DELETE | `/api/perfiles/:id` | Elimina (409 si tiene usuarios asignados) |
| GET | `/api/usuarios` | Lista asignaciones |
| POST | `/api/usuarios` | Asigna perfil a un cliente |
| PUT | `/api/usuarios/:tipo/:numero` | Cambia el perfil del cliente |
| DELETE | `/api/usuarios/:tipo/:numero` | Quita la asignación |
| POST | `/api/tx/generar-token` | Valida la operación contra el perfil y emite el token |
| GET | `/health` | Liveness (sin API key) |
| GET | `/ready` | Readiness: comprueba Oracle (sin API key) |

Códigos de error: 400 datos inválidos (con `detalles` por campo), 401 sin API key, 404 no existe, 409 conflicto, 422 regla de negocio (monto máximo, denominación), 500 error interno (sin detalles de Oracle; con `requestId` para buscar en el log).

## Despliegue en ARO

```powershell
docker build -f backend/Dockerfile -t cardless-backend .
```

Se construye desde la raíz del repo. Configura un Secret con:

| Variable | Obligatoria | Descripción |
|---|---|---|
| `API_KEY` | Sí | Clave del header `x-api-key` |
| `DB_USER`, `DB_PASS` | Sí | Credenciales Oracle |
| `DB_CONNECT` | Sí | `IP:1521/SERVICIO` |
| `DB_SCHEMA` | No | Esquema dueño de las tablas |
| `DB_POOL_MIN` / `DB_POOL_MAX` | No | Pool de conexiones (1 / 10) |
| `CORS_ORIGINS` | No | Orígenes web permitidos, separados por coma. La app móvil no lo necesita |
| `LOG_LEVEL` | No | `info` por defecto. Logs en JSON |
| `SWAGGER_ENABLED` | No | `true` para publicar `/docs` en ARO (apagado por defecto en producción) |

Sondas: liveness `GET /health`, readiness `GET /ready`, puerto 8080. Si falta una variable obligatoria, el servicio no arranca.
