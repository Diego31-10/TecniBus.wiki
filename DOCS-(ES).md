# DOCUMENTACION TÉCNICA EN ESPAÑOL

## 1. Descripción General

<!-- fuente: package.json, [CLAUDE.md](http://CLAUDE.md) -->

**TecniBus** es un sistema móvil de gestión de transporte escolar desarrollado con React Native y Supabase. Permite el seguimiento en tiempo real de las busetas, gestión de asistencias y coordinación entre los tres actores del sistema: administrador institucional, choferes y padres de familia.

| Atributo                    | Valor                                                    |
| --------------------------- | -------------------------------------------------------- | --- |
| **Plataforma**              | iOS y Android (Expo Go / APK)                            |
| **Framework**               | React Native + Expo SDK 54.0.33                          |
| **Lenguaje**                | TypeScript ~5.9.2 (strict mode, sin `any`)               |
| **Routing**                 | Expo Router ~6.0.23 (file-based)                         |
| **Estilos**                 | NativeWind ^4.2.1 (Tailwind CSS para RN)                 |
| **Backend**                 | Supabase (PostgreSQL + Auth + Edge Functions + Realtime) |
| **Cliente Supabase**        | @supabase/supabase-js ^2.90.1                            |
| **Mapas**                   | react-native-maps 1.20.1                                 |
| **GPS**                     | expo-location ~19.0.8                                    |
| **Notificaciones**          | expo-notifications ~0.32.16                              |
| **Cache / Estado servidor** | @tanstack/react-query ^5.90.21 (admin screens)           |
| **Contexto académico**      | Predefensa — Febrero 2026                                |     |

---

## 2. Arquitectura del Sistema

<!-- fuente: app/_layout.tsx, contexts/AuthContext.tsx, lib/services/supabase.ts -->

```mermaid
graph TB
    subgraph Cliente["📱 Cliente — React Native / Expo"]
        RL["app/_layout.tsx<br>Root Layout + AuthProvider"]
        AG["AuthGuard.tsx<br>Protección de rutas por rol"]
        RL --> AG
        AG --> A["app/admin/<br>16 pantallas"]
        AG --> D["app/driver/<br>3 pantallas"]
        AG --> P["app/parent/<br>3 pantallas"]
        A --> FA["features/admin/<br>11 componentes"]
        D --> FD["features/driver/<br>5 componentes"]
        P --> FP["features/parent/<br>11 componentes"]
        FA & FD & FP --> SC["components/<br>19 compartidos"]
        SC --> CTX["contexts/AuthContext.tsx<br>Estado global auth + perfil"]
        CTX --> SVC["lib/services/<br>18 servicios TypeScript"]
    end
    subgraph Backend["☁️ Backend — Supabase"]
        SVC --> AUTH["Auth<br>JWT + email/password"]
        SVC --> DB["PostgreSQL<br>13 tablas + RLS"]
        SVC --> EF["Edge Functions<br>5 endpoints Deno"]
        SVC --> RT["Realtime<br>Polling 5s + Broadcast"]
        DB --> RPC["24 RPCs<br>SECURITY DEFINER"]
    end
    subgraph Ext["🔌 APIs Externas"]
        EF --> PUSH["Expo Push<br>Notificaciones"]
        SVC --> MAPS["Google Directions API<br>Optimización de rutas"]
    end
```

---

## 3. Casos de Uso por Rol

<!-- fuente: app/admin/, app/driver/, app/parent/, components/AuthGuard.tsx -->

```mermaid
flowchart LR
    ADMIN(("👨‍💼 <br> Admin"))
    CHOFER(("🚌 <br> Chofer"))
    PADRE(("👨‍👦 <br> Padre"))

    ADMIN --> A1["Gestionar choferes<br>(CRUD)"]
    ADMIN --> A2["Gestionar padres<br>(CRUD)"]
    ADMIN --> A3["Gestionar estudiantes<br>(CRUD + asignación)"]
    ADMIN --> A4["Gestionar rutas + paradas<br>(mapa interactivo)"]
    ADMIN --> A5["Gestionar busetas"]
    ADMIN --> A6["Asignar chofer → ruta"]
    ADMIN --> A7["Configurar ubicación colegio"]
    ADMIN --> A8["Ver estadísticas globales"]

    CHOFER --> C1["Ver recorrido asignado"]
    CHOFER --> C2["Iniciar / finalizar recorrido"]
    CHOFER --> C3["Ver lista de estudiantes"]
    CHOFER --> C4["Marcar ausencias manualmente"]
    CHOFER --> C5["Compartir GPS en tiempo real"]
    CHOFER --> C6["Ver mapa con ruta optimizada"]
    CHOFER --> C7["Geocercas automáticas<br>(entrada/salida paradas)"]

    PADRE --> P1["Ver tracking en tiempo real"]
    PADRE --> P2["Ver ETA del bus<br>a su parada"]
    PADRE --> P3["Marcar ausencia del hijo"]
    PADRE --> P4["Ver timeline del recorrido"]
    PADRE --> P5["Seleccionar entre hijos<br>(multi-estudiante)"]
    PADRE --> P6["Recibir notificaciones push"]
    CHOFER --> C8["Chat con padre<br>(en desarrollo)"]
    PADRE --> P7["Chat con chofer<br>(en desarrollo)"]
    ADMIN --> A9["Exportar reporte PDF<br>de asistencias"]
    ADMIN --> A10["Importar usuarios<br>desde CSV"]

```

---

## 4. Flujo de Autenticación

<!-- fuente: contexts/AuthContext.tsx, components/AuthGuard.tsx, app/login.tsx -->

```mermaid
sequenceDiagram
    actor U as Usuario
    participant L as app/login.tsx
    participant CTX as AuthContext
    participant SB as Supabase Auth
    participant DB as profiles (BD)
    participant AG as AuthGuard

    U->>L: email + password
    L->>SB: signInWithPassword()
    SB-->>CTX: onAuthStateChange(SIGNED_IN, session)
    CTX->>DB: SELECT * FROM profiles WHERE id = user.id
    DB-->>CTX: {nombre, apellido, rol}
    CTX->>CTX: setProfile({...})
    CTX->>SB: registerForPushNotifications() si rol=padre/chofer
    AG->>AG: useEffect(user, profile, loading)
    AG-->>U: router.replace('/admin') si rol=admin
    AG-->>U: router.replace('/parent') si rol=padre
    AG-->>U: router.replace('/driver') si rol=chofer
```

---

## 5. Sistema de Roles y Permisos

<!-- fuente: components/AuthGuard.tsx:34-39, contexts/AuthContext.tsx:76, supabase/migrations/*rls*.sql -->

| Funcionalidad                    | Admin | Chofer | Padre |
| -------------------------------- | ----- | ------ | ----- |
| ---                              | :---: | :---:  | :---: |
| Gestionar usuarios (CRUD)        | ✅    | ❌     | ❌    |
| Ver estadísticas globales        | ✅    | ❌     | ❌    |
| Crear/editar rutas y paradas     | ✅    | ❌     | ❌    |
| Asignar chofer a ruta            | ✅    | ❌     | ❌    |
| Configurar colegio (lat/lon)     | ✅    | ❌     | ❌    |
| Ver recorrido asignado propio    | ❌    | ✅     | ❌    |
| Iniciar/finalizar recorrido      | ❌    | ✅     | ❌    |
| Publicar GPS (heading + speed)   | ❌    | ✅     | ❌    |
| Marcar asistencias (geocerca)    | ❌    | ✅     | ❌    |
| Ver tracking hijo en tiempo real | ❌    | ❌     | ✅    |
| Ver ETA bus → su parada          | ❌    | ❌     | ✅    |
| Marcar ausencia propia           | ❌    | ❌     | ✅    |
| Ver perfil propio                | ✅    | ✅     | ✅    |
| Recibir notificaciones push      | ❌    | ✅     | ✅    |
| Chat con padre / chofer          | ❌    | ✅     | ✅    |
| Exportar reporte PDF asistencias | ✅    | ❌     | ❌    |
| Importar usuarios desde CSV      | ✅    | ❌     | ❌    |

**Implementación**:RLS PostgreSQL en todas las tablas + RPCs con `SECURITY DEFINER` para acceso cross-rol controlado.

---

## 6. Componentes Principales

<!-- fuente: find features/ components/ -name '*.tsx' -->

### Features por dominio

| Componente              | Ubicación                  | Responsabilidad                                                                                                            | Estado |
| ----------------------- | -------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ------ |
| ---                     | ---                        | ---                                                                                                                        | :---:  |
| `AdminStatsGrid`        | features/admin/            | KPIs en tiempo real (estudiantes, choferes, rutas activas)                                                                 | ✅     |
| `RouteMapEditor`        | features/admin/components/ | Mapa interactivo para crear/editar rutas con paradas                                                                       | ✅     |
| `ParadaFormSheet`       | features/admin/components/ | Bottom sheet para agregar paradas al mapa                                                                                  | ✅     |
| `CreateUserModal`       | features/admin/components/ | Modal CRUD para crear choferes/padres                                                                                      | ✅     |
| `MapCard`               | features/driver/           | Mapa con ruta optimizada, ubicación bus y polyline                                                                         | ✅     |
| `NextStudentHero`       | features/driver/           | Card del siguiente estudiante a recoger con ETA real                                                                       | ✅     |
| `DriverQuickStats`      | features/driver/           | Stats: estudiantes pendientes, completados, ETA fin ruta                                                                   | ✅     |
| `EstudianteActualPanel` | features/driver/           | Panel de lista de estudiantes con estados de geocerca                                                                      | ✅     |
| `RecorridoSelector`     | features/driver/           | Selector de recorrido activo del día                                                                                       | ✅     |
| `ParentTrackingHero`    | features/parent/           | Card principal: nombre estudiante, conductor, estado online                                                                | ✅     |
| `EstimatedArrivalBadge` | features/parent/           | Badge ETA dinámico en minutos leídos de `eta_paradas` publicado por el chofer (Google Directions API + fallback Haversine) | ✅     |
| `TodayTimeline`         | features/parent/           | Timeline de paradas con hora inicio y ETAs reales                                                                          | ✅     |
| `DraggableBottomSheet`  | features/parent/           | Bottom sheet arrastrable para panel inferior                                                                               | ✅     |
| `StudentSelector`       | features/parent/           | Modal selector de hijo activo (multi-estudiante)                                                                           | ✅     |
| `RecorridoStatusBadge`  | features/parent/           | Badge activo/inactivo del recorrido                                                                                        | ✅     |
| `ChatPanel`             | features/driver/ features/parent/ | Panel de mensajería en tiempo real (padre ↔ chofer) por recorrido activo                                    | 🔄     |

### Componentes compartidos clave

| Componente         | Responsabilidad                                           |
| ------------------ | --------------------------------------------------------- |
| `AuthGuard`        | Protección de rutas + redirección por rol                 |
| `RouteMap`         | Mapa reutilizable (paradas, bus, colegio, polyline)       |
| `BottomNavigation` | Navbar inferior con `middleTab` (chat/tracking según rol) |
| `DashboardHeader`  | Header con gradiente, icono y subtítulo por rol           |
| `AnimatedCard`     | Card con animación de entrada controlada por delay        |
| `Toast`            | Sistema de notificaciones in-app                          |

---

## 7. Estructura de Carpetas

<!-- fuente: find . -type f -name '*.tsx' -o -name '*.ts' | grep -v node_modules -->

```jsx
tecnibus/
├── app/                          # Pantallas (Expo Router file-based)
│   ├── _layout.tsx               # Root: AuthProvider + AuthGuard
│   ├── index.tsx                 # Redirect condicional por sesión
│   ├── login.tsx                 # Pantalla de autenticación
│   ├── admin/                    # 16 pantallas — rol: admin
│   │   ├── index.tsx             # Dashboard con estadísticas
│   │   ├── choferes/index.tsx    # CRUD choferes
│   │   ├── padres/index.tsx      # CRUD padres
│   │   ├── estudiantes/          # CRUD estudiantes ([id], crear, index)
│   │   ├── rutas/                # CRUD rutas ([id], crear, index)
│   │   ├── busetas/index.tsx     # Gestión busetas
│   │   ├── asignaciones.tsx      # Asignaciones chofer-ruta
│   │   ├── configuracion.tsx     # Ubicación del colegio
│   │   ├── anuncios.tsx          # Anuncios (en desarrollo)
│   │   ├── perfil.tsx            # Perfil del admin
│   │   └── settings.tsx          # Ajustes + logout
│   ├── driver/                   # 3 pantallas — rol: chofer
│   │   ├── index.tsx             # Dashboard tracking + geocercas
│   │   ├── perfil.tsx            # Perfil del chofer
│   │   └── settings.tsx          # Ajustes + logout
│   └── parent/                   # 3 pantallas — rol: padre
│       ├── index.tsx             # Mapa + tracking + timeline
│       ├── perfil.tsx            # Perfil del padre
│       └── settings.tsx          # Ajustes + logout
├── features/                     # Componentes por dominio
│   ├── admin/                    # 11 componentes admin
│   ├── driver/                   # 5 componentes chofer
│   └── parent/                   # 11 componentes padre
├── components/                   # 19 componentes compartidos
│   ├── layout/                   # BottomNavigation, DashboardHeader, Section
│   ├── ui/                       # ActionCard, StatCard, StatusPanel
│   └── RouteMap.tsx              # Mapa reutilizable con react-native-maps
├── contexts/
│   └── AuthContext.tsx           # Estado global: session, user, profile
├── lib/
│   ├── services/                 # 18 servicios TypeScript
│   │   ├── geocercas.service.ts  # Haversine, calcularETA, geofencing 100m
│   │   ├── ubicaciones.service.ts # GPS tracking + polling
│   │   ├── recorridos.service.ts # Iniciar/finalizar + polyline
│   │   ├── admin.service.ts      # CRUD usuarios via Edge Functions
│   │   └── notifications.service.ts # Push tokens Expo
│   ├── constants/
│   │   └── colors.ts             # Paleta de colores por rol (tecnibus[])
│   ├── utils/
│   │   └── haptics.ts            # Feedback háptico por intensidad
│   └── types/
│       └── database.types.ts     # Tipos generados desde Supabase
└── supabase/
    ├── functions/                # 5 Edge Functions (Deno)
    │   ├── crear-usuario/        # POST: crear perfil + rol (admin only)
    │   ├── eliminar-usuario/     # DELETE: eliminar usuario auth + perfil
    │   ├── send-push-notification/ # Enviar push via Expo
    │   ├── notificar-asistencia/ # Notificaciones de asistencia
    │   └── broadcast-anuncio/    # Anuncios a padres
    └── migrations/               # 34 migraciones SQL
```

---

## 8. Modelo de Datos

<!-- fuente: supabase/migrations/ (34 archivos SQL analizados) -->

```mermaid
erDiagram
    profiles {
        uuid id PK
        text nombre
        text apellido
        text correo
        text rol
        text avatar_url
        text push_token
    }

    padres {
        uuid id PK
        text domicilio
        text tipo_representante
    }

    choferes {
        uuid id PK
        text licencia
        uuid id_buseta FK
    }

    estudiantes {
        uuid id PK
        text nombre
        text apellido
        uuid id_padre FK
        uuid id_parada FK
    }

    busetas {
        uuid id PK
        text placa
        int capacidad
        text modelo
    }

    rutas {
        uuid id PK
        text nombre
        text tipo
        text estado
    }

    paradas {
        uuid id PK
        uuid id_ruta FK
        text nombre
        float latitud
        float longitud
        text direccion
        int orden
    }

    asignaciones_ruta {
        uuid id PK
        uuid id_chofer FK
        uuid id_ruta FK
        time hora_inicio
        time hora_fin
        boolean activo
        json polyline_coordinates
    }

    estados_recorrido {
        uuid id PK
        uuid id_asignacion FK
        uuid id_ruta FK
        boolean activo
        datetime hora_inicio
        datetime hora_fin
    }

    ubicaciones_bus {
        uuid id PK
        uuid id_asignacion FK
        float latitud
        float longitud
        float heading
        float velocidad
        datetime created_at
    }

    asistencias {
        uuid id PK
        uuid id_estudiante FK
        uuid id_asignacion FK
        date fecha
        text estado
        text notas
    }

    estados_geocercas_recorrido {
        uuid id PK
        uuid id_asignacion FK
        uuid id_estudiante FK
        uuid id_chofer FK
        text estado
    }

    configuracion {
        uuid id PK
        text clave
        json valor
    }

    profiles ||--o| padres : es_padre
    profiles ||--o| choferes : es_chofer
    choferes ||--o{ asignaciones_ruta : tiene
    rutas ||--o{ asignaciones_ruta : en
    rutas ||--o{ paradas : tiene
    paradas ||--o{ estudiantes : asignado_a
    padres ||--o{ estudiantes : representa
    busetas ||--o{ choferes : asignada_a
    asignaciones_ruta ||--o| estados_recorrido : estado
    asignaciones_ruta ||--o{ ubicaciones_bus : GPS
    asignaciones_ruta ||--o{ asistencias : en
    asignaciones_ruta ||--o{ estados_geocercas_recorrido : geocercas
    estudiantes ||--o{ asistencias : registra
    estudiantes ||--o{ estados_geocercas_recorrido : estado

```

---

## 9. Flujo de Operación Crítica — Tracking GPS + ETAs en Tiempo Real

### 9.1 Pipeline GPS V3 — Tracking Avanzado Estilo Uber

<!-- fuente: lib/hooks/useGPSTracking.ts -->

**Arquitectura:** Una única suscripción `watchPositionAsync` durante todo el recorrido. Al conceder permisos, se llama `getCurrentPositionAsync()` inmediatamente para mostrar el marcador del chofer antes de iniciar ruta.

**Configuración por estado de recorrido:**

| Parámetro          | Recorrido activo    | Pre-recorrido |
| ------------------ | ------------------- | ------------- |
| `accuracy`         | `BestForNavigation` | `Balanced`    |
| `timeInterval`     | 3 000 ms            | 10 000 ms     |
| `distanceInterval` | 5 m                 | 20 m          |

**7 pasos del pipeline (por cada tick GPS):**

| Paso | Nombre                      | Lógica                                                                                        |
| ---- | --------------------------- | --------------------------------------------------------------------------------------------- |
| A    | Filtro de precisión         | `accuracy > 50m` → **descartar**                                                              |
| B    | Anti-teleportación          | velocidad implícita `> 150 km/h` → **descartar**                                              |
| C    | Criterio híbrido movimiento | `distancia > 2m OR velocidad > 3 km/h` = en movimiento                                        |
| D    | Estado de movimiento        | `≥ 3 updates parado` → `detenido`; `≤ 8m` → `lento`; `> 8m` → `activo`                        |
| E    | Bearing EMA                 | `bearing = current + diff*0.3`; shortest-path wraparound 350°→10°; **congelado al detenerse** |
| F    | Throttle setState           | Solo si `prev != null AND dist < 2m AND bearingDiff < 3°` → omitir render                     |
| G    | Publicar + escribir DB      | `setUbicacionActual()` • `guardarUbicacion()` según umbral                                    |

**Umbrales de escritura a DB por estado:**

| Estado     | Umbral DB | Criterio                  |
| ---------- | --------- | ------------------------- |
| `activo`   | 15 m      | Movimiento normal         |
| `lento`    | 25 m      | Movimiento lento          |
| `detenido` | **nunca** | 3+ updates sin movimiento |

```mermaid
sequenceDiagram

actor C as Chofer

participant GPS as Sistema GPS

participant SRV as Base de datos

participant GM as Google Maps

actor P as Padre

Note over C,P: — Inicio del recorrido —

C->>SRV: Presiona "Iniciar recorrido"

SRV->>GM: Solicita ruta optimizada con todas las paradas

GM-->>SRV: Ruta optimizada + trazado por calles reales

SRV-->>C: Ruta completa con todas las paradas en su mapa

SRV-->>P: Ruta completa con parada de su hijo en su mapa

P->>SRV: Subcripcion a realtime de ubicaciones

loop Cada 3 segundos mientras el recorrido está activo

C->>GPS: Recibe señal GPS del celular

GPS->>GPS: Verifica que la señal sea válida

Note right of GPS: Descarta si precisión > 50m<br/>Descarta si velocidad implícita > 150 km/h

GPS->>SRV: Envía nueva ubicación del bus

Note right of SRV: Solo guarda si el bus avanzó:<br/>• En movimiento → cada 15m<br/>• Lento → cada 25m<br/>• Detenido → no guarda

SRV-->>P: Mapa actualizado en menos de 1 segundo
SRV-->>C: Mapa actualizado

GPS->>GM: ¿Cuántos minutos del bus a cada parada pendiente?

Note right of GM: Una sola consulta con todas<br/>las paradas pendientes

GM-->>GPS: Minutos exactos por ruta real en calles

GPS->>SRV: Guarda tiempos estimados de llegada

SRV-->>P: Muestra ETA: "Bus a 8 min"
SRV-->>C: Muestra ETA: "Próxima parada a 8 min"

end
```

### 9.2 Recepción en tiempo real (DB → Padre)

```mermaid
sequenceDiagram
    participant PA as app/parent/index.tsx
    participant RT as Supabase Realtime WebSocket
    participant RPC2 as get_estado_recorrido_por_ruta
    participant MAP as react-native-maps
    Note over PA: Al montar la pantalla
    PA->>RT: suscribirseAUbicaciones(idAsignacion, callback)
    RT-->>PA: INSERT evento ubicaciones_bus en menos de 1 segundo
    PA->>PA: setUbicacionBus nueva ubicacion
    PA->>MAP: mover marker bus al instante
    Note over PA: Polling ETAs cada 10 segundos
    PA->>RPC2: get_estado_recorrido_por_ruta(idRuta) SECURITY DEFINER
    RPC2-->>PA: activo, hora_inicio, id_asignacion, eta_paradas
    PA->>PA: setEstimatedMinutes eta_paradas paradaHijo
    PA->>PA: setEtaColegio eta_paradas colegio
```

---

## 9.3 Diagrama de Estados del Recorrido

```mermaid
stateDiagram-v2
    [*] --> Inactivo
    Inactivo --> Activo : iniciar_recorrido
    Activo --> Activo : GPS tick, calcularETAsRuta,<br> UPDATE eta_paradas
    Activo --> Finalizado : finalizar_recorrido
    Finalizado --> [*]
```

**Decisiones de diseño:** `iniciar_recorrido()` cierra automáticamente sesiones con `activo=true` de días anteriores antes de crear la de hoy (previene filas huérfanas). `finalizar_recorrido()` cierra **todas** las filas `activo=true` para esa `id_asignacion` sin filtro de fecha — corrección al bug de cruce de medianoche UTC que afectaba rutas de Ecuador (UTC−5).

---

## 9.4 Decisiones Técnicas y Problemas Resueltos

| #   | Problema detectado                                   | Causa raíz                                                                                   | Solución implementada                                                                           |
| --- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 1   | `.single()` fallaba con múltiples filas              | PostgREST lanza error HTTP 406 con 0 o >1 filas                                              | Acceso exclusivo vía RPC SECURITY DEFINER que retorna siempre 0 ó 1 fila                        |
| 2   | RLS bloqueaba `estados_recorrido` para padres        | Query directa PostgREST retornaba null aunque la fila activa existiera                       | `get_estado_recorrido_por_ruta` (SECURITY DEFINER) bypasea RLS y retorna `eta_paradas` incluido |
| 3   | UTC midnight bug — sesiones no se cerraban           | `WHERE fecha = CURRENT_DATE` (UTC) no aplica a Ecuador (UTC−5, rutas post 17h00 UTC)         | LATERAL JOIN ventana 36h + `finalizar_recorrido` cierra `WHERE activo=true` sin filtro fecha    |
| 4   | Error 42702 — columna `id_asignacion` ambigua en RPC | Colisión entre `RETURNS TABLE(id_asignacion)` y columna de la tabla interna del LATERAL JOIN | Alias tabla interna como `er2`, referencias calificadas con prefijo                             |
| 5   | Estado activo persistía al cambiar de estudiante     | `cargarEstadoRecorrido()` async llegaba tarde, UI mostraba estado del hijo anterior          | Reset síncrono de todos los estados antes de la llamada async                                   |
| 6   | Orden de paradas incorrecto — la más lejana primero  | `calcularRutaOptimizada()` reordena array pero no actualiza campo `orden` de la BD           | Sort por distancia Haversine desde posición actual del chofer en cada actualización GPS         |
| 7   | Sesiones huérfanas `activo=true` de días anteriores  | `iniciar_recorrido` no limpiaba sesiones previas antes de crear la de hoy                    | Cierra `WHERE activo=true AND fecha != CURRENT_DATE` antes del UPSERT                           |

---

## 9.5 Flujo de Error Handling

```mermaid
flowchart TD
    A[calcularETAsRuta] --> B{Google Directions <br>disponible}
    B --> |Si - legs OK| C[ETAs acumulados por leg <br>duration]
    B --> |No o Error| D[Fallback Haversine <br>acumulativo por parada]
    C --> E[Cache Map 1 min y <br>50m threshold]
    D --> E
    E --> F[UPDATE estados_recorrido <br>eta_paradas JSON]
    G[Padre consulta estado] --> H[RPC SECURITY DEFINER]
    H --> I{estado.activo}
    I --> |false o null| J[UI: Ruta no iniciada]
    I --> |true| K{eta_paradas nulo}
    K --> |si| L[UI: Calculando ETAs...]
    K --> |no| M[Mostrar ETAs del chofer]
    N[Realtime WebSocket] --> O{Conexion activa}
    O --> |Si| P[ubicacion nueva <br>en menos de 1s]
    O --> |Perdida| Q[Polling fallback cada 10s]
```

---

## 10. Seguridad Implementada

<!-- fuente: supabase/migrations/*rls*.sql, supabase/functions/, lib/services/admin.service.ts -->

### Row Level Security (RLS)

Todas las tablas tienen RLS habilitado. Ejemplos de políticas implementadas:

| Tabla                        | Política                                                                                | Rol beneficiado |
| ---------------------------- | --------------------------------------------------------------------------------------- | --------------- |
| `profiles`                   | Cada usuario ve solo su perfil                                                          | Todos           |
| `asignaciones_ruta`          | Choferes ven solo sus asignaciones                                                      | Chofer          |
| `asignaciones_ruta`          | Admins ven todas                                                                        | Admin           |
| `ubicaciones_bus`            | Solo el chofer de la asignación puede insertar                                          | Chofer          |
| `asistencias`                | Padres gestionan asistencias de sus hijos                                               | Padre           |
| `estudiantes`                | Padres ven solo sus hijos                                                               | Padre           |
| `estados_recorrido`          | Padres acceden SOLO via RPC SECURITY DEFINER — PostgREST directo retorna null por RLS   | Padre           |
| `ubicaciones_bus (Realtime)` | Padres suscritos via WebSocket — RLS valida id_padre = auth.uid() en cada evento INSERT | Padre           |

### RPCs con SECURITY DEFINER (bypass controlado de RLS)

Se usan cuando un rol necesita leer datos de otro rol de forma segura:

| RPC                                    | Propósito                                                          | Verificación interna                                        |
| -------------------------------------- | ------------------------------------------------------------------ | ----------------------------------------------------------- |
| `get_mis_estudiantes_con_ruta`         | Padre obtiene sus hijos con ruta/parada                            | `id_padre = auth.uid()`                                     |
| `get_nombre_chofer_de_ruta`            | Padre obtiene nombre del conductor                                 | autenticado                                                 |
| `get_polyline_asignacion`              | Padre obtiene polyline de la ruta                                  | hijo en esa ruta                                            |
| `get_ultima_ubicacion_bus`             | Padre obtiene posición del bus                                     | autenticado                                                 |
| `guardar_ubicacion_chofer`             | Chofer guarda GPS                                                  | `auth.uid()` = id_chofer                                    |
| `entrada_geocerca` / `salida_geocerca` | Geocercas automáticas                                              | id_chofer validado                                          |
| `get_estado_recorrido_por_ruta`        | Padre obtiene activo + `eta_paradas` sin acceso directo a la tabla | LATERAL JOIN valida que hijo del padre esté en esa ruta     |
| `get_push_tokens_padres_ruta`          | Obtiene tokens push de padres de una asignación                    | Solo invocable desde Edge Function `send-push-notification` |

### Edge Functions (operaciones sensibles)

| Función                  | Protección                           | Operación                                       |
| ------------------------ | ------------------------------------ | ----------------------------------------------- |
| `crear-usuario`          | Verifica `service_role` internamente | Crea auth user + perfil en una sola transacción |
| `eliminar-usuario`       | Solo admins pueden invocar           | Elimina auth user + cascada en tablas           |
| `send-push-notification` | JWT requerido                        | Envía push vía Expo                             |
| `notificar-asistencia`   | JWT requerido                        | Notifica al padre                               |
| `broadcast-anuncio`      | JWT requerido                        | Anuncio masivo a padres                         |

**Limitación conocida**: La `service_role_key` no está en el cliente — solo en Edge Functions (Deno env vars). El cliente solo usa `ANON_KEY`.

---

## 9.6 Máquina de Estados Geocercas — Pantalla Chofer

<!-- fuente: app/driver/index.tsx -->

La pantalla del chofer (`app/driver/index.tsx`) implementa una máquina de estados explícita con 5 estados mutuamente excluyentes en el **panel flotante inferior**. El mapa ocupa el 100% del fondo (`StyleSheet.absoluteFillObject`), y tanto el header como el panel flotan encima con efecto glass idéntico al `BottomNavigation`.

**Layout por capas:**

| Capa | Componente          | Descripción                                                       |
| ---- | ------------------- | ----------------------------------------------------------------- |
| 0    | `RouteMap`          | Mapa fullscreen, fondo absoluto                                   |
| 1    | `DashboardHeader`   | Header con gradiente, medido con `onLayout`                       |
| 2    | Pills flotantes     | RECOGIDOS + ETA FINAL, posición `top: headerHeight + 8`           |
| 3    | GPS dot             | Indicador verde “GPS activo”, arriba a la derecha                 |
| 4    | Bottom card (glass) | `LinearGradient` igual al `BottomNavigation`, `left:30, right:30` |
| 5    | `BottomNavigation`  | Flotante, siempre visible encima del card                         |

**Máquina de estados (panel inferior):**

```mermaid
stateDiagram-v2
    [*] --> AbreApp

    AbreApp --> SinRecorridos : No hay ruta
    AbreApp --> PreRecorrido : Ruta asignada

    PreRecorrido --> EnCamino : Iniciar recorrido

    state EnCamino {
        [*] --> Navegacion
    }

    EnCamino --> EnGeocerca : Radio < 150m <br> a parada <br>(Detección Automática)

    state EnGeocerca {
        [*] --> EsperandoAccion
        EsperandoAccion --> Ninguna
        EsperandoAccion --> AusenciaMarcada
    }
		 AusenciaMarcada --> RegistroDB : Falto
     Ninguna --> RegistroDB : Asistio
    RegistroDB --> EnCamino : Siguiente Parada
    RegistroDB --> AlColegio : Es la última parada

    AlColegio --> Completado : Radio < 50m <br> a colegio <br>(Finalización Automática)
    Completado --> [*]
```

**Descripción de cada estado:**

| Estado          | Condición                                           | Contenido del panel                                        |
| --------------- | --------------------------------------------------- | ---------------------------------------------------------- |
| `SinRecorridos` | `recorridos.length === 0`                           | Icono Bus + “No hay recorridos hoy”                        |
| `PreRecorrido`  | `!routeActive`                                      | Nombre ruta, horario, badge `X estudiantes`, botón Iniciar |
| `EnCamino`      | `routeActive && !estaEnGeocerca && nextStudent`     | MapPin + nombre próximo estudiante + dirección + ETA       |
| `EnGeocerca`    | `routeActive && dentroDeZona && estudianteGeocerca` | “Llegando a:” + nombre + ETA + botón MARCAR AUSENCIA       |
| `AlColegio`     | `routeActive && !nextStudent && !estaEnGeocerca`    | Bus + “En camino al colegio” + ETA final                   |
| `Completado`    | `rutaCompletada === true`                           | ✅ + “¡Ruta Completada!” + hora llegada                    |

**Auto-finalización al colegio:**

Cada tick GPS, si `enCaminoAlColegio && distancia(bus, colegio) ≤ 50m`:

1. Push a padres: “🏫 Llegaron al colegio a las {hora}”
2. `finalizarRecorrido(idAsignacion)`
3. `setRouteActive(false)` → `setRutaCompletada(true)`

**Cámara del mapa (RouteMap):**

- Zoom: 16 (más contexto visual que 17)
- Pitch: 30° (perspectiva 3D moderada)
- Auto-follow: solo si usuario no interactuó últimos 8 segundos
- Throttle animación: omite si cambio < 5m Y < 5° bearing
- Bearing del marker: suavizado EMA(0.3), congelado cuando bus parado

---

## 11. Estado Actual vs Planificado

<!-- fuente: git log --oneline (214 commits), análisis de archivos implementados, backlog Diego 2026-02-22 -->

| Módulo                    | Funcionalidades completadas                                                                                                                                                                        | En desarrollo                                                                                                     | Pendientes (backlog)                                                                                                     | %        |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | -------- |
| **0. Base de Datos**      | 13 tablas, 24 RPCs, 34 migraciones, RLS en todas                                                                                                                                                   | —                                                                                                                 | Storage (avatares), tablas para historial de recorridos                                                                  | **95%**  |
| **1. Autenticación**      | Login, AuthContext, AuthGuard, persistencia sesión, push token registro, logout                                                                                                                    | —                                                                                                                 | —                                                                                                                        | **100%** |
| **2. Admin — Usuarios**   | CRUD choferes, CRUD padres, CRUD estudiantes, asignaciones, Edge Functions crear/eliminar, React Query cache, contador busetas, acción rápida Reportes                                             | —                                                                                                                 | Editar usuario existente, **importación masiva CSV/JSON** (choferes, padres, estudiantes)                                | **90%**  |
| **3. Admin — Rutas**      | CRUD rutas, CRUD paradas en mapa, CRUD busetas, optimización Google Directions, polyline, configuración colegio                                                                                    | —                                                                                                                 | **Casos edge: 2 estudiantes en misma parada, paradas muy cercanas** (< 50m), historial de recorridos con exportación PDF | **100%** |
| **4. Dashboard Chofer**   | Tracking GPS V3, UI fullscreen glass, máquina de estados (6 estados), auto-finalización al colegio, geocercas 150m location-driven, ETAs Google Directions, lista estudiantes, notificaciones push | —                                                                                                                 | **Chat con padre**, **notificación si el bus se desvía de la ruta**, manejo de 2 estudiantes en misma parada             | **95%**  |
| **5. Dashboard Padre**    | Tracking Realtime WebSocket, ETAs Google Directions + fallback Haversine, timeline, multi-hijo, marcar ausencia, notificaciones push                                                               | **Restricción: padre no puede marcar presente una vez iniciada la ruta** (lógica pendiente de validación backend) | **Chat con chofer**, notificación de desvío del bus                                                                      | **90%**  |
| **6. Perfiles**           | Ver perfil (admin, chofer, padre), logout                                                                                                                                                          | Editar foto de perfil                                                                                             | Cambiar contraseña                                                                                                       | **90%**  |
| **7. Funcionalidades UX** | Geocercas location-driven (150m), ETAs dinámicos, timezone Ecuador, haptic feedback, anuncios broadcast, driver UI glass panels                                                                    | Anuncios UI, **custom AlertBox** (reemplazar Alert nativo de RN)                                                  | **Dark mode**, **historial de recorridos + reportes exportables en PDF**, mejoras UI/UX generales, importación CSV/JSON  | **75%**  |

### Métricas reales del repositorio

| Métrica                    | Valor                                           |
| -------------------------- | ----------------------------------------------- |
| Total de commits           | 214                                             |
| Pantallas implementadas    | 24 (admin: 16, driver: 3, parent: 3, common: 2) |
| Componentes de features    | 27                                              |
| Componentes compartidos    | 19                                              |
| Servicios TypeScript       | 18                                              |
| Edge Functions             | 5                                               |
| RPCs PostgreSQL            | 24                                              |
| Migraciones SQL            | 34                                              |
| Tablas en BD               | 13                                              |
| Uso de `any` en TypeScript | 0 (política estricta)                           |

---

## 12. Preguntas Técnicas

### Categoría 1: Decisiones Arquitectónicas

- **¿Por qué Supabase y no Firebase?**
  Supabase usa PostgreSQL relacional con RLS nativo, ideal para un sistema con múltiples roles y relaciones complejas (padre → estudiante → parada → ruta → chofer). Firebase Firestore es NoSQL y requeriría duplicación de datos para consultas eficientes. Además, Supabase permite RPCs con SECURITY DEFINER que resuelven el problema de acceso cross-rol sin exponer datos sensibles. Evidencia: `supabase/migrations/` con 34 migraciones relacionales.
- **¿Por qué Expo Router y no React Navigation?**
  Expo Router es file-based (similar a Next.js), lo que reduce el boilerplate de navegación y permite que la estructura de carpetas refleje directamente la jerarquía de rutas por rol (`app/admin/`, `app/driver/`, `app/parent/`). AuthGuard se implementa en un solo lugar (`app/_layout.tsx`). Evidencia: `components/AuthGuard.tsx:34-39`.
- **¿Cómo manejas el estado global sin Redux?**
  Context API con un único contexto `AuthContext` que provee session, user y profile. El estado de UI (tracking, paradas, ubicación) se maneja localmente en cada pantalla con `useState`/`useMemo`/`useEffect`. Redux sería sobre-ingeniería para la escala del proyecto. Evidencia: `contexts/AuthContext.tsx`.

### Categoría 2: Seguridad

- **¿Cómo evitas que un padre vea datos de otros padres?**
  Combinación de dos capas: (1) RLS en PostgreSQL con políticas `WHERE id_padre = auth.uid()` que operan en el servidor — aunque el cliente envíe una query incorrecta, la BD la filtra. (2) RPCs con SECURITY DEFINER que verifican internamente que el `auth.uid()` tenga relación con los datos solicitados antes de retornarlos. Evidencia: `supabase/migrations/20260213_rls_padres_ver_paradas.sql`, `get_mis_estudiantes_con_ruta`.
- **¿Por qué usas Edge Functions para crear usuarios?**
  Crear un usuario en Supabase Auth requiere la `service_role_key` que tiene permisos de superusuario. Exponer esta clave en el cliente sería una vulnerabilidad crítica. Las Edge Functions (Deno) la guardan en variables de entorno del servidor y solo ejecutan la operación tras verificar que el solicitante es admin. Evidencia: `supabase/functions/crear-usuario/`, `lib/services/admin.service.ts`.

### Categoría 3: Funcionalidad Técnica

- **¿Cómo funciona el tracking en tiempo real?**
  **Chofer (publicación):** Al conceder permisos GPS, se llama `getCurrentPositionAsync()` inmediatamente para mostrar el marcador de la buseta antes de iniciar ruta. Al iniciar el recorrido, activa una única
  suscripción `watchPositionAsync(accuracy: BestForNavigation, timeInterval: 3s, distanceInterval: 5m)` que persiste durante todo el trayecto sin reinicios. Cada tick GPS pasa por un **pipeline de 7 pasos**: (A)
  filtro de precisión `accuracy > 50m` → descartar; (B) anti-teleportación — velocidad implícita `> 150 km/h`
  → descartar; (C) criterio híbrido de movimiento `distancia > 2m OR speed > 3 km/h`; (D) estado `activo /     lento / detenido` por contador de updates consecutivos; (E) bearing suavizado con EMA(0.3) calculado desde
  posiciones consecutivas — congelado al detenerse para evitar snap a 0°; (F) throttle de setState — omite
  render si `distancia < 2m AND bearingDiff < 3°`; (G) publica `setUbicacionActual({lat, lon, bearing,          speed})` y escribe a BD según umbral por estado (`activo` → cada 15m, `lento` → cada 25m, `detenido` →
  nunca). En paralelo, `calcularETAsRuta()` hace una única llamada a Google Directions API con todos los
  waypoints y publica el resultado como JSONB en `estados_recorrido.eta_paradas`. **Padre (recepción):** Se
  suscribe vía WebSocket con `suscribirseAUbicaciones(idAsignacion, callback)` — cada INSERT en
  `ubicaciones_bus` llega en menos de 1 segundo y actualiza el marker en el mapa. Para los ETAs, hace polling
  cada 10 segundos llamando al RPC `get_estado_recorrido_por_ruta(idRuta)` (SECURITY DEFINER, bypasea RLS).
  Evidencia: `lib/hooks/useGPSTracking.ts`, `lib/services/ubicaciones.service.ts:102-138`,
  `lib/services/geocercas.service.ts:295-371`.
- **¿Cómo calculas el ETA y qué tan preciso es?**
  El sistema usa Google Directions API a través de `calcularETAsRuta()` (`lib/services/geocercas.service.ts:295-371`). Se hace **una sola llamada** `getRouteForWaypoints([bus, parada1, parada2, ..., colegio])` que retorna los legs con duración acumulada en segundos. Los ETAs son coherentes entre sí — el ETA al colegio incluye el tiempo de todas las paradas anteriores. El resultado se persiste en `estados_recorrido.eta_paradas` como JSONB `{"uuid_parada": minutos, "colegio": minutos}` y el padre lo lee vía RPC `get_estado_recorrido_por_ruta` (SECURITY DEFINER, bypasea RLS). Si Google Directions falla, el sistema usa Haversine x 1.4 como fallback acumulativo. Una caché Map con TTL de 1 min y threshold de 50m evita requests redundantes.
- **¿Cómo implementaste el sistema de geocercas?**
  **Enfoque location-driven** (`lib/hooks/useGeofencing.ts`): en cada actualización de GPS, el hook busca el estudiante pendiente más cercano sin consultar la BD. Si la distancia ≤ 150m (radio configurado en `app/driver/index.tsx`), activa el panel de geocerca. Flujo completo:
  1. Al iniciar recorrido: `inicializarEstadosGeocercas()` crea registros `pendiente` en `estados_geocercas_recorrido` para cada estudiante.
  2. Cada tick GPS: filtra estudiantes `estado != ausente && estado != completado`, ordena por distancia Haversine, selecciona el más cercano.
  3. **Al entrar** (dist ≤ 150m, primera vez): RPC `entrada_geocerca` → estado `en_zona` + push al padre “La buseta está cerca”.
  4. **Al salir** (dist > 150m): RPC `salida_geocerca` → estado `completado` + asistencia `presente` automática.
  5. **Marcar ausente manualmente**: chofer toca botón en panel → `marcarAusente()` + `marcarEstudianteCompletado(..., 'ausente')` + push al padre.
  6. **Refs anti-duplicado**: `estudianteEnZonaRef` evita registrar doble entrada; `estudiantesProcesadosRef` (Set) impide re-entrar al mismo geocerca.
  Evidencia: `lib/hooks/useGeofencing.ts`, `lib/services/geocercas.service.ts`, `supabase/migrations/20260215_rpc_geocercas.sql`.

### Categoría 4: Limitaciones Honestas

- **¿Qué limitaciones tiene el sistema actualmente?**
  1. **Chat padre-chofer**: No implementado — el tab en BottomNavigation es un placeholder. Ni backend ni frontend real.
  2. **Restricción de asistencia**: Un padre puede marcar presente a su hijo incluso después de que la ruta inició — la lógica de bloqueo por estado de recorrido está pendiente de implementar en el backend.
  3. **Desvío de ruta**: No hay detección ni notificación cuando el bus se aleja significativamente de la ruta planificada.
  4. **Casos edge de paradas**: Dos estudiantes en la misma parada o paradas muy cercanas (< 50m) pueden generar comportamientos inesperados en la máquina de geocercas — no hay lógica especial para este caso.
  5. **Historial y reportes**: No hay pantalla de historial de recorridos pasados ni exportación de reportes en PDF.
  6. **Importación masiva**: Sin carga de datos vía CSV o JSON — cada usuario debe crearse manualmente desde el panel admin.
  7. **Dark mode**: Solo existe un tema claro. No implementado modo oscuro.
  8. **Custom AlertBox**: Se usa el `Alert` nativo de React Native, sin UI personalizada que combine con el diseño del sistema.
  9. **Offline**: Sin modo offline — requiere conectividad constante tanto en chofer como en padre.
  10. **Tests**: Sin tests unitarios automatizados — todas las validaciones son manuales en dispositivo físico.
- **¿Qué harías diferente si empezaras de nuevo?**
  Implementaría tests unitarios con Jest desde el inicio, especialmente para funciones críticas como `calcularETAsRuta()`, `estaDentroDeGeocerca()` y los RPCs de PostgreSQL. También diseñaría el esquema de `estados_recorrido` con zona horaria explícita (TIMESTAMPTZ vs DATE) desde el comienzo para evitar el bug UTC midnight que requirió una migración correctiva. Nota: Supabase Realtime y React Query ya están implementados en la versión actual. Evidencia: `lib/services/ubicaciones.service.ts:102-138`, `app/_layout.tsx:13-19`.

### Categoría 5: Proceso de Desarrollo

- **¿Cómo validaste que el sistema funciona?**
  Pruebas manuales en dispositivo físico Android con eas build. El sistema GPS requiere ubicación real — se validó en campo con el bus en movimiento. Las políticas RLS se verificaron con el cliente Supabase Studio intentando queries entre roles diferentes.
- **¿Qué metodología seguiste?**
  Desarrollo iterativo individual con integración de herramientas de IA (Claude Code + MCP Supabase/Notion/GitHub). Gestión de tareas en Notion con 7 módulos y 3 estados (Sin empezar → En curso → Listo). Git con commits semánticos (gitmoji). 218 commits distribuidos en ~4 semanas de desarrollo activo.

---

## 13. Funcionalidades en Desarrollo

### 13.1 Chat Padre–Chofer

<!-- fuente: components/BottomNavigation.tsx (middleTab placeholder), sección 11 backlog -->

El sistema contempla un módulo de mensajería directa entre padre y chofer, accesible desde la pestaña central (`middleTab`) del `BottomNavigation`. La funcionalidad facilita comunicación en tiempo real durante el recorrido activo sin salir de la aplicación.

**Diseño planificado:**

| Característica       | Detalle                                                                          |
| -------------------- | -------------------------------------------------------------------------------- |
| Canal                | Mensajes de texto 1:1 por recorrido activo (id_asignacion)                       |
| Actores              | Padre ↔ Chofer                                                                   |
| Persistencia         | Tabla `mensajes_chat` (`id_asignacion`, `id_emisor`, `contenido`, `leido`, `created_at`) |
| Tiempo real          | Suscripción Supabase Realtime (INSERT en `mensajes_chat`)                        |
| Seguridad (RLS)      | Cada actor ve únicamente los mensajes de sus propias asignaciones activas        |
| Notificaciones       | Push via Edge Function `send-push-notification` al recibir un mensaje nuevo      |

**Flujo planificado:**

```mermaid
sequenceDiagram
    actor P as Padre
    participant DB as mensajes_chat
    participant RT as Supabase Realtime
    actor C as Chofer

    P->>DB: INSERT mensaje (id_asignacion, contenido)
    DB-->>RT: Evento INSERT broadcast
    RT-->>C: Nuevo mensaje recibido (< 1 s)
    C->>DB: INSERT respuesta
    RT-->>P: Respuesta en tiempo real (< 1 s)
```

**Estado actual:** El `BottomNavigation` expone el `middleTab` como placeholder de navegación. La tabla `mensajes_chat`, sus políticas RLS y las RPCs asociadas están pendientes de implementación. El `ChatPanel` (ver sección 6) se integrará en `features/driver/` y `features/parent/`.

---

### 13.2 Reporte de Asistencias — Exportación PDF

<!-- fuente: app/admin/index.tsx (acción rápida "Reportes"), sección 11 backlog -->

El administrador podrá generar y exportar reportes de asistencia en formato PDF directamente desde el panel de administración, con filtros por fecha, ruta y estudiante.

**Diseño planificado:**

| Parámetro            | Detalle                                                                 |
| -------------------- | ----------------------------------------------------------------------- |
| Acceso               | `app/admin/` → acción rápida "Reportes" → `app/admin/reportes.tsx`      |
| Filtros              | Rango de fechas, ruta, estudiante individual                            |
| Contenido del reporte | Nombre estudiante, ruta, fecha, estado (presente/ausente), chofer      |
| Generación PDF       | `expo-print` + plantilla HTML → PDF nativo                              |
| Compartir / guardar  | `expo-sharing` para enviar o descargar el archivo                       |
| RPC requerida        | `get_reporte_asistencias(desde, hasta, id_ruta?)` — SECURITY DEFINER    |

**Flujo planificado:**

```mermaid
sequenceDiagram
    actor A as Admin
    participant UI as app/admin/reportes.tsx
    participant RPC as get_reporte_asistencias
    participant PDF as expo-print

    A->>UI: Selecciona filtros (fecha, ruta)
    UI->>RPC: get_reporte_asistencias(desde, hasta, id_ruta?)
    RPC-->>UI: [{estudiante, fecha, estado, chofer}]
    UI->>PDF: printToFileAsync(htmlTemplate)
    PDF-->>A: Archivo PDF generado
    A->>A: Compartir / Descargar
```

**Estado actual:** La acción rápida "Reportes" está visible en el dashboard del administrador. La pantalla `app/admin/reportes.tsx`, la RPC `get_reporte_asistencias` y la integración con `expo-print` están pendientes de implementación.

---

### 13.3 Importación Masiva de Usuarios — CSV

<!-- fuente: sección 11 backlog admin-usuarios -->

El administrador podrá cargar múltiples usuarios (choferes, padres, estudiantes) mediante archivos CSV, eliminando la necesidad de registros manuales uno a uno.

**Campos requeridos por entidad:**

| Entidad importable | Campos CSV requeridos                                         |
| ------------------ | ------------------------------------------------------------- |
| Choferes           | `nombre`, `apellido`, `correo`, `licencia`                    |
| Padres             | `nombre`, `apellido`, `correo`, `domicilio`, `tipo_representante` |
| Estudiantes        | `nombre`, `apellido`, `correo_padre`, `id_parada`             |

**Flujo planificado:**

```mermaid
flowchart TD
    A[Admin selecciona archivo CSV] --> B[expo-document-picker]
    B --> C[Parsear CSV en cliente]
    C --> D{Validar campos requeridos}
    D --> |Errores encontrados| E[Mostrar filas inválidas al admin]
    D --> |Validación OK| F[Edge Function crear-usuario<br>por cada fila válida]
    F --> G[Supabase Auth + tabla profiles]
    G --> H[Reporte final: N creados / M errores]
```

**Consideraciones de seguridad:**

- La creación masiva reutiliza la Edge Function `crear-usuario` para mantener el flujo de seguridad existente (`service_role_key` solo en servidor, nunca en el cliente).
- Se implementará rate limiting para evitar sobrecarga en la base de datos durante importaciones grandes.
- Los correos duplicados retornan error controlado sin interrumpir la importación del resto de filas.

**Estado actual:** Pendiente de implementación. La Edge Function `crear-usuario` existente es compatible con el flujo planificado; únicamente requiere la pantalla de carga, el parser CSV y el manejo de errores por fila.
