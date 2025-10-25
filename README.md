# API Álbum Panini Digital - Mundial 2026

API REST desarrollada con NestJS, Prisma y SQLite para gestionar selecciones de fútbol y jugadores del Mundial 2026.

## Tecnologías

- **NestJS**: Framework de Node.js para construir aplicaciones server-side
- **Prisma**: ORM para TypeScript y Node.js
- **SQLite**: Base de datos ligera
- **TypeScript**: Lenguaje de programación


## Iniciar la aplicación

```bash
# Modo desarrollo
npm run start:dev

# Modo producción
npm run build
npm run start:prod
```

La aplicación se ejecutará en `http://localhost:3000`

## Endpoints Disponibles

### Selecciones

#### GET /selecciones
Listar todas las selecciones con sus jugadores.

**Respuesta:**
```json
[
  {
    "id": 1,
    "pais": "Brasil",
    "confederacion": "CONMEBOL",
    "campeonatosMundiales": 5,
    "escudoUrl": "https://example.com/escudos/brasil.png",
    "jugadores": [
      {
        "id": 1,
        "nombre": "Neymar Jr",
        "edad": 32,
        "imagenUrl": "https://example.com/jugadores/neymar.png",
        "dribbling": 92,
        "velocidad": 89,
        "regate": 94,
        "fisico": 78,
        "defensa": 36,
        "pase": 85
      }
    ],
    "createdAt": "2025-10-25T21:15:41.000Z",
    "updatedAt": "2025-10-25T21:15:41.000Z"
  }
]
```

#### GET /selecciones/:id
Obtener detalle de una selección específica con sus jugadores.

**Parámetros:**
- `id`: ID de la selección

**Respuesta:**
```json
{
  "id": 1,
  "pais": "Brasil",
  "confederacion": "CONMEBOL",
  "campeonatosMundiales": 5,
  "escudoUrl": "https://example.com/escudos/brasil.png",
  "jugadores": [...],
  "createdAt": "2025-10-25T21:15:41.000Z",
  "updatedAt": "2025-10-25T21:15:41.000Z"
}
```

#### GET /selecciones/:id/jugadores
Listar todos los jugadores de una selección específica.

**Parámetros:**
- `id`: ID de la selección

**Respuesta:**
```json
[
  {
    "id": 1,
    "nombre": "Neymar Jr",
    "edad": 32,
    "seleccionId": 1,
    "imagenUrl": "https://example.com/jugadores/neymar.png",
    "dribbling": 92,
    "velocidad": 89,
    "regate": 94,
    "fisico": 78,
    "defensa": 36,
    "pase": 85,
    "createdAt": "2025-10-25T21:15:41.000Z",
    "updatedAt": "2025-10-25T21:15:41.000Z"
  }
]
```

### Jugadores

#### GET /jugadores
Listar todos los jugadores con información de su selección.

**Respuesta:**
```json
[
  {
    "id": 1,
    "nombre": "Neymar Jr",
    "edad": 32,
    "seleccionId": 1,
    "imagenUrl": "https://example.com/jugadores/neymar.png",
    "dribbling": 92,
    "velocidad": 89,
    "regate": 94,
    "fisico": 78,
    "defensa": 36,
    "pase": 85,
    "seleccion": {
      "id": 1,
      "pais": "Brasil",
      "confederacion": "CONMEBOL",
      "campeonatosMundiales": 5,
      "escudoUrl": "https://example.com/escudos/brasil.png"
    },
    "createdAt": "2025-10-25T21:15:41.000Z",
    "updatedAt": "2025-10-25T21:15:41.000Z"
  }
]
```

#### GET /jugadores/:id
Obtener detalle de un jugador específico con información de su selección.

**Parámetros:**
- `id`: ID del jugador

**Respuesta:**
```json
{
  "id": 1,
  "nombre": "Neymar Jr",
  "edad": 32,
  "seleccionId": 1,
  "imagenUrl": "https://example.com/jugadores/neymar.png",
  "dribbling": 92,
  "velocidad": 89,
  "regate": 94,
  "fisico": 78,
  "defensa": 36,
  "pase": 85,
  "seleccion": {
    "id": 1,
    "pais": "Brasil",
    "confederacion": "CONMEBOL",
    "campeonatosMundiales": 5,
    "escudoUrl": "https://example.com/escudos/brasil.png"
  },
  "createdAt": "2025-10-25T21:15:41.000Z",
  "updatedAt": "2025-10-25T21:15:41.000Z"
}
```

## Estructura de la Base de Datos

### Modelo Seleccion
- `id`: Identificador único (auto-incremental)
- `pais`: Nombre del país (único)
- `confederacion`: Confederación a la que pertenece (CONMEBOL, UEFA, CONCACAF, etc.)
- `campeonatosMundiales`: Número de veces campeón del mundo
- `escudoUrl`: URL del escudo de la selección
- `jugadores`: Relación con jugadores
- `createdAt`: Fecha de creación
- `updatedAt`: Fecha de última actualización

### Modelo Jugador
- `id`: Identificador único (auto-incremental)
- `nombre`: Nombre del jugador
- `edad`: Edad del jugador
- `seleccionId`: ID de la selección (clave foránea)
- `imagenUrl`: URL de la imagen del jugador
- `dribbling`: Estadística de regate (0-100)
- `velocidad`: Estadística de velocidad (0-100)
- `regate`: Estadística de regate (0-100)
- `fisico`: Estadística física (0-100)
- `defensa`: Estadística defensiva (0-100)
- `pase`: Estadística de pase (0-100)
- `seleccion`: Relación con selección
- `createdAt`: Fecha de creación
- `updatedAt`: Fecha de última actualización

## Datos de Prueba

La base de datos incluye datos de prueba de:
- **5 selecciones**: Brasil, Argentina, Alemania, España, México
- **12 jugadores**: Distribuidos entre las diferentes selecciones









