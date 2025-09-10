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

SafeZonePet es una aplicación que combina dispositivos IoT y servicios de geolocalización en tiempo real para permitir a los dueños de mascotas monitorearlas de manera constante y confiable.  

**Funciones principales:**  
- 📍 Rastreo GPS en tiempo real.  
- 🚨 Alertas por movimientos inusuales o salida de zonas seguras.  
- 🩺 Perfil médico con información veterinaria y de emergencia.  
- 🤝 Red comunitaria para reportar mascotas perdidas.  
---

## 🎯 Segmento de clientes  

- 🐕 Propietarios de perros en entornos urbanos.  
- 👩‍🦱 Paseadores y cuidadores de mascotas.  
- 🏥 Veterinarias y clínicas como aliados estratégicos.  

---

## 🏆 Propuesta de valor  

- ✅ Tranquilidad y seguridad para los dueños de mascotas.  
- ✅ Herramienta preventiva frente a robos y extravíos.  
- ✅ Plataforma comunitaria de apoyo entre usuarios.  

---

## 🔧 Tecnologías  

**Lenguajes:**  
![C](https://img.shields.io/badge/C%20-%232370ED.svg?style=for-the-badge&logo=c&logoColor=white)  
![C++](https://img.shields.io/badge/C++%20-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)  
![Python](https://img.shields.io/badge/Python%20-%2314354C.svg?style=for-the-badge&logo=python&logoColor=white)  

**Infraestructura:**  
- ☁️ Firebase (autenticación, base de datos y notificaciones).  
- 📡 IoT: Collares GPS inteligentes.  
- 🗺️ APIs de mapas y geolocalización.  

---

## 📖 Historias de usuario  

1. 📝 Registro y configuración del perfil de la mascota.  
2. 📍 Visualización de la ubicación en tiempo real.  
3. 🚧 Definición de zonas seguras con alertas.   
5. 🔎 Reporte de mascotas perdidas dentro de la comunidad.  
6. 🔗 Compatibilidad con diferentes marcas de collares GPS.  

---

## 📊 Mercado y competencia  

- 📌 Casos de éxito: Whistle GPS, Tractive, Finding Rover.  
- 📌 Sustitutos: microchips y collares tradicionales.  
- 📌 Diferencial: integración de rastreo, alertas y comunidad en una única aplicación.  

---

## 💰 Modelo de negocio  

- 💵 Suscripción mensual o anual.  
- 📢 Publicidad dentro de la aplicación.  
- 🎯 Venta del dispositivo GPS (collar o tag).  
- 🎓 Capacitaciones para uso profesional.  

---
# 📐 Diagrama de Clases - SafeZonePet  

Este diagrama representa la estructura de clases principales del sistema, incluyendo modelos, servicios y controladores que permiten la gestión del rastreo, notificaciones y seguridad de las mascotas.  

---

## 🗂️ Diagrama General  

![Diagrama de Clases](https://cdn.imgchest.com/files/ff4f6c99bc3d.png)  

---

## 📋 Descripción de Clases  

### Modelos
- **PetModel**: Representa la información básica de la mascota (ID, nombre, chip, estado, ubicación).  
- **LocationModel**: Almacena coordenadas geográficas y datos asociados a ubicaciones.  
- **EmergencyModel**: Maneja la información en casos de emergencia (tipo, ubicación, contactos).  
- **MediaModel**: Permite almacenar evidencia multimedia (foto, video, timestamp).  
- **NotificationModel**: Registra notificaciones enviadas al usuario (mensaje, tipo, fecha).  
- **ContactModel**: Datos de contacto de emergencia (nombre, teléfono, correo).  

### Servicios
- **AuthService**: Gestión de inicio de sesión y autenticación de usuarios.  
- **MapService**: Obtención de ubicación y visualización en el mapa.  
- **BLEService**: Conexión con dispositivos Bluetooth.  
- **SensorService**: Gestión de sensores en los collares inteligentes.  
- **NotificationService**: Envío de notificaciones push a usuarios.  
- **ExternalAPIService**: Comunicación con APIs externas (mapas, zonas peligrosas).  
- **MediaService**: Captura y almacenamiento de evidencias multimedia.  

### Controladores
- **PetTrackingController**: Control del rastreo y estado de las mascotas.  
- **EmergencyController**: Gestión de emergencias y contactos de ayuda.  

### Otros
- **CrimeZoneModel**: Representa zonas peligrosas registradas en la aplicación.  

---

## 🔎 Relación entre Clases  
- Los modelos principales (mascotas, ubicación, emergencias) se relacionan con servicios de geolocalización y notificaciones.  
- Los controladores actúan como intermediarios entre los modelos y servicios para coordinar la lógica de negocio.  
- Se incluye integración con APIs externas y dispositivos IoT mediante servicios especializados.  

---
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

---

## 📱 Mockups de la aplicación  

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

## ✅ Conclusión  

SafeZonePet busca ofrecer una solución tecnológica integral que aporte seguridad y confianza a los dueños de mascotas, mediante el uso de geolocalización, IoT y una comunidad activa de apoyo.  