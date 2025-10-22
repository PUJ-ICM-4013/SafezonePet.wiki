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

---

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

# ⚙️ Entrega 2 – Implementación Base en Android Studio

En esta fase se desarrolló la **estructura funcional inicial** de la aplicación en **Android Studio**, usando **Kotlin** y **Material Design Components**.  

### 📂 Estructura del proyecto

SafeZonePet/
├── app/
│ ├── src/
│ │ └── main/
│ │ ├── java/com/example/safezonepet/
│ │ │ ├── MainActivity.kt
│ │ │ ├── LoginActivity.kt
│ │ │ ├── MapaActivity.kt
│ │ │ ├── PerfilMascotaActivity.kt
│ │ │ └── ReporteEmergenciaActivity.kt
│ │ └── res/
│ │ ├── layout/
│ │ │ ├── activity_main.xml
│ │ │ ├── activity_login.xml
│ │ │ ├── activity_mapa.xml
│ │ │ ├── activity_perfil_mascota.xml
│ │ │ └── activity_reporte_emergencia.xml
│ │ └── drawable/
│ │ └── (íconos e imágenes del diseño)
└── gradle/

markdown
Copiar código

### 🧠 Descripción general
- Se implementaron las pantallas base y la navegación mediante **Intents**.  
- Se integró **ViewBinding** para el manejo seguro de vistas.  
- Se configuró la estructura para futuras integraciones con **Firebase** y **Google Maps API**.  
- Se añadieron estilos globales basados en **Material Design 3 (MD3)**.  

### 🚀 Funcionalidades en desarrollo
- 🗺️ Integración con Google Maps API.  
- 🔔 Sistema de notificaciones locales.  
- 🐾 Registro de mascotas en base de datos local (Room).  
- 📸 Subida de fotos al perfil de mascota.  

---

# 📂 Entregables  

- 📌 [📦 Proyecto completo (ZIP)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Proyecto1_ICM.zip)  
- 📌 [📑 Presentación PDF](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Sustentaci%C3%B3n%20proyecto%20compumovil_compressed.pdf)  

---

## ✅ Conclusión  

SafeZonePet ofrece una solución integral que une tecnología, seguridad y comunidad para proteger lo más valioso: **nuestras mascotas 🐶🐾**
