# 🐾 SafeZonePet  
Aplicación de seguridad y rastreo en tiempo real para mascotas.  

---

## 👥 Equipo de trabajo  

| Integrante | Foto | Descripción |
|------------|------|-------------|
| **Samuel Beltrán** | <img src="fotos/Foto_CV_Samuel .jpg" width="120"> | Estudiante de Ingeniería de Sistemas en la Pontificia Universidad Javeriana. |
| **Xiomara Herrera** | <img src="fotos/image.png" width="120"> | Ingeniera Industrial y estudiante de Ingeniería de Sistemas, con experiencia en Python y C++. |
| **Juan Felipe Parrales** | <img src="fotos/Juan Felipe Parrales.jpg" width="120"> | Estudiante de Ingeniería de Sistemas y Ciencia de Datos, con conocimientos en R, Python, SQL y PowerBI. |
| **Katherine Bravo** | <img src="fotos/Katherine Bravo.jpg" width="120"> | Estudiante de Ingeniería de Sistemas e Ingeniería de Sonido, con experiencia en C++, Java y HTML. |
| **Juan Pablo Espinosa** | <img src="fotos/Juan Pablo Espinosa .jpg" width="120"> | Estudiante de Ingeniería de Sistemas, con experiencia en backend, bases de datos y DevOps. |
| **David León** | <img src="https://cdn.imgchest.com/files/y8xcn5mg654.jpeg" width="120"> | Estudiante de Ingeniería de Sistemas y Ciencia de Datos, con conocimientos en múltiples lenguajes y aspiraciones en gerencia de proyectos. |

---

## ❗ Problema  

La pérdida y el robo de mascotas en áreas urbanas generan consecuencias emocionales y económicas significativas para las familias.  

---

## 💡 Solución  

**SafeZonePet** combina dispositivos IoT y servicios de geolocalización en tiempo real para que los dueños de mascotas puedan cuidarlas en todo momento.  

**Funciones principales:**  
- 📍 Rastreo GPS en tiempo real.  
- 🚨 Alertas por salida de zonas seguras.  
- 🩺 Perfil médico con información veterinaria y de emergencia.  
- 🤝 Comunidad para reportar mascotas perdidas.  

---

## 🎯 Segmento de clientes  

- 🐕 Propietarios de perros en ciudades.  
- 👩‍🦱 Paseadores y cuidadores de mascotas.  
- 🏥 Veterinarias y clínicas aliadas.  

---

## 🏆 Propuesta de valor  

- ✅ Seguridad y tranquilidad para los dueños.  
- ✅ Prevención frente a robos y extravíos.  
- ✅ Plataforma comunitaria de apoyo.  

---

## 🔧 Tecnologías  

**Infraestructura:**  
- ☁️ Firebase (autenticación, base de datos, notificaciones).  
- 📡 IoT: Collares GPS inteligentes.  
- 🗺️ APIs de mapas y geolocalización.  

---

## 📖 Historias de usuario  

1. 📝 Registrar y configurar la mascota.  
2. 📍 Visualizar ubicación en tiempo real.  
3. 🚧 Definir zonas seguras con alertas.  
4. 🔎 Reportar mascotas perdidas.  
5. 🔗 Integrar diferentes collares GPS.  

📑 [Descargar Historias de Usuario (PDF)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Historias%20de%20Usuario.pdf)  

---

## 📊 Mercado y competencia  

- 📌 **Casos de éxito:** Whistle GPS, Tractive, Finding Rover.  
- 📌 **Sustitutos:** microchips y collares tradicionales.  
- 📌 **Diferencial:** integración de rastreo, alertas y comunidad en una sola app.  

---

## 💰 Modelo de negocio  

- 💵 Suscripción mensual/anual.  
- 📢 Publicidad dentro de la app.  
- 🎯 Venta del collar GPS.  
- 🎓 Capacitaciones para uso profesional.  

---

# 📐 Diagrama de Clases - SafeZonePet  

Este diagrama muestra la estructura de clases principales del sistema:  

![Diagrama de Clases](https://cdn.imgchest.com/files/ff4f6c99bc3d.png)  

📋 **Resumen de clases**:  
- *Modelos*: PetModel, LocationModel, EmergencyModel, MediaModel, NotificationModel, ContactModel.  
- *Servicios*: AuthService, MapService, BLEService, SensorService, NotificationService, ExternalAPIService, MediaService.  
- *Controladores*: PetTrackingController, EmergencyController.  
- *Otros*: CrimeZoneModel.  

---
📑 [Descargar Diagrama de clases](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Diagrama%20de%20clases.pdf)  

# 🎭 Casos de Uso - SafeZonePet  

Los siguientes diagramas representan los principales casos de uso identificados en la aplicación **SafeZonePet**, incluyendo actores, interacciones con sistemas externos y servicios.  

---

## 👤 Caso de Uso: Reportar Mascota Perdida  

![Caso de Uso - Reportar Mascota Perdida](https://cdn.imgchest.com/files/648737cbb0fe.jpg)  

---

## 🐕 Casos de Uso: Dueño de Mascota  

Incluye registro, rastreo GPS, integración con collares inteligentes y definición de zonas seguras.  

---

## 🌍 Casos de Uso Integrados  

Interacciones conjuntas entre dueños, comunidad, collares GPS y sistema de notificaciones.  

---

## 📋 Resumen  

- **Dueño de Mascota:**  
  - Registro y configuración de la mascota.  
  - Rastreo GPS en tiempo real.  
  - Integración con collares GPS.  
  - Zonas seguras con alertas.  

- **Miembro de la Comunidad:**  
  - Reporte de mascotas perdidas o avistamientos.  

- **Servicios y sistemas externos:**  
  - Collar GPS (proporciona posiciones y eventos).  
  - Servicio de notificaciones push (envío de alertas).  

📑 [Descargar Casos de uso](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Casos%20de%20uso.jpeg)

## 📱 Mockups de la aplicación  


Puedes ver todos los mockups en **Figma** aquí 👉 [🔗 Ver en Figma](https://www.figma.com/design/mR1IXks0BEw3kMhukc62FI/Desarrollo-Movil--SafeZonePet?node-id=0-1&t=SAi9DdCVA20bcGn1-1)  


### 🔐 Inicio de sesión y registro  
<img src="https://cdn.imgchest.com/files/a5a986092787.png" width="250"> <img src="https://cdn.imgchest.com/files/1b153c0caa8b.png" width="250">  

### 🐶 Perfil de mascota  
<img src="https://cdn.imgchest.com/files/fb603aa06d4e.png" width="250"> <img src="https://cdn.imgchest.com/files/4f37b9b40a47.png" width="250">  

### 🗺️ Mapa y geolocalización  
<img src="https://cdn.imgchest.com/files/9a7043720ba1.png" width="250">  

### ⚙️ Configuración y notificaciones  
<img src="https://cdn.imgchest.com/files/9a7043720ba1.png" width="250">  

### 👥 Grupos y comunidad  
<img src="https://cdn.imgchest.com/files/ce7369fc9571.png" width="250"> <img src="https://cdn.imgchest.com/files/10206cde0c34.png" width="250">  

### 📡 Conexión con el dispositivo  
<img src="https://cdn.imgchest.com/files/00f9c496e6e7.png" width="250">  

### 🥹 Caso de perdida  
<img src="https://cdn.imgchest.com/files/46de2b9d551d.png" width="250">  

---

# 📂 Entregables  

- 📌 [📦 Proyecto completo (ZIP)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Proyecto1_ICM.zip)  
- 📌 [📑 Presentación PDF](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Sustentaci%C3%B3n%20proyecto%20compumovil_compressed.pdf)  

---
🚀 Segunda Entrega - Implementación Técnica
📋 Casos de Uso Implementados
🔐 Autenticación
Login y registro con Firebase Auth, validación de email y contraseña (mínimo 6 caracteres), manejo de estados de carga y errores mediante AuthViewModel.
👤 Gestión de Perfiles
Creación de perfiles de mascotas con fotos y datos veterinarios, integración con cámara y galería, sistema de permisos adaptativos.
📍 Rastreo GPS
Ubicación en tiempo real con Google Maps, historial de ubicaciones con timestamps, zonas seguras configurables, notificaciones automáticas.
📢 Reportes de Mascotas Perdidas
Sistema comunitario para reportar mascotas extraviadas, carga de fotos, información de contacto, visualización de reportes activos.
👨‍👩‍👧‍👦 Grupos Familiares
Colaboración y rastreo compartido entre miembros, creación y gestión de grupos, agregar/eliminar miembros.

🏗️ Arquitectura del Sistema
📦 Repositorios (Data Layer)
AuthRepository

signIn(email, password): Autenticación de usuarios
signUp(email, password): Registro de nuevos usuarios
signOut(): Cierre de sesión

LocationRepository

saveLocation(location): Guardar ubicación en Firestore
getLocationHistory(petId, limit): Obtener historial
isInSafeZone(petLocation, centerLocation, radius): Verificar zona segura

GeofenceHelper

addGeofence(geofenceData, onSuccess, onFailure): Crear geofence
removeGeofence(petName, onSuccess, onFailure): Eliminar geofence

🎯 ViewModels (Presentation Layer)
AuthViewModel

login(email, password, onSuccess): Manejo de login
signup(email, password, onSuccess): Manejo de registro
Estados: loading, error

📊 Modelos de Datos Principales

Pet: Información básica (nombre, imagen)
PetLocation: Ubicación con estado de zona segura
LocationHistory: Historial detallado con timestamps
GeofenceData: Configuración de zonas seguras
RouteInfo: Información de rutas (distancia, duración, polyline)


🔧 Acceso a Hardware
📷 Cámara

Implementación con ActivityResultContracts.TakePicture()
Sistema de permisos con diálogos explicativos
URI temporal mediante FileProvider
Preview con biblioteca Coil

🖼️ Galería

Implementación con ActivityResultContracts.GetContent()
Permisos adaptativos: READ_MEDIA_IMAGES (Android 13+) o READ_EXTERNAL_STORAGE
Selección de imágenes con preview inmediato

💾 Almacenamiento

FileProvider configurado para URIs temporales
Firebase Firestore para persistencia en la nube
Colecciones: location_history, pets, users, groups

🔐 Sistema de Permisos

PermissionHandler: Clase manejadora de permisos
PermissionType: Enum (CAMERA, READ_MEDIA_IMAGES, READ_EXTERNAL_STORAGE)
Diálogos: Rationale y PermanentlyDenied con redirección a Settings


🌡️ Sensores Implementados
1. 📡 Sensor de Ubicación GPS
Archivos: MapSensor.kt, LocationRepository.kt
Características:

Seguimiento en tiempo real con Google Maps
Historial de ubicaciones con timestamps
Detección automática de zonas seguras/inseguras
Cálculo de distancia con Location.distanceBetween()
Persistencia en Firebase Firestore

Permisos: ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION
2. 🏃 Acelerómetro
Archivos: AccelerometerSensor.kt, SensorAccelerometer.kt
Características:

Detecta movimiento del dispositivo en 3 ejes (x, y, z)
Umbral de detección: magnitud > 11
Actualización continua mediante StateFlow
Útil para detectar actividad de la mascota

Algoritmo: Calcula √(x² + y² + z²) y compara con umbral
3. 💡 Sensor de Luz Ambiental
Archivo: MapSensor.kt - función rememberLightSensor()
Características:

Detecta niveles de iluminación (Lux)
Cambia automáticamente tema del mapa (claro/oscuro)
Umbral: < 20 lux = modo oscuro
Estilos JSON personalizados: map_style_light.json y map_style_dark.json

Aplicación: Mejora experiencia visual según condiciones de luz

🗺️ Integración con Google Maps
Características Principales
Mapa Interactivo

Tipos: Normal, Satélite, Terreno
Marcadores circulares personalizados con bordes de color según estado
Zonas seguras con círculos semitransparentes
Estilos JSON para modo claro/oscuro

Geofencing Inteligente

Zonas configurables (default: 500m)
Notificaciones automáticas al entrar/salir
GeofenceBroadcastReceiver para eventos en segundo plano

Ubicación en Tiempo Real

Marcador especial para posición del usuario
Botón "Mi ubicación" para centrar mapa
Actualización continua con FusedLocationProviderClient

Búsqueda Avanzada

Barra de búsqueda con filtrado en tiempo real
Case-insensitive y búsqueda parcial
Animación de cámara al seleccionar mascota


🛣️ Sistema de Rutas con Google Directions API
Características

Cálculo de rutas entre usuario y mascota
Múltiples modos: walking, driving, bicycling, transit
Decodificación de polylines con PolyUtil
Visualización con color PetSafeGreen y grosor 10f
Información de distancia y duración en formato legible
Historial guardado en Firestore

DirectionsApiService
Endpoint: GET maps/api/directions/json
Parámetros:

origin: Coordenadas de inicio
destination: Coordenadas de destino
key: API Key de Google Maps
mode: Modo de transporte

Modelos: DirectionsResponse, Route, Leg, Distance, Duration, Step

🔐 Autenticación con Firebase
Registro de Usuarios
Validaciones:

Email válido con Patterns.EMAIL_ADDRESS
Contraseña mínima de 6 caracteres
Confirmación de contraseña coincidente
Foto de perfil opcional

Método: createUserWithEmailAndPassword
Inicio de Sesión
Validaciones:

Campos no vacíos
Longitud mínima de contraseña
Trimming de email

Método: signInWithEmailAndPassword
Seguridad

AuthRepository encapsula lógica de Firebase Auth
AuthViewModel gestiona estados reactivos
Uso de Coroutines con viewModelScope
Tokens JWT gestionados automáticamente


💻 Stack Tecnológico
Firebase Suite

Authentication: Gestión de usuarios
Firestore: Base de datos en tiempo real
BOM version: 33.7.0

Google Maps SDK

maps-compose: 4.3.3
play-services-maps: 19.0.0
play-services-location: 21.3.0
android-maps-utils: 3.8.2

Android Jetpack

Compose: UI declarativa con Material 3
Navigation: navigation-compose 2.8.5
ViewModel: Arquitectura MVVM
Lifecycle: 2.9.3

Networking

Retrofit: 2.11.0 para APIs REST
Gson: Serialización JSON

Imágenes

Coil: 2.6.0 para carga asíncrona
FileProvider: Compartir archivos seguros

Permisos

Accompanist Permissions: 0.36.0

Otros

WorkManager: 2.9.1 para tareas en segundo plano
Material Icons Extended: 1.7.8


🎨 Sistema de Diseño
Paleta de Colores
Principales:

PetSafeGreen (#009624)
PetSafeGreenDark (#00C853)
InputGreen (#E8F5E9)

Tema Oscuro: DarkBackground (#121212), DarkSurface (#212121)
Tema Claro: LightBackground (#FCFCFC), LightSurface (#FFFFFF)
Tipografía
Familia: Montserrat (Regular, Medium, Bold)
Estilos: displaySmall (36sp), headlineMedium (28sp), titleLarge (22sp), bodyLarge (16sp), labelLarge (14sp)

📊 Funcionalidades Adicionales
Notificaciones

Canal "Alertas de Zona Segura" con prioridad ALTA
Diferenciación visual (🟢 entrada / ⚠️ salida)
PendingIntent para abrir app

Historial de Ubicaciones

Lista con timestamps y estados visuales
Filtrado por mascota
Persistencia en Firestore

Sistema de Grupos

Crear grupos familiares
Agregar/eliminar miembros por email
Compartir acceso a ubicaciones

Comunidad

Reportar mascotas perdidas/encontradas
Carga de fotos y descripción
Información de contacto
Estados: Lost/Found


⚙️ Configuración
Android:

compileSdk: 36
targetSdk: 36
minSdk: 29
Kotlin: 2.0.21
Java: 11


✅ Conclusión
SafeZonePet ofrece una solución integral que une tecnología, seguridad y comunidad para proteger lo más valioso: nuestras mascotas 🐶🐾.