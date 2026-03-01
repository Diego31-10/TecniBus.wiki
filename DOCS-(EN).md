# TECHNICAL DOCUMENTATION — ENGLISH

## 1. General Overview

<!-- source: package.json, CLAUDE.md -->

**TecniBus** is a mobile school transport management system built with React Native and Supabase. It enables real-time bus tracking, attendance management, and coordination among three system actors: institutional administrator, drivers, and parents.

| Attribute                   | Value                                                    |
| --------------------------- | -------------------------------------------------------- |
| **Platform**                | iOS and Android (Expo Go / APK)                          |
| **Framework**               | React Native + Expo SDK 54.0.33                          |
| **Language**                | TypeScript ~5.9.2 (strict mode, no `any`)                |
| **Routing**                 | Expo Router ~6.0.23 (file-based)                         |
| **Styles**                  | NativeWind ^4.2.1 (Tailwind CSS for RN)                  |
| **Backend**                 | Supabase (PostgreSQL + Auth + Edge Functions + Realtime) |
| **Supabase Client**         | @supabase/supabase-js ^2.90.1                            |
| **Maps**                    | react-native-maps 1.20.1                                 |
| **GPS**                     | expo-location ~19.0.8                                    |
| **Notifications**           | expo-notifications ~0.32.16                              |
| **Cache / Server State**    | @tanstack/react-query ^5.90.21 (admin screens)           |
| **Academic context**        | Pre-thesis defense — February 2026                       |

---

## 2. System Architecture

<!-- source: app/_layout.tsx, contexts/AuthContext.tsx, lib/services/supabase.ts -->

```mermaid
graph TB
    subgraph Client["📱 Client — React Native / Expo"]
        RL["app/_layout.tsx<br>Root Layout + AuthProvider"]
        AG["AuthGuard.tsx<br>Route protection by role"]
        RL --> AG
        AG --> A["app/admin/<br>16 screens"]
        AG --> D["app/driver/<br>3 screens"]
        AG --> P["app/parent/<br>3 screens"]
        A --> FA["features/admin/<br>11 components"]
        D --> FD["features/driver/<br>5 components"]
        P --> FP["features/parent/<br>11 components"]
        FA & FD & FP --> SC["components/<br>19 shared"]
        SC --> CTX["contexts/AuthContext.tsx<br>Global auth + profile state"]
        CTX --> SVC["lib/services/<br>18 TypeScript services"]
    end
    subgraph Backend["☁️ Backend — Supabase"]
        SVC --> AUTH["Auth<br>JWT + email/password"]
        SVC --> DB["PostgreSQL<br>13 tables + RLS"]
        SVC --> EF["Edge Functions<br>5 Deno endpoints"]
        SVC --> RT["Realtime<br>5s Polling + Broadcast"]
        DB --> RPC["24 RPCs<br>SECURITY DEFINER"]
    end
    subgraph Ext["🔌 External APIs"]
        EF --> PUSH["Expo Push<br>Notifications"]
        SVC --> MAPS["Google Directions API<br>Route optimization"]
    end
```

---

## 3. Use Cases by Role

<!-- source: app/admin/, app/driver/, app/parent/, components/AuthGuard.tsx -->

```mermaid
flowchart LR
    ADMIN(("👨‍💼 <br> Admin"))
    CHOFER(("🚌 <br> Driver"))
    PADRE(("👨‍👦 <br> Parent"))

    ADMIN --> A1["Manage drivers<br>(CRUD)"]
    ADMIN --> A2["Manage parents<br>(CRUD)"]
    ADMIN --> A3["Manage students<br>(CRUD + assignment)"]
    ADMIN --> A4["Manage routes + stops<br>(interactive map)"]
    ADMIN --> A5["Manage buses"]
    ADMIN --> A6["Assign driver → route"]
    ADMIN --> A7["Configure school location"]
    ADMIN --> A8["View global statistics"]
    ADMIN --> A9["Export PDF<br>attendance report"]
    ADMIN --> A10["Import users<br>from CSV"]

    CHOFER --> C1["View assigned route"]
    CHOFER --> C2["Start / end trip"]
    CHOFER --> C3["View student list"]
    CHOFER --> C4["Mark absences manually"]
    CHOFER --> C5["Share GPS in real time"]
    CHOFER --> C6["View map with optimized route"]
    CHOFER --> C7["Automatic geofences<br>(stop entry/exit)"]
    CHOFER --> C8["Chat with parent<br>(in development)"]

    PADRE --> P1["View real-time tracking"]
    PADRE --> P2["View bus ETA<br>to their stop"]
    PADRE --> P3["Mark child absent"]
    PADRE --> P4["View trip timeline"]
    PADRE --> P5["Switch between children<br>(multi-student)"]
    PADRE --> P6["Receive push notifications"]
    PADRE --> P7["Chat with driver<br>(in development)"]

```

---

## 4. Authentication Flow

<!-- source: contexts/AuthContext.tsx, components/AuthGuard.tsx, app/login.tsx -->

```mermaid
sequenceDiagram
    actor U as User
    participant L as app/login.tsx
    participant CTX as AuthContext
    participant SB as Supabase Auth
    participant DB as profiles (DB)
    participant AG as AuthGuard

    U->>L: email + password
    L->>SB: signInWithPassword()
    SB-->>CTX: onAuthStateChange(SIGNED_IN, session)
    CTX->>DB: SELECT * FROM profiles WHERE id = user.id
    DB-->>CTX: {nombre, apellido, rol}
    CTX->>CTX: setProfile({...})
    CTX->>SB: registerForPushNotifications() if rol=padre/chofer
    AG->>AG: useEffect(user, profile, loading)
    AG-->>U: router.replace('/admin') if rol=admin
    AG-->>U: router.replace('/parent') if rol=padre
    AG-->>U: router.replace('/driver') if rol=chofer
```

---

## 5. Role & Permission System

<!-- source: components/AuthGuard.tsx:34-39, contexts/AuthContext.tsx:76, supabase/migrations/*rls*.sql -->

| Feature                          | Admin | Driver | Parent |
| -------------------------------- | :---: | :----: | :----: |
| Manage users (CRUD)              | ✅    | ❌     | ❌     |
| View global statistics           | ✅    | ❌     | ❌     |
| Create/edit routes and stops     | ✅    | ❌     | ❌     |
| Assign driver to route           | ✅    | ❌     | ❌     |
| Configure school location        | ✅    | ❌     | ❌     |
| View own assigned route          | ❌    | ✅     | ❌     |
| Start/end trip                   | ❌    | ✅     | ❌     |
| Publish GPS (heading + speed)    | ❌    | ✅     | ❌     |
| Mark attendance (geofence)       | ❌    | ✅     | ❌     |
| View child tracking in real time | ❌    | ❌     | ✅     |
| View bus ETA → own stop          | ❌    | ❌     | ✅     |
| Mark own child absent            | ❌    | ❌     | ✅     |
| View own profile                 | ✅    | ✅     | ✅     |
| Receive push notifications       | ❌    | ✅     | ✅     |
| Chat with parent / driver        | ❌    | ✅     | ✅     |
| Export PDF attendance report     | ✅    | ❌     | ❌     |
| Import users from CSV            | ✅    | ❌     | ❌     |

**Implementation**: PostgreSQL RLS on all tables + RPCs with `SECURITY DEFINER` for controlled cross-role access.

---

## 6. Main Components

<!-- source: find features/ components/ -name '*.tsx' -->

### Features by domain

| Component               | Location                        | Responsibility                                                                                                             | Status |
| ----------------------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | :----: |
| `AdminStatsGrid`        | features/admin/                 | Real-time KPIs (students, drivers, active routes)                                                                          | ✅     |
| `RouteMapEditor`        | features/admin/components/      | Interactive map for creating/editing routes with stops                                                                     | ✅     |
| `ParadaFormSheet`       | features/admin/components/      | Bottom sheet for adding stops on the map                                                                                   | ✅     |
| `CreateUserModal`       | features/admin/components/      | CRUD modal for creating drivers/parents                                                                                    | ✅     |
| `MapCard`               | features/driver/                | Map with optimized route, bus location and polyline                                                                        | ✅     |
| `NextStudentHero`       | features/driver/                | Card for next student to pick up with real ETA                                                                             | ✅     |
| `DriverQuickStats`      | features/driver/                | Stats: pending students, completed, ETA end of route                                                                       | ✅     |
| `EstudianteActualPanel` | features/driver/                | Student list panel with geofence states                                                                                    | ✅     |
| `RecorridoSelector`     | features/driver/                | Active trip selector for the day                                                                                           | ✅     |
| `ParentTrackingHero`    | features/parent/                | Main card: student name, driver, online status                                                                             | ✅     |
| `EstimatedArrivalBadge` | features/parent/                | Dynamic ETA badge in minutes read from `eta_paradas` published by the driver (Google Directions API + Haversine fallback)  | ✅     |
| `TodayTimeline`         | features/parent/                | Stop timeline with start time and real ETAs                                                                                | ✅     |
| `DraggableBottomSheet`  | features/parent/                | Draggable bottom sheet for lower panel                                                                                     | ✅     |
| `StudentSelector`       | features/parent/                | Active child selector modal (multi-student)                                                                                | ✅     |
| `RecorridoStatusBadge`  | features/parent/                | Active/inactive trip badge                                                                                                 | ✅     |
| `ChatPanel`             | features/driver/ features/parent/ | Real-time messaging panel (parent ↔ driver) per active trip                                                             | 🔄     |

### Key shared components

| Component          | Responsibility                                             |
| ------------------ | ---------------------------------------------------------- |
| `AuthGuard`        | Route protection + role-based redirection                  |
| `RouteMap`         | Reusable map (stops, bus, school, polyline)                |
| `BottomNavigation` | Bottom navbar with `middleTab` (chat/tracking by role)     |
| `DashboardHeader`  | Gradient header with icon and subtitle by role             |
| `AnimatedCard`     | Card with entrance animation controlled by delay           |
| `Toast`            | In-app notification system                                 |

---

## 7. Folder Structure

<!-- source: find . -type f -name '*.tsx' -o -name '*.ts' | grep -v node_modules -->

```jsx
tecnibus/
├── app/                          # Screens (Expo Router file-based)
│   ├── _layout.tsx               # Root: AuthProvider + AuthGuard
│   ├── index.tsx                 # Conditional redirect by session
│   ├── login.tsx                 # Authentication screen
│   ├── admin/                    # 16 screens — role: admin
│   │   ├── index.tsx             # Dashboard with statistics
│   │   ├── choferes/index.tsx    # CRUD drivers
│   │   ├── padres/index.tsx      # CRUD parents
│   │   ├── estudiantes/          # CRUD students ([id], create, index)
│   │   ├── rutas/                # CRUD routes ([id], create, index)
│   │   ├── busetas/index.tsx     # Bus management
│   │   ├── asignaciones.tsx      # Driver-route assignments
│   │   ├── configuracion.tsx     # School location
│   │   ├── anuncios.tsx          # Announcements (in development)
│   │   ├── perfil.tsx            # Admin profile
│   │   └── settings.tsx          # Settings + logout
│   ├── driver/                   # 3 screens — role: driver
│   │   ├── index.tsx             # Tracking dashboard + geofences
│   │   ├── perfil.tsx            # Driver profile
│   │   └── settings.tsx          # Settings + logout
│   └── parent/                   # 3 screens — role: parent
│       ├── index.tsx             # Map + tracking + timeline
│       ├── perfil.tsx            # Parent profile
│       └── settings.tsx          # Settings + logout
├── features/                     # Domain components
│   ├── admin/                    # 11 admin components
│   ├── driver/                   # 5 driver components
│   └── parent/                   # 11 parent components
├── components/                   # 19 shared components
│   ├── layout/                   # BottomNavigation, DashboardHeader, Section
│   ├── ui/                       # ActionCard, StatCard, StatusPanel
│   └── RouteMap.tsx              # Reusable map with react-native-maps
├── contexts/
│   └── AuthContext.tsx           # Global state: session, user, profile
├── lib/
│   ├── services/                 # 18 TypeScript services
│   │   ├── geocercas.service.ts  # Haversine, calcularETA, geofencing 100m
│   │   ├── ubicaciones.service.ts # GPS tracking + polling
│   │   ├── recorridos.service.ts # Start/end + polyline
│   │   ├── admin.service.ts      # CRUD users via Edge Functions
│   │   └── notifications.service.ts # Expo push tokens
│   ├── constants/
│   │   └── colors.ts             # Color palette by role (tecnibus[])
│   ├── utils/
│   │   └── haptics.ts            # Haptic feedback by intensity
│   └── types/
│       └── database.types.ts     # Types generated from Supabase
└── supabase/
    ├── functions/                # 5 Edge Functions (Deno)
    │   ├── crear-usuario/        # POST: create profile + role (admin only)
    │   ├── eliminar-usuario/     # DELETE: remove auth user + profile
    │   ├── send-push-notification/ # Send push via Expo
    │   ├── notificar-asistencia/ # Attendance notifications
    │   └── broadcast-anuncio/    # Announcements to parents
    └── migrations/               # 34 SQL migrations
```

---

## 8. Data Model

<!-- source: supabase/migrations/ (34 SQL files analyzed) -->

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

    profiles ||--o| padres : is_parent
    profiles ||--o| choferes : is_driver
    choferes ||--o{ asignaciones_ruta : has
    rutas ||--o{ asignaciones_ruta : in
    rutas ||--o{ paradas : has
    paradas ||--o{ estudiantes : assigned_to
    padres ||--o{ estudiantes : represents
    busetas ||--o{ choferes : assigned_to
    asignaciones_ruta ||--o| estados_recorrido : state
    asignaciones_ruta ||--o{ ubicaciones_bus : GPS
    asignaciones_ruta ||--o{ asistencias : in
    asignaciones_ruta ||--o{ estados_geocercas_recorrido : geofences
    estudiantes ||--o{ asistencias : records
    estudiantes ||--o{ estados_geocercas_recorrido : state

```

---

## 9. Critical Operation Flow — Real-Time GPS Tracking + ETAs

### 9.1 GPS Pipeline V3 — Advanced Uber-Style Tracking

<!-- source: lib/hooks/useGPSTracking.ts -->

**Architecture:** A single `watchPositionAsync` subscription for the entire trip. When permissions are granted, `getCurrentPositionAsync()` is called immediately to display the driver's marker before the trip starts.

**Configuration by trip state:**

| Parameter          | Active trip         | Pre-trip      |
| ------------------ | ------------------- | ------------- |
| `accuracy`         | `BestForNavigation` | `Balanced`    |
| `timeInterval`     | 3 000 ms            | 10 000 ms     |
| `distanceInterval` | 5 m                 | 20 m          |

**7-step pipeline (per GPS tick):**

| Step | Name                      | Logic                                                                                         |
| ---- | ------------------------- | --------------------------------------------------------------------------------------------- |
| A    | Accuracy filter           | `accuracy > 50m` → **discard**                                                                |
| B    | Anti-teleportation        | implied speed `> 150 km/h` → **discard**                                                      |
| C    | Hybrid movement criterion | `distance > 2m OR speed > 3 km/h` = moving                                                   |
| D    | Movement state            | `≥ 3 updates stopped` → `stopped`; `≤ 8m` → `slow`; `> 8m` → `active`                       |
| E    | Bearing EMA               | `bearing = current + diff*0.3`; shortest-path wraparound 350°→10°; **frozen when stopped**   |
| F    | setState throttle         | Only if `prev != null AND dist < 2m AND bearingDiff < 3°` → skip render                      |
| G    | Publish + write DB        | `setUbicacionActual()` • `guardarUbicacion()` based on threshold                              |

**DB write thresholds by state:**

| State      | DB Threshold | Criterion             |
| ---------- | ------------ | --------------------- |
| `active`   | 15 m         | Normal movement       |
| `slow`     | 25 m         | Slow movement         |
| `stopped`  | **never**    | 3+ updates no movement |

```mermaid
sequenceDiagram

actor C as Driver

participant GPS as GPS System

participant SRV as Database

participant GM as Google Maps

actor P as Parent

Note over C,P: — Trip Start —

C->>SRV: Press "Start trip"

SRV->>GM: Request optimized route with all stops

GM-->>SRV: Optimized route + real street path

SRV-->>C: Full route with all stops on map

SRV-->>P: Full route with child's stop on map

P->>SRV: Subscribe to realtime locations

loop Every 3 seconds while trip is active

C->>GPS: Receives GPS signal from device

GPS->>GPS: Validate signal quality

Note right of GPS: Discard if accuracy > 50m<br/>Discard if implied speed > 150 km/h

GPS->>SRV: Send new bus location

Note right of SRV: Only saves if bus moved:<br/>• Moving → every 15m<br/>• Slow → every 25m<br/>• Stopped → never saves

SRV-->>P: Map updated in under 1 second
SRV-->>C: Map updated

GPS->>GM: How many minutes from bus to each pending stop?

Note right of GM: Single call with all<br/>pending stops

GM-->>GPS: Exact minutes via real street routes

GPS->>SRV: Save estimated arrival times

SRV-->>P: Shows ETA: "Bus in 8 min"
SRV-->>C: Shows ETA: "Next stop in 8 min"

end
```

### 9.2 Real-Time Reception (DB → Parent)

```mermaid
sequenceDiagram
    participant PA as app/parent/index.tsx
    participant RT as Supabase Realtime WebSocket
    participant RPC2 as get_estado_recorrido_por_ruta
    participant MAP as react-native-maps
    Note over PA: On screen mount
    PA->>RT: suscribirseAUbicaciones(idAsignacion, callback)
    RT-->>PA: INSERT event ubicaciones_bus in under 1 second
    PA->>PA: setUbicacionBus new location
    PA->>MAP: move bus marker instantly
    Note over PA: ETA polling every 10 seconds
    PA->>RPC2: get_estado_recorrido_por_ruta(idRuta) SECURITY DEFINER
    RPC2-->>PA: active, hora_inicio, id_asignacion, eta_paradas
    PA->>PA: setEstimatedMinutes eta_paradas childStop
    PA->>PA: setEtaColegio eta_paradas school
```

---

## 9.3 Trip State Diagram

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Active : start_trip
    Active --> Active : GPS tick, calcularETAsRuta,<br> UPDATE eta_paradas
    Active --> Finished : end_trip
    Finished --> [*]
```

**Design decisions:** `iniciar_recorrido()` automatically closes sessions with `activo=true` from previous days before creating today's session (prevents orphan rows). `finalizar_recorrido()` closes **all** `activo=true` rows for that `id_asignacion` without a date filter — fixing the UTC midnight bug that affected routes in Ecuador (UTC−5).

---

## 9.4 Technical Decisions and Solved Problems

| #   | Detected problem                                      | Root cause                                                                                     | Implemented solution                                                                            |
| --- | ----------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 1   | `.single()` failed with multiple rows                 | PostgREST throws HTTP 406 with 0 or >1 rows                                                    | Exclusive access via RPC SECURITY DEFINER that always returns 0 or 1 row                        |
| 2   | RLS blocked `estados_recorrido` for parents           | Direct PostgREST query returned null even when the active row existed                          | `get_estado_recorrido_por_ruta` (SECURITY DEFINER) bypasses RLS and returns `eta_paradas`       |
| 3   | UTC midnight bug — sessions not closing               | `WHERE fecha = CURRENT_DATE` (UTC) doesn't apply to Ecuador (UTC−5, routes after 17:00 UTC)   | LATERAL JOIN 36h window + `finalizar_recorrido` closes `WHERE activo=true` without date filter  |
| 4   | Error 42702 — ambiguous `id_asignacion` column in RPC | Collision between `RETURNS TABLE(id_asignacion)` and inner LATERAL JOIN column                 | Alias inner table as `er2`, qualified references with prefix                                    |
| 5   | Active state persisted when switching students        | `cargarEstadoRecorrido()` async arrived late, UI showed previous child's state                 | Synchronous reset of all states before async call                                               |
| 6   | Incorrect stop order — farthest first                 | `calcularRutaOptimizada()` reorders array but doesn't update `orden` field in DB               | Sort by Haversine distance from current driver position on each GPS update                      |
| 7   | Orphan sessions `activo=true` from previous days      | `iniciar_recorrido` didn't clean up previous sessions before creating today's                  | Close `WHERE activo=true AND fecha != CURRENT_DATE` before UPSERT                               |

---

## 9.5 Error Handling Flow

```mermaid
flowchart TD
    A[calcularETAsRuta] --> B{Google Directions <br>available}
    B --> |Yes - legs OK| C[Accumulated ETAs per leg <br>duration]
    B --> |No or Error| D[Haversine fallback <br>cumulative per stop]
    C --> E[Cache Map 1 min and <br>50m threshold]
    D --> E
    E --> F[UPDATE estados_recorrido <br>eta_paradas JSON]
    G[Parent queries state] --> H[RPC SECURITY DEFINER]
    H --> I{state.active}
    I --> |false or null| J[UI: Route not started]
    I --> |true| K{eta_paradas null}
    K --> |yes| L[UI: Calculating ETAs...]
    K --> |no| M[Show driver's ETAs]
    N[Realtime WebSocket] --> O{Connection active}
    O --> |Yes| P[New location <br>in under 1s]
    O --> |Lost| Q[Polling fallback every 10s]
```

---

## 10. Implemented Security

<!-- source: supabase/migrations/*rls*.sql, supabase/functions/, lib/services/admin.service.ts -->

### Row Level Security (RLS)

All tables have RLS enabled. Examples of implemented policies:

| Table                        | Policy                                                                                    | Benefited role |
| ---------------------------- | ----------------------------------------------------------------------------------------- | -------------- |
| `profiles`                   | Each user sees only their own profile                                                     | All            |
| `asignaciones_ruta`          | Drivers see only their own assignments                                                    | Driver         |
| `asignaciones_ruta`          | Admins see all                                                                            | Admin          |
| `ubicaciones_bus`            | Only the assignment's driver can insert                                                   | Driver         |
| `asistencias`                | Parents manage attendance for their children                                              | Parent         |
| `estudiantes`                | Parents see only their own children                                                       | Parent         |
| `estados_recorrido`          | Parents access ONLY via RPC SECURITY DEFINER — direct PostgREST returns null due to RLS  | Parent         |
| `ubicaciones_bus (Realtime)` | Parents subscribed via WebSocket — RLS validates id_padre = auth.uid() on each INSERT    | Parent         |

### RPCs with SECURITY DEFINER (controlled RLS bypass)

Used when a role needs to read another role's data securely:

| RPC                                    | Purpose                                               | Internal verification                                        |
| -------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------ |
| `get_mis_estudiantes_con_ruta`         | Parent gets their children with route/stop            | `id_padre = auth.uid()`                                      |
| `get_nombre_chofer_de_ruta`            | Parent gets driver name                               | authenticated                                                |
| `get_polyline_asignacion`              | Parent gets route polyline                            | child on that route                                          |
| `get_ultima_ubicacion_bus`             | Parent gets bus position                              | authenticated                                                |
| `guardar_ubicacion_chofer`             | Driver saves GPS                                      | `auth.uid()` = id_chofer                                     |
| `entrada_geocerca` / `salida_geocerca` | Automatic geofences                                   | id_chofer validated                                          |
| `get_estado_recorrido_por_ruta`        | Parent gets active state + `eta_paradas` without direct table access | LATERAL JOIN validates child belongs to that route |
| `get_push_tokens_padres_ruta`          | Gets push tokens of parents for an assignment         | Only callable from Edge Function `send-push-notification`   |

### Edge Functions (sensitive operations)

| Function                 | Protection                         | Operation                                        |
| ------------------------ | ---------------------------------- | ------------------------------------------------ |
| `crear-usuario`          | Verifies `service_role` internally | Creates auth user + profile in a single transaction |
| `eliminar-usuario`       | Only admins can invoke             | Deletes auth user + cascade in tables            |
| `send-push-notification` | JWT required                       | Sends push via Expo                              |
| `notificar-asistencia`   | JWT required                       | Notifies parent                                  |
| `broadcast-anuncio`      | JWT required                       | Mass announcement to parents                     |

**Known limitation**: The `service_role_key` is not in the client — only in Edge Functions (Deno env vars). The client only uses `ANON_KEY`.

---

## 9.6 Geofence State Machine — Driver Screen

<!-- source: app/driver/index.tsx -->

The driver screen (`app/driver/index.tsx`) implements an explicit state machine with 5 mutually exclusive states in the **floating bottom panel**. The map occupies 100% of the background (`StyleSheet.absoluteFillObject`), with the header and panel floating above using the same glass effect as `BottomNavigation`.

**Layout layers:**

| Layer | Component           | Description                                                       |
| ----- | ------------------- | ----------------------------------------------------------------- |
| 0     | `RouteMap`          | Fullscreen map, absolute background                               |
| 1     | `DashboardHeader`   | Gradient header, measured with `onLayout`                         |
| 2     | Floating pills      | PICKED UP + FINAL ETA, position `top: headerHeight + 8`           |
| 3     | GPS dot             | Green "GPS active" indicator, top right                           |
| 4     | Bottom card (glass) | `LinearGradient` matching `BottomNavigation`, `left:30, right:30` |
| 5     | `BottomNavigation`  | Floating, always visible above card                               |

**State machine (bottom panel):**

```mermaid
stateDiagram-v2
    [*] --> AppOpened

    AppOpened --> NoTrips : No assigned route
    AppOpened --> PreTrip : Route assigned

    PreTrip --> OnRoute : Start trip

    state OnRoute {
        [*] --> Navigation
    }

    OnRoute --> InGeofence : Radius < 150m <br> to stop <br>(Auto-Detection)

    state InGeofence {
        [*] --> WaitingAction
        WaitingAction --> None
        WaitingAction --> AbsenceMarked
    }
    AbsenceMarked --> DBRecord : Absent
    None --> DBRecord : Present
    DBRecord --> OnRoute : Next Stop
    DBRecord --> ToSchool : Last stop reached

    ToSchool --> Completed : Radius < 50m <br> to school <br>(Auto-Completion)
    Completed --> [*]
```

**State descriptions:**

| State        | Condition                                               | Panel content                                               |
| ------------ | ------------------------------------------------------- | ----------------------------------------------------------- |
| `NoTrips`    | `recorridos.length === 0`                               | Bus icon + "No trips today"                                 |
| `PreTrip`    | `!routeActive`                                          | Route name, schedule, `X students` badge, Start button      |
| `OnRoute`    | `routeActive && !estaEnGeocerca && nextStudent`         | MapPin + next student name + address + ETA                  |
| `InGeofence` | `routeActive && dentroDeZona && estudianteGeocerca`     | "Arriving at:" + name + ETA + MARK ABSENT button            |
| `ToSchool`   | `routeActive && !nextStudent && !estaEnGeocerca`        | Bus + "Heading to school" + final ETA                       |
| `Completed`  | `rutaCompletada === true`                               | ✅ + "Route Complete!" + arrival time                       |

**Auto-completion at school:**

On each GPS tick, if `onRouteToSchool && distance(bus, school) ≤ 50m`:

1. Push to parents: "🏫 Arrived at school at {time}"
2. `finalizarRecorrido(idAsignacion)`
3. `setRouteActive(false)` → `setRutaCompletada(true)`

**Map camera (RouteMap):**

- Zoom: 16 (more visual context than 17)
- Pitch: 30° (moderate 3D perspective)
- Auto-follow: only if user hasn't interacted in the last 8 seconds
- Animation throttle: skipped if change < 5m AND < 5° bearing
- Marker bearing: EMA(0.3) smoothed, frozen when bus is stopped

---

## 11. Current vs Planned Status

<!-- source: git log --oneline (214 commits), analysis of implemented files, Diego backlog 2026-02-22 -->

| Module                    | Completed features                                                                                                                                                                     | In development                                                                                                    | Pending (backlog)                                                                                                     | %        |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | -------- |
| **0. Database**           | 13 tables, 24 RPCs, 34 migrations, RLS on all                                                                                                                                          | —                                                                                                                 | Storage (avatars), tables for trip history                                                                            | **95%**  |
| **1. Authentication**     | Login, AuthContext, AuthGuard, session persistence, push token registration, logout                                                                                                    | —                                                                                                                 | —                                                                                                                     | **100%** |
| **2. Admin — Users**      | CRUD drivers, CRUD parents, CRUD students, assignments, Edge Functions create/delete, React Query cache, bus counter, quick action Reports                                             | —                                                                                                                 | Edit existing user, **bulk CSV/JSON import** (drivers, parents, students) — see section 13.3                          | **90%**  |
| **3. Admin — Routes**     | CRUD routes, CRUD stops on map, CRUD buses, Google Directions optimization, polyline, school configuration                                                                              | —                                                                                                                 | **Edge cases: 2 students at same stop, very close stops** (< 50m), trip history with **PDF export** — see section 13.2 | **100%** |
| **4. Driver Dashboard**   | GPS Tracking V3, fullscreen glass UI, state machine (6 states), auto-completion at school, 150m location-driven geofences, Google Directions ETAs, student list, push notifications    | —                                                                                                                 | **Chat with parent** — see section 13.1, **notification if bus deviates from route**, handling 2 students at same stop | **95%**  |
| **5. Parent Dashboard**   | Realtime WebSocket tracking, Google Directions ETAs + Haversine fallback, timeline, multi-child, mark absent, push notifications                                                       | **Restriction: parent cannot mark present once trip started** (backend validation pending)                        | **Chat with driver** — see section 13.1, bus deviation notification                                                   | **90%**  |
| **6. Profiles**           | View profile (admin, driver, parent), logout                                                                                                                                           | Edit profile photo                                                                                                | Change password                                                                                                       | **90%**  |
| **7. UX Features**        | Location-driven geofences (150m), dynamic ETAs, Ecuador timezone, haptic feedback, broadcast announcements, driver glass UI panels                                                     | Announcements UI, **custom AlertBox** (replace native RN Alert)                                                   | **Dark mode**, **trip history + exportable PDF reports**, general UI/UX improvements, CSV/JSON import                 | **75%**  |

### Repository metrics

| Metric                     | Value                                           |
| -------------------------- | ----------------------------------------------- |
| Total commits              | 214                                             |
| Implemented screens        | 24 (admin: 16, driver: 3, parent: 3, common: 2) |
| Feature components         | 27                                              |
| Shared components          | 19                                              |
| TypeScript services        | 18                                              |
| Edge Functions             | 5                                               |
| PostgreSQL RPCs            | 24                                              |
| SQL migrations             | 34                                              |
| DB tables                  | 13                                              |
| `any` usage in TypeScript  | 0 (strict policy)                               |

---

## 12. Technical Questions

### Category 1: Architectural Decisions

- **Why Supabase and not Firebase?**
  Supabase uses relational PostgreSQL with native RLS, ideal for a system with multiple roles and complex relationships (parent → student → stop → route → driver). Firebase Firestore is NoSQL and would require data duplication for efficient queries. Additionally, Supabase allows RPCs with SECURITY DEFINER that solve the cross-role access problem without exposing sensitive data. Evidence: `supabase/migrations/` with 34 relational migrations.
- **Why Expo Router and not React Navigation?**
  Expo Router is file-based (similar to Next.js), which reduces navigation boilerplate and allows the folder structure to directly reflect the route hierarchy by role (`app/admin/`, `app/driver/`, `app/parent/`). AuthGuard is implemented in a single place (`app/_layout.tsx`). Evidence: `components/AuthGuard.tsx:34-39`.
- **How do you manage global state without Redux?**
  Context API with a single `AuthContext` that provides session, user and profile. UI state (tracking, stops, location) is managed locally in each screen with `useState`/`useMemo`/`useEffect`. Redux would be over-engineering for the project's scale. Evidence: `contexts/AuthContext.tsx`.

### Category 2: Security

- **How do you prevent a parent from seeing other parents' data?**
  Combination of two layers: (1) RLS in PostgreSQL with `WHERE id_padre = auth.uid()` policies that operate on the server — even if the client sends an incorrect query, the DB filters it. (2) RPCs with SECURITY DEFINER that internally verify that `auth.uid()` has a relationship with the requested data before returning it. Evidence: `supabase/migrations/20260213_rls_padres_ver_paradas.sql`, `get_mis_estudiantes_con_ruta`.
- **Why do you use Edge Functions to create users?**
  Creating a user in Supabase Auth requires the `service_role_key` which has superuser permissions. Exposing this key on the client would be a critical vulnerability. Edge Functions (Deno) store it in server-side environment variables and only execute the operation after verifying the requester is an admin. Evidence: `supabase/functions/crear-usuario/`, `lib/services/admin.service.ts`.

### Category 3: Technical Functionality

- **How does real-time tracking work?**
  **Driver (publishing):** When GPS permissions are granted, `getCurrentPositionAsync()` is called immediately to show the bus marker before starting the trip. When the trip starts, a single `watchPositionAsync(accuracy: BestForNavigation, timeInterval: 3s, distanceInterval: 5m)` subscription is activated that persists throughout the journey without restarts. Each GPS tick passes through a **7-step pipeline**: (A) accuracy filter `accuracy > 50m` → discard; (B) anti-teleportation — implied speed `> 150 km/h` → discard; (C) hybrid movement criterion `distance > 2m OR speed > 3 km/h`; (D) state `active / slow / stopped` by consecutive update counter; (E) bearing smoothed with EMA(0.3) calculated from consecutive positions — frozen when stopped to avoid snapping to 0°; (F) setState throttle — skips render if `distance < 2m AND bearingDiff < 3°`; (G) publishes `setUbicacionActual({lat, lon, bearing, speed})` and writes to DB based on threshold by state (`active` → every 15m, `slow` → every 25m, `stopped` → never). In parallel, `calcularETAsRuta()` makes a single call to Google Directions API with all waypoints and publishes the result as JSONB in `estados_recorrido.eta_paradas`. **Parent (receiving):** Subscribes via WebSocket with `suscribirseAUbicaciones(idAsignacion, callback)` — each INSERT in `ubicaciones_bus` arrives in under 1 second and updates the map marker. For ETAs, polls every 10 seconds calling RPC `get_estado_recorrido_por_ruta(idRuta)` (SECURITY DEFINER, bypasses RLS). Evidence: `lib/hooks/useGPSTracking.ts`, `lib/services/ubicaciones.service.ts:102-138`, `lib/services/geocercas.service.ts:295-371`.
- **How do you calculate the ETA and how accurate is it?**
  The system uses Google Directions API through `calcularETAsRuta()` (`lib/services/geocercas.service.ts:295-371`). A **single call** `getRouteForWaypoints([bus, stop1, stop2, ..., school])` is made, returning legs with accumulated duration in seconds. ETAs are consistent with each other — the ETA to school includes the time for all previous stops. The result is persisted in `estados_recorrido.eta_paradas` as JSONB `{"uuid_stop": minutes, "school": minutes}` and the parent reads it via RPC `get_estado_recorrido_por_ruta` (SECURITY DEFINER, bypasses RLS). If Google Directions fails, the system uses Haversine x 1.4 as a cumulative fallback. A Map cache with 1-min TTL and 50m threshold avoids redundant requests.
- **How did you implement the geofence system?**
  **Location-driven approach** (`lib/hooks/useGeofencing.ts`): on each GPS update, the hook finds the closest pending student without querying the DB. If the distance ≤ 150m (radius configured in `app/driver/index.tsx`), the geofence panel activates. Full flow:
  1. On trip start: `inicializarEstadosGeocercas()` creates `pendiente` records in `estados_geocercas_recorrido` for each student.
  2. Each GPS tick: filters students `state != absent && state != completed`, sorts by Haversine distance, selects the closest.
  3. **On entry** (dist ≤ 150m, first time): RPC `entrada_geocerca` → state `en_zona` + push to parent "The bus is nearby".
  4. **On exit** (dist > 150m): RPC `salida_geocerca` → state `completed` + automatic `presente` attendance.
  5. **Mark absent manually**: driver taps button in panel → `marcarAusente()` + `marcarEstudianteCompletado(..., 'ausente')` + push to parent.
  6. **Anti-duplicate refs**: `estudianteEnZonaRef` prevents double-entry registration; `estudiantesProcesadosRef` (Set) prevents re-entering the same geofence.
  Evidence: `lib/hooks/useGeofencing.ts`, `lib/services/geocercas.service.ts`, `supabase/migrations/20260215_rpc_geocercas.sql`.

### Category 4: Honest Limitations

- **What limitations does the system currently have?**
  1. **Parent-driver chat**: Not implemented — the BottomNavigation tab is a placeholder. Neither backend nor frontend exist yet (see section 13.1).
  2. **Attendance restriction**: A parent can mark their child as present even after the route has started — the blocking logic by trip state is pending backend implementation.
  3. **Route deviation**: No detection or notification when the bus strays significantly from the planned route.
  4. **Stop edge cases**: Two students at the same stop or very close stops (< 50m) can produce unexpected behavior in the geofence machine — no special logic for this case.
  5. **History and reports**: No trip history screen or PDF report export (see section 13.2).
  6. **Bulk import**: No data upload via CSV or JSON — each user must be created manually from the admin panel (see section 13.3).
  7. **Dark mode**: Only a light theme exists. Dark mode not implemented.
  8. **Custom AlertBox**: The native React Native `Alert` is used, without a custom UI matching the system design.
  9. **Offline**: No offline mode — requires constant connectivity for both driver and parent.
  10. **Tests**: No automated unit tests — all validations are manual on a physical device.
- **What would you do differently if you started over?**
  I would implement unit tests with Jest from the start, especially for critical functions like `calcularETAsRuta()`, `estaDentroDeGeocerca()` and PostgreSQL RPCs. I would also design the `estados_recorrido` schema with an explicit timezone (TIMESTAMPTZ vs DATE) from the beginning to avoid the UTC midnight bug that required a corrective migration. Note: Supabase Realtime and React Query are already implemented in the current version. Evidence: `lib/services/ubicaciones.service.ts:102-138`, `app/_layout.tsx:13-19`.

### Category 5: Development Process

- **How did you validate that the system works?**
  Manual testing on a physical Android device with eas build. The GPS system requires a real location — validated in the field with the bus in motion. RLS policies were verified with the Supabase Studio client by attempting cross-role queries.
- **What methodology did you follow?**
  Individual iterative development with AI tool integration (Claude Code + MCP Supabase/Notion/GitHub). Task management in Notion with 7 modules and 3 states (Not started → In progress → Done). Git with semantic commits (gitmoji). 218 commits distributed over ~4 weeks of active development.

---

## 13. Features in Development

### 13.1 Parent–Driver Chat

<!-- source: components/BottomNavigation.tsx (middleTab placeholder), section 11 backlog -->

The system includes a direct messaging module between parent and driver, accessible from the center tab (`middleTab`) of the `BottomNavigation`. The feature facilitates real-time communication during an active trip without leaving the app.

**Planned design:**

| Feature             | Detail                                                                            |
| ------------------- | --------------------------------------------------------------------------------- |
| Channel             | 1:1 text messages per active trip (id_asignacion)                                 |
| Actors              | Parent ↔ Driver                                                                   |
| Persistence         | `mensajes_chat` table (`id_asignacion`, `id_emisor`, `contenido`, `leido`, `created_at`) |
| Real-time           | Supabase Realtime subscription (INSERT on `mensajes_chat`)                        |
| Security (RLS)      | Each actor sees only messages from their own active assignments                   |
| Notifications       | Push via Edge Function `send-push-notification` when a new message is received   |

**Planned flow:**

```mermaid
sequenceDiagram
    actor P as Parent
    participant DB as mensajes_chat
    participant RT as Supabase Realtime
    actor C as Driver

    P->>DB: INSERT message (id_asignacion, content)
    DB-->>RT: INSERT event broadcast
    RT-->>C: New message received (< 1 s)
    C->>DB: INSERT reply
    RT-->>P: Reply in real time (< 1 s)
```

**Current status:** The `BottomNavigation` exposes the `middleTab` as a navigation placeholder. The `mensajes_chat` table, its RLS policies, and associated RPCs are pending implementation. `ChatPanel` (see section 6) will be integrated into `features/driver/` and `features/parent/`.

---

### 13.2 Attendance Report — PDF Export

<!-- source: app/admin/index.tsx (quick action "Reportes"), section 11 backlog -->

The administrator will be able to generate and export attendance reports in PDF format directly from the admin panel, with filters by date, route, and student.

**Planned design:**

| Parameter            | Detail                                                                  |
| -------------------- | ----------------------------------------------------------------------- |
| Access               | `app/admin/` → quick action "Reports" → `app/admin/reportes.tsx`        |
| Filters              | Date range, route, individual student                                   |
| Report content       | Student name, route, date, state (present/absent), driver               |
| PDF generation       | `expo-print` + HTML template → native PDF                               |
| Share / save         | `expo-sharing` to send or download the file                             |
| Required RPC         | `get_reporte_asistencias(desde, hasta, id_ruta?)` — SECURITY DEFINER    |

**Planned flow:**

```mermaid
sequenceDiagram
    actor A as Admin
    participant UI as app/admin/reportes.tsx
    participant RPC as get_reporte_asistencias
    participant PDF as expo-print

    A->>UI: Select filters (date, route)
    UI->>RPC: get_reporte_asistencias(from, to, id_ruta?)
    RPC-->>UI: [{student, date, state, driver}]
    UI->>PDF: printToFileAsync(htmlTemplate)
    PDF-->>A: PDF file generated
    A->>A: Share / Download
```

**Current status:** The "Reports" quick action is visible on the admin dashboard. The `app/admin/reportes.tsx` screen, the `get_reporte_asistencias` RPC, and the `expo-print` integration are pending implementation.

---

### 13.3 Bulk User Import — CSV

<!-- source: section 11 backlog admin-users -->

The administrator will be able to load multiple users (drivers, parents, students) via CSV files, eliminating the need for manual one-by-one registration.

**Required fields per entity:**

| Importable entity | Required CSV fields                                           |
| ----------------- | ------------------------------------------------------------- |
| Drivers           | `nombre`, `apellido`, `correo`, `licencia`                    |
| Parents           | `nombre`, `apellido`, `correo`, `domicilio`, `tipo_representante` |
| Students          | `nombre`, `apellido`, `correo_padre`, `id_parada`             |

**Planned flow:**

```mermaid
flowchart TD
    A[Admin selects CSV file] --> B[expo-document-picker]
    B --> C[Parse CSV on client]
    C --> D{Validate required fields}
    D --> |Errors found| E[Show invalid rows to admin]
    D --> |Validation OK| F[Edge Function crear-usuario<br>per valid row]
    F --> G[Supabase Auth + profiles table]
    G --> H[Final report: N created / M errors]
```

**Security considerations:**

- Bulk creation reuses the `crear-usuario` Edge Function to maintain the existing security flow (`service_role_key` server-side only, never in the client).
- Rate limiting will be implemented to prevent database overload during large imports.
- Duplicate emails return a controlled error without interrupting the import of remaining rows.

**Current status:** Pending implementation. The existing `crear-usuario` Edge Function is compatible with the planned flow; it only requires the upload screen, CSV parser, and per-row error handling.
