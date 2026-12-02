# 📱 Captura de Prospectos
### Captura móvil resiliente, sincronización *offline-first* y gestión centralizada de prospectos con arquitectura MVVM y microservicios

![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android%20Studio-Ladybug%20%2F%20Meerkat-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Room](https://img.shields.io/badge/Room%20%2F%20SQLite-Offline%20DB-009688?style=for-the-badge&logo=sqlite&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-REST%20API-00A8E8?style=for-the-badge)
![WorkManager](https://img.shields.io/badge/WorkManager-Background%20Sync-FF6F00?style=for-the-badge)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5%20%7C%20Java%2021-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Cloud%20DB-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS%20EC2-Amazon%20Linux%202023-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)

---

## 👥 Integrantes del equipo

| Integrante | Rol Principal | Responsabilidades Clave |
| :--- | :--- | :--- |
| **Scarleth Quinzacara** | Desarrollo Frontend / UI | Diseño de vistas con Jetpack Compose, manejo de estado en UI, flujo visual de prospectos y experiencia de usuario. |
| **Dylan** | Lógica de negocio / Base de datos | Arquitectura de datos, persistencia local con Room, sincronización con Retrofit/WorkManager, microservicio Spring Boot y base PostgreSQL en EC2. |

---

## 🧩 Explicación del caso planteado

### El problema
En terreno, los equipos comerciales y de captación suelen registrar información de prospectos en zonas con **cobertura móvil inestable, intermitente o nula**. Cuando una aplicación depende exclusivamente de una conexión de red inmediata para enviar formularios a un servidor central, ocurren problemas críticos:

* **Pérdida de datos en campo:** Si la red cae durante el envío, el registro puede fallar o perderse.
* **Bloqueo de la interfaz:** Las llamadas de red síncronas o mal gestionadas congelan la pantalla o frustran al usuario en movimiento.
* **Falta de trazabilidad del estado:** El usuario no sabe con certeza qué prospectos ya viajaron al servidor y cuáles siguen pendientes de envío.
* **Acoplamiento directo a la base de datos:** Conectar una app móvil directamente a una base de datos central expone credenciales y dificulta aplicar reglas de negocio o escalar el sistema.

### La necesidad que resuelve
Se requiere una solución móvil y de backend capaz de **capturar prospectos sin interrupciones con o sin internet**, conservarlos de forma segura en el dispositivo con estado `PENDIENTE`, sincronizarlos automáticamente o bajo demanda hacia un microservicio en la nube cuando haya conectividad, y reflejar su estado final como `SINCRONIZADO` en una base de datos relacional centralizada.

---

## 🚀 Solución propuesta y arquitectura

La solución combina una **aplicación Android nativa bajo arquitectura MVVM** con un **microservicio REST desarrollado en Spring Boot** desplegado en **AWS EC2**, respaldado por **PostgreSQL** (`capturaprospectos_db`).

* **Flujo *Offline-First*:** Todo prospecto registrado se persiste primero en la base local **Room (SQLite)** con estado `PENDIENTE`, garantizando disponibilidad inmediata sin conexión.
* **Sincronización asíncrona y en segundo plano:** Mediante **Coroutines**, **Retrofit** y **WorkManager**, la aplicación monitorea la red y envía los registros pendientes al microservicio en EC2 para actualizarlos a `SINCRONIZADO`.
* **Separación por capas:** La vista en **Jetpack Compose** observa el estado expuesto por el `ViewModel`, mientras `Repository` coordina las fuentes de datos local y remota sin mezclar responsabilidades.
* **Backend desacoplado en la nube:** El microservicio Spring Boot expone *endpoints* REST (en el puerto `8080`), aplica lógica de negocio y persiste en **PostgreSQL**, aislando la base de datos del cliente móvil.

### ✨ Funcionalidades principales

* 📝 **Registro ágil de prospectos:** Captura de datos de prospectos desde la interfaz móvil con retroalimentación inmediata al usuario.
* 📶 **Operación sin conexión (*Offline Mode*):** Almacenamiento local en Room (`PENDIENTE`) cuando no existe conexión a internet.
* 🔄 **Sincronización automática y manual:** Envío de registros pendientes hacia el backend vía Retrofit y tareas programadas con `WorkManager`.
* 🏷️ **Control de estados (`PENDIENTE` / `SINCRONIZADO`):** Visualización clara del estado de cada prospecto antes y después de sincronizar.
* ⚙️ **Asincronía fluida con Coroutines:** Operaciones de red y base de datos ejecutadas fuera del hilo principal para mantener la UI responsiva.
* ☁️ **Persistencia centralizada en AWS EC2 + PostgreSQL:** Almacenamiento remoto confiable y verificable en `capturaprospectos_db`.
* 🧪 **Pruebas unitarias y APK firmado:** Validación de lógica de negocio mediante pruebas unitarias y empaquetado firmado en variante `release` con *keystore*.

### 🖥️ Pantallas y componentes principales

| Pantalla / Módulo                                                                              | Función dentro de la app                                                                                                                                                    |
|:-----------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Guía / Presentación de la aplicación)**                                                      | Muestra una animación de bienvenida institucional al abrir la app seguida de un carrusel explicativo que introduce al usuario en el flujo de trabajo corporativo y offline. |
| **Inicio de sesion para el prospecto / Trabajador**                                            | Se requiere el gmail y contraseña para ingresar la app y asi asegurar la integridad de los cliente.                                                                         |
| **Registro de cuenta del Trabajador (`RegistroScreen`)**                                       | Permite a los nuevos captadores o trabajadores registrarse en el sistema ingresando sus datos personales, fecha de nacimiento y credenciales corporativas para habilitar su acceso a la plataforma. |
| **Menú Principal / Panel de Control (`MenuScreen`)**                                             | Panel central de navegación tras iniciar sesión que permite al trabajador acceder rápidamente a las opciones de nuevo formulario, lista de formularios, pendientes de sincronizar y guías externas. |
| **Registro / Captura de Prospecto**                                                            | Permite ingresar los datos del prospecto y disparar el guardado inicial a través del `ViewModel` y `Repository`.                                                            |
| **Listado / Pendientes (`PendientesScreen`)**                                                  | Muestra los prospectos registrados y permite distinguir fácilmente cuáles están `PENDIENTE` de envío y cuáles ya figuran `SINCRONIZADO`.                                    |
| **Motor de Sincronización (`NetworkMonitor`, `SyncScheduler`, `SincronizarProspectosWorker`)** | Detecta disponibilidad de red, programa reintentos/ejecuciones y coordina el envío por Retrofit hacia el microservicio.                                                     |
| **Capa de Red y Persistencia (`RetrofitService`, `ProspectoDao`, `ProspectoRepository`)**      | Abstrae las consultas HTTP/JSON al servidor (`http://<IP_EC2>:8080`) y las operaciones SQLite locales en Room.                                                              |

---

### 📸 Capturas de pantalla

| Vista / Escena | Vista Previa | Descripción |
| :--- | :---: | :--- |
| **Guía / Presentación (`SplashScreen` / `Onboarding`)** | ![Guía y Presentación](capturas/captura_onboarding.png) | Pantalla de carga institucional y carrusel explicativo inicial (*Onboarding*). |
| **Inicio de Sesión (`LoginScreen`)** | ![Inicio de Sesión](capturas/captura_login.png) | Autenticación del trabajador con correo corporativo y contraseña. |
| **Registro de Cuenta (`RegistroScreen`)** | ![Registro de Cuenta](capturas/captura_registro.png) | Creación de cuenta nueva para captadores y trabajadores. |
| **Menú Principal (`MenuScreen`)** | ![Menú Principal](capturas/captura_menu.png) | Panel de control central para navegar a formularios, listados y sincronización. |
| **Registro Prospectos** | ![Registro de Prospectos](capturas/captura1.png) | Formulario o vista inicial para capturar un nuevo prospecto en la app. |
| **Listado y Estados (`PENDIENTE` / `SINCRONIZADO`)** | ![Listado de Prospectos](capturas/captura2.png) | Visualización de prospectos locales y sincronizados en la interfaz. |
| **Sincronización** | ![Sincronización y Base de Datos](capturas/captura3.png) | Estado tras sincronizar con Spring Boot y persistencia en PostgreSQL. |
| **APK Firmado** | [📦 Descargar app-release.apk (Release)](https://github.com/Dylan2124/Captura-Digital-Movil-de-Prospectos-appsMoviles/blob/main/app-release.apk?raw=true) | Generación del paquete `.apk` firmado en variante `release`. |

---

### 🗺️ Diagramas de arquitectura

```mermaid
flowchart LR
    subgraph App["Android - MVVM"]
        UI["Jetpack Compose"] --> VM["ViewModel"]
        VM --> REPO["Repository"]
        REPO --> ROOM[("Room SQLite")]
        REPO --> RETRO["Retrofit"]
        WM["WorkManager"] --> REPO
    end

    subgraph Nube["AWS EC2 :8080"]
        API["Spring Boot"] --> PG[("PostgreSQL")]
    end

    RETRO <-->|"HTTP / JSON"| API
```
### 🔄 Flujo de navegación y sincronización paso a paso

1. **Inicio y listado de prospectos:** El usuario abre la app y visualiza los prospectos registrados junto con su estado (`PENDIENTE` o `SINCRONIZADO`).
2. **Registro de nuevo prospecto:** Al pulsar la opción de nuevo prospecto, se abre el formulario de captura y se validan los campos obligatorios antes de guardar.
3. **Persistencia local (*Offline-First*):** Si los datos son válidos, se guarda en **Room (SQLite)** con estado `PENDIENTE` y regresa al listado.
4. **Sincronización y confirmación:** Al presionar **Sincronizar ahora** (o automáticamente mediante **WorkManager** al haber red), los registros `PENDIENTE` se envían vía **Retrofit** al microservicio **Spring Boot** en EC2, se persisten en **PostgreSQL** y pasan a estado `SINCRONIZADO` en pantalla.

```mermaid
flowchart TD
    A["1. Listado de Prospectos"] -->|"Tap Nuevo"| B["2. Formulario de Registro"]
    B -->|"Tap Guardar"| C{"Datos validos?"}
    C -->|"No"| D["Mostrar alerta en formulario"]
    D --> B
    C -->|"Si"| E["3. Guardar en Room: PENDIENTE"]
    E --> A
    A -->|"Sincronizar ahora / Auto"| F{"Hay red y API OK?"}
    F -->|"No"| G["Mantener PENDIENTE y reintentar"]
    G --> A
    F -->|"Si"| H["4. Enviar a Spring Boot -> PostgreSQL"]
    H --> I["Actualizar estado: SINCRONIZADO"]
    I --> A
