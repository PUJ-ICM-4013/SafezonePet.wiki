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
- 🩺 Perfil médico con información veterinaria.  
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

- **Casos de éxito:** Whistle GPS, Tractive, Finding Rover.  
- **Sustitutos:** microchips y collares tradicionales.  
- **Diferencial:** integración de rastreo, alertas y comunidad en una sola app.  

---

## 💰 Modelo de negocio  

- 💵 Suscripción mensual/anual.  
- 📢 Publicidad dentro de la app.  
- 🎯 Venta del collar GPS.  
- 🎓 Capacitaciones para uso profesional.  

---

# 📐 Diagrama de Clases - SafeZonePet  

![Diagrama de Clases](https://cdn.imgchest.com/files/ff4f6c99bc3d.png)  

📋 **Resumen de clases:**  
- *Modelos:* PetModel, LocationModel, EmergencyModel, MediaModel, NotificationModel, ContactModel.  
- *Servicios:* AuthService, MapService, BLEService, SensorService, NotificationService, ExternalAPIService, MediaService.  
- *Controladores:* PetTrackingController, EmergencyController.  
- *Otros:* CrimeZoneModel.  

📑 [Descargar Diagrama de clases (PDF)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Diagrama%20de%20clases.pdf)  

---

# 🎭 Casos de Uso - SafeZonePet  

![Caso de Uso - Reportar Mascota Perdida](https://cdn.imgchest.com/files/648737cbb0fe.jpg)  

**Principales casos de uso:**  
- Registro y configuración de la mascota.  
- Rastreo GPS y zonas seguras.  
- Reporte de mascotas perdidas.  
- Interacción comunitaria y notificaciones.  

📑 [Descargar Casos de Uso (JPEG)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Casos%20de%20uso.jpeg)  

---

## 📱 Mockups  

[Figma - Ver Mockups](https://www.figma.com/design/mR1IXks0BEw3kMhukc62FI/Desarrollo-Movil--SafeZonePet?node-id=0-1&t=SAi9DdCVA20bcGn1-1)  

### Ejemplos  
<img src="https://cdn.imgchest.com/files/a5a986092787.png" width="250"> <img src="https://cdn.imgchest.com/files/1b153c0caa8b.png" width="250">  
<img src="https://cdn.imgchest.com/files/fb603aa06d4e.png" width="250"> <img src="https://cdn.imgchest.com/files/9a7043720ba1.png" width="250">  

---

# 🚀 Segunda Entrega – Implementación Técnica  

### 📋 Casos de Uso Implementados  
- 🔐 **Autenticación:** Login y registro con Firebase Auth (validación, errores, estados de carga).  
- 👤 **Gestión de Perfiles:** Creación de perfiles con foto y datos médicos.  
- 📍 **Rastreo GPS:** Ubicación en tiempo real, historial y zonas seguras.  
- 📢 **Reportes:** Sistema comunitario de mascotas perdidas con fotos y contacto.  
- 👨‍👩‍👧‍👦 **Grupos Familiares:** Rastreo colaborativo entre miembros.  

---

### 🏗️ Arquitectura  
**Capas principales:**  
- **Data Layer:** Repositorios (AuthRepository, LocationRepository).  
- **Domain Layer:** Modelos: `Pet`, `PetLocation`, `LocationHistory`.  
- **Presentation Layer:** ViewModels (AuthViewModel, MapViewModel).  

**Tecnologías principales:**  
- **Firebase Auth & Firestore**  
- **Google Maps SDK + Geofencing**  
- **Retrofit + Gson (API Directions)**  
- **Jetpack Compose + ViewModel + Navigation**  

---

### 🔧 Acceso a Hardware  
- 📷 **Cámara y galería:** integración con permisos adaptativos y preview.  
- 📡 **GPS:** uso de `FusedLocationProviderClient` para rastreo continuo.  
- 🌡️ **Sensores:** luz (modo oscuro automático) y acelerómetro (detección de movimiento).  

---

### 🗺️ Google Maps  
- Mapa interactivo con estilos claro/oscuro.  
- Zonas seguras circulares con geofencing.  
- Rutas con Directions API y visualización de distancia.  

---

### 🎨 Diseño del Sistema  
- **Paleta:** PetSafeGreen (#009624), Light/Dark Theme.  
- **Tipografía:** Montserrat (Regular, Medium, Bold).  
- **Estilo:** Minimalista, Material 3, íconos dinámicos.  

---

### 💻 Stack Tecnológico  
- **Firebase Suite:** Auth, Firestore, Storage.  
- **Android Jetpack:** Compose, Navigation, ViewModel, Lifecycle.  
- **Google Maps SDK y Directions API.**  
- **Coil:** carga de imágenes asíncrona.  

---

### ✅ Resultados  
- Pantallas conectadas y funcionales.  
- Login y registro con Firebase operativo.  
- Rastreo GPS y zonas seguras activas.  
- Reportes y perfiles almacenados en Firestore.  
- Diseño coherente con los mockups iniciales.  

---

## 📂 Entregables  

- 📦 [Proyecto completo (ZIP)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Proyecto1_ICM.zip)  
- 📑 [Presentación PDF](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Sustentaci%C3%B3n%20proyecto%20compumovil_compressed.pdf)  

---

## ✅ Conclusión  

**SafeZonePet** ofrece una solución integral que une tecnología, seguridad y comunidad para proteger lo más valioso: **nuestras mascotas 🐶🐾**.  
