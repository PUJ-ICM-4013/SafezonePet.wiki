# 🐾 SafeZonePet  
Aplicación móvil para la **seguridad y rastreo inteligente de mascotas en tiempo real**.  

---

## 👥 Equipo de trabajo  

| Integrante | Foto | Descripción |
|------------|------|-------------|
| **Samuel Beltrán** | <img src="fotos/Foto_CV_Samuel .jpg" width="120"> | Estudiante de Ingeniería de Sistemas en la Pontificia Universidad Javeriana. |
| **Xiomara Herrera** | <img src="fotos/image.png" width="120"> | Ingeniera Industrial y estudiante de Ingeniería de Sistemas, con experiencia en Python y C++. |
| **Juan Felipe Parrales** | <img src="fotos/Juan Felipe Parrales.jpg" width="120"> | Estudiante de Ingeniería de Sistemas y Ciencia de Datos, con conocimientos en R, Python, SQL y PowerBI. |
| **Katherine Bravo** | <img src="fotos/Katherine Bravo.jpg" width="120"> | Estudiante de Ingeniería de Sistemas e Ingeniería de Sonido, con experiencia en C++, Java y HTML. |
| **Juan Pablo Espinosa** | <img src="fotos/Juan Pablo Espinosa .jpg" width="120"> | Estudiante de Ingeniería de Sistemas, con experiencia en backend, bases de datos y DevOps. |
| **David León** | <img src="https://cdn.imgchest.com/files/y8xcn5mg654.jpeg" width="120"> | Estudiante de Ingeniería de Sistemas y Ciencia de Datos, con experiencia en múltiples lenguajes y aspiraciones en gerencia de proyectos. |

---

## ❗ Problema  
La pérdida o robo de mascotas genera consecuencias emocionales y económicas importantes para las familias urbanas.  

---

## 💡 Solución  
**SafeZonePet** combina **IoT, geolocalización y comunidad** para cuidar a las mascotas en todo momento.  

**Funciones principales:**  
- 📍 Rastreo GPS en tiempo real.  
- 🚨 Alertas por salida de zonas seguras.  
- 🩺 Perfil médico con información veterinaria.  
- 🤝 Comunidad para reportar mascotas perdidas.  

---

## 🎯 Segmento de clientes  
- 🐕 Propietarios de perros urbanos.  
- 👩‍🦱 Paseadores y cuidadores.  
- 🏥 Veterinarias y clínicas aliadas.  

---

## 🏆 Propuesta de valor  
- ✅ Seguridad y tranquilidad.  
- ✅ Prevención ante robos o extravíos.  
- ✅ Comunidad solidaria y colaborativa.  

---

## 🔧 Tecnologías  
**Infraestructura:**  
- ☁️ Firebase (Auth, Firestore, Cloud Messaging).  
- 📡 Collares GPS inteligentes (IoT).  
- 🗺️ APIs de Google Maps y Geofencing.  

---

# 🚀 Segunda Entrega – Implementación Técnica  

## 📋 Casos de Uso Implementados  
- 🔐 **Autenticación:** Login y registro con Firebase Auth, validación de email y contraseña.  
- 👤 **Gestión de perfiles:** Creación de mascotas con foto y datos médicos.  
- 📍 **Rastreo GPS:** Seguimiento en tiempo real, zonas seguras y notificaciones.  
- 📢 **Reportes comunitarios:** Mascotas perdidas o encontradas con fotos y ubicación.  
- 👨‍👩‍👧‍👦 **Grupos familiares:** Rastreo colaborativo y gestión de miembros.  

---

## 🏗️ Arquitectura del Sistema  

### 📦 **Repositorios (Data Layer)**
- `AuthRepository`: Registro, inicio y cierre de sesión.  
- `LocationRepository`: Guardado de ubicaciones, historial y zonas seguras.  
- `GeofenceHelper`: Creación y eliminación de geocercas dinámicas.  

### 🎯 **ViewModels (Presentation Layer)**
- `AuthViewModel`: Estados reactivos de login/registro (loading, error, success).  

### 📊 **Modelos Principales**
`Pet`, `PetLocation`, `LocationHistory`, `GeofenceData`, `RouteInfo`.  

---

## 🔧 Acceso a Hardware  
- 📷 **Cámara:** Captura con `TakePicture()` y `FileProvider`.  
- 🖼️ **Galería:** Selección con permisos adaptativos según Android.  
- 💾 **Almacenamiento:** Firestore + URIs seguras.  
- 🔐 **Permisos:** Sistema centralizado `PermissionHandler`.  

---

## 🌡️ Sensores Implementados  
1. **GPS:** Seguimiento y geofencing en tiempo real.  
2. **Acelerómetro:** Detección de movimiento (>11 m/s²).  
3. **Luz ambiental:** Cambio automático de tema del mapa (modo claro/oscuro).  

---

## 🗺️ Google Maps Integration  
- Mapa interactivo (normal, satélite, terreno).  
- Zonas seguras circulares con transparencia.  
- Geofencing inteligente con notificaciones push.  
- Búsqueda avanzada y cálculo de rutas con **Google Directions API**.  

---

## 💻 Stack Tecnológico  
**Firebase Suite** (Auth, Firestore, Messaging)  
**Google Maps SDK**, **Retrofit**, **Gson**, **Jetpack Compose**, **Navigation**, **ViewModel**, **WorkManager**, **Coil**, **Accompanist Permissions**.  

**Configuración Android:**  
- `compileSdk`: 36 | `minSdk`: 29 | `targetSdk`: 36  
- Kotlin 2.0.21 | Java 11  

---

## 🎨 Sistema de Diseño  
**Colores:** PetSafeGreen (#009624), PetSafeGreenDark (#00C853), InputGreen (#E8F5E9).  
**Tipografía:** Montserrat (Regular, Medium, Bold).  
**Temas:** Modo claro y oscuro dinámico por sensor de luz.  

---

## 📱 Mockups de la aplicación  
👉 [**Ver en Figma**](https://www.figma.com/design/mR1IXks0BEw3kMhukc62FI/Desarrollo-Movil--SafeZonePet?node-id=0-1&t=SAi9DdCVA20bcGn1-1)  

| | | |
|--|--|--|
| <img src="https://cdn.imgchest.com/files/a5a986092787.png" width="200"> | <img src="https://cdn.imgchest.com/files/9a7043720ba1.png" width="200"> | <img src="https://cdn.imgchest.com/files/ce7369fc9571.png" width="200"> |

---

## 📊 Documentación del Proyecto  
- 📑 [Historias de Usuario (PDF)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Historias%20de%20Usuario.pdf)  
- 🧩 [Diagrama de Clases (PDF)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Diagrama%20de%20clases.pdf)  
- 🎭 [Casos de Uso (JPEG)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Casos%20de%20uso.jpeg)  
- 💾 [Proyecto (ZIP)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Proyecto1_ICM.zip)  
- 🖥️ [Presentación PDF](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Sustentaci%C3%B3n%20proyecto%20compumovil_compressed.pdf)  

---

## ✅ Conclusión  
**SafeZonePet** integra sensores, mapas, autenticación y comunidad para ofrecer una **plataforma confiable y moderna** que protege lo más valioso:  

### ❤️ nuestras mascotas 🐶🐾  
