<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🐾 SafeZonePet</h1>
<p>Aplicación de seguridad y rastreo en tiempo real para mascotas.</p>
<hr>
<h2>👥 Equipo de trabajo</h2>

Integrante | Foto | Descripción
-- | -- | --
Samuel Beltrán | <img src="fotos/Foto_CV_Samuel .jpg" width="120"> | Estudiante de Ingeniería de Sistemas en la Pontificia Universidad Javeriana.
Xiomara Herrera | <img src="fotos/image.png" width="120"> | Ingeniera Industrial y estudiante de Ingeniería de Sistemas, con experiencia en Python y C++.
Juan Felipe Parrales | <img src="fotos/Juan Felipe Parrales.jpg" width="120"> | Estudiante de Ingeniería de Sistemas y Ciencia de Datos, con conocimientos en R, Python, SQL y PowerBI.
Katherine Bravo | <img src="fotos/Katherine Bravo.jpg" width="120"> | Estudiante de Ingeniería de Sistemas e Ingeniería de Sonido, con experiencia en C++, Java y HTML.
Juan Pablo Espinosa | <img src="fotos/Juan Pablo Espinosa .jpg" width="120"> | Estudiante de Ingeniería de Sistemas, con experiencia en backend, bases de datos y DevOps.
David León | <img src="https://cdn.imgchest.com/files/y8xcn5mg654.jpeg" width="120"> | Estudiante de Ingeniería de Sistemas y Ciencia de Datos, con conocimientos en múltiples lenguajes y aspiraciones en gerencia de proyectos.


<hr>
<h2>❗ Problema</h2>
<p>La pérdida y el robo de mascotas en áreas urbanas generan consecuencias emocionales y económicas significativas para las familias.</p>
<hr>
<h2>💡 Solución</h2>
<p><strong>SafeZonePet</strong> combina dispositivos IoT y servicios de geolocalización en tiempo real para que los dueños de mascotas puedan cuidarlas en todo momento.</p>
<p><strong>Funciones principales:</strong></p>
<ul>
<li>📍 Rastreo GPS en tiempo real.</li>
<li>🚨 Alertas por salida de zonas seguras.</li>
<li>🩺 Perfil médico con información veterinaria y de emergencia.</li>
<li>🤝 Comunidad para reportar mascotas perdidas.</li>
</ul>
<hr>
<h2>🎯 Segmento de clientes</h2>
<ul>
<li>🐕 Propietarios de perros en ciudades.</li>
<li>👩‍🦱 Paseadores y cuidadores de mascotas.</li>
<li>🏥 Veterinarias y clínicas aliadas.</li>
</ul>
<hr>
<h2>🏆 Propuesta de valor</h2>
<ul>
<li>✅ Seguridad y tranquilidad para los dueños.</li>
<li>✅ Prevención frente a robos y extravíos.</li>
<li>✅ Plataforma comunitaria de apoyo.</li>
</ul>
<hr>
<h2>🔧 Tecnologías</h2>
<p><strong>Infraestructura:</strong></p>
<ul>
<li>☁️ Firebase (autenticación, base de datos, notificaciones).</li>
<li>📡 IoT: Collares GPS inteligentes.</li>
<li>🗺️ APIs de mapas y geolocalización.</li>
</ul>
<hr>
<h2>📖 Historias de usuario</h2>
<ol>
<li>📝 Registrar y configurar la mascota.</li>
<li>📍 Visualizar ubicación en tiempo real.</li>
<li>🚧 Definir zonas seguras con alertas.</li>
<li>🔎 Reportar mascotas perdidas.</li>
<li>🔗 Integrar diferentes collares GPS.</li>
</ol>
<p>📑 <a href="https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Historias%20de%20Usuario.pdf">Descargar Historias de Usuario (PDF)</a></p>
<hr>
<h2>📊 Mercado y competencia</h2>
<ul>
<li>📌 <strong>Casos de éxito:</strong> Whistle GPS, Tractive, Finding Rover.</li>
<li>📌 <strong>Sustitutos:</strong> microchips y collares tradicionales.</li>
<li>📌 <strong>Diferencial:</strong> integración de rastreo, alertas y comunidad en una sola app.</li>
</ul>
<hr>
<h2>💰 Modelo de negocio</h2>
<ul>
<li>💵 Suscripción mensual/anual.</li>
<li>📢 Publicidad dentro de la app.</li>
<li>🎯 Venta del collar GPS.</li>
<li>🎓 Capacitaciones para uso profesional.</li>
</ul>
<hr>
<h1>📐 Diagrama de Clases - SafeZonePet</h1>
<p>Este diagrama muestra la estructura de clases principales del sistema:</p>
<p><img src="https://cdn.imgchest.com/files/ff4f6c99bc3d.png" alt="Diagrama de Clases"></p>
<p>📋 <strong>Resumen de clases</strong>:</p>
<ul>
<li><em>Modelos</em>: PetModel, LocationModel, EmergencyModel, MediaModel, NotificationModel, ContactModel.</li>
<li><em>Servicios</em>: AuthService, MapService, BLEService, SensorService, NotificationService, ExternalAPIService, MediaService.</li>
<li><em>Controladores</em>: PetTrackingController, EmergencyController.</li>
<li><em>Otros</em>: CrimeZoneModel.</li>
</ul>
<p>📑 <a href="https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Diagrama%20de%20clases.pdf">Descargar Diagrama de clases</a></p>
<hr>
<h1>🎭 Casos de Uso - SafeZonePet</h1>
<p>Los siguientes diagramas representan los principales casos de uso identificados en la aplicación <strong>SafeZonePet</strong>, incluyendo actores, interacciones con sistemas externos y servicios.</p>
<h2>👤 Caso de Uso: Reportar Mascota Perdida</h2>
<p><img src="https://cdn.imgchest.com/files/648737cbb0fe.jpg" alt="Caso de Uso - Reportar Mascota Perdida"></p>
<h2>📋 Resumen</h2>
<ul>
<li>
<p><strong>Dueño de Mascota:</strong></p>
<ul>
<li>Registro y configuración de la mascota.</li>
<li>Rastreo GPS en tiempo real.</li>
<li>Integración con collares GPS.</li>
<li>Zonas seguras con alertas.</li>
</ul>
</li>
<li>
<p><strong>Miembro de la Comunidad:</strong></p>
<ul>
<li>Reporte de mascotas perdidas o avistamientos.</li>
</ul>
</li>
<li>
<p><strong>Servicios y sistemas externos:</strong></p>
<ul>
<li>Collar GPS (proporciona posiciones y eventos).</li>
<li>Servicio de notificaciones push (envío de alertas).</li>
</ul>
</li>
</ul>
<p>📑 <a href="https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Casos%20de%20uso.jpeg">Descargar Casos de uso</a></p>
<hr>
<h2>📱 Mockups de la aplicación</h2>
<p>Puedes ver todos los mockups en <strong>Figma</strong> aquí 👉 <a href="https://www.figma.com/design/mR1IXks0BEw3kMhukc62FI/Desarrollo-Movil--SafeZonePet?node-id=0-1&amp;t=SAi9DdCVA20bcGn1-1">🔗 Ver en Figma</a></p>
<h3>🔐 Inicio de sesión y registro</h3>
<p>&lt;img src="https://cdn.imgchest.com/files/a5a986092787.png" width="250"&gt; &lt;img src="https://cdn.imgchest.com/files/1b153c0caa8b.png" width="250"&gt;</p>
<h3>🐶 Perfil de mascota</h3>
<p>&lt;img src="https://cdn.imgchest.com/files/fb603aa06d4e.png" width="250"&gt; &lt;img src="https://cdn.imgchest.com/files/4f37b9b40a47.png" width="250"&gt;</p>
<h3>🗺️ Mapa y geolocalización</h3>
&lt;img src="https://cdn.imgchest.com/files/9a7043720ba1.png" width="250"&gt;  
<h3>⚙️ Configuración y notificaciones</h3>
&lt;img src="https://cdn.imgchest.com/files/9a7043720ba1.png" width="250"&gt;  
<h3>👥 Grupos y comunidad</h3>
<p>&lt;img src="https://cdn.imgchest.com/files/ce7369fc9571.png" width="250"&gt; &lt;img src="https://cdn.imgchest.com/files/10206cde0c34.png" width="250"&gt;</p>
<h3>📡 Conexión con el dispositivo</h3>
&lt;img src="https://cdn.imgchest.com/files/00f9c496e6e7.png" width="250"&gt;  
<h3>🥹 Caso de perdida</h3>
&lt;img src="https://cdn.imgchest.com/files/46de2b9d551d.png" width="250"&gt;  
<hr>
<h1>📂 Entregables - Primera Entrega</h1>
<ul>
<li>📌 <a href="https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Proyecto1_ICM.zip">📦 Proyecto completo (ZIP)</a></li>
<li>📌 <a href="https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Sustentaci%C3%B3n%20proyecto%20compumovil_compressed.pdf">📑 Presentación PDF</a></li>
</ul>
<hr>
<h1>🚀 Segunda Entrega - Implementación Técnica</h1>
<h2>📋 Casos de Uso Implementados</h2>
<h3>🔐 Autenticación</h3>
<p>Login y registro con Firebase Auth, validación de email y contraseña (mínimo 6 caracteres), manejo de estados de carga y errores mediante AuthViewModel.</p>
<h3>👤 Gestión de Perfiles</h3>
<p>Creación de perfiles de mascotas con fotos y datos veterinarios, integración con cámara y galería, sistema de permisos adaptativos.</p>
<h3>📍 Rastreo GPS</h3>
<p>Ubicación en tiempo real con Google Maps, historial de ubicaciones con timestamps, zonas seguras configurables, notificaciones automáticas.</p>
<h3>📢 Reportes de Mascotas Perdidas</h3>
<p>Sistema comunitario para reportar mascotas extraviadas, carga de fotos, información de contacto, visualización de reportes activos.</p>
<h3>👨‍👩‍👧‍👦 Grupos Familiares</h3>
<p>Colaboración y rastreo compartido entre miembros, creación y gestión de grupos, agregar/eliminar miembros.</p>
<hr>
<h2>🏗️ Arquitectura del Sistema</h2>
<h3>📦 Repositorios (Data Layer)</h3>
<p><strong>AuthRepository</strong></p>
<ul>
<li><code>signIn(email, password)</code>: Autenticación de usuarios</li>
<li><code>signUp(email, password)</code>: Registro de nuevos usuarios</li>
<li><code>signOut()</code>: Cierre de sesión</li>
</ul>
<p><strong>LocationRepository</strong></p>
<ul>
<li><code>saveLocation(location)</code>: Guardar ubicación en Firestore</li>
<li><code>getLocationHistory(petId, limit)</code>: Obtener historial</li>
<li><code>isInSafeZone(petLocation, centerLocation, radius)</code>: Verificar zona segura</li>
</ul>
<p><strong>GeofenceHelper</strong></p>
<ul>
<li><code>addGeofence(geofenceData, onSuccess, onFailure)</code>: Crear geofence</li>
<li><code>removeGeofence(petName, onSuccess, onFailure)</code>: Eliminar geofence</li>
</ul>
<h3>🎯 ViewModels (Presentation Layer)</h3>
<p><strong>AuthViewModel</strong></p>
<ul>
<li><code>login(email, password, onSuccess)</code>: Manejo de login</li>
<li><code>signup(email, password, onSuccess)</code>: Manejo de registro</li>
<li>Estados: <code>loading</code>, <code>error</code></li>
</ul>
<h3>📊 Modelos de Datos Principales</h3>
<ul>
<li><strong>Pet</strong>: Información básica (nombre, imagen)</li>
<li><strong>PetLocation</strong>: Ubicación con estado de zona segura</li>
<li><strong>LocationHistory</strong>: Historial detallado con timestamps</li>
<li><strong>GeofenceData</strong>: Configuración de zonas seguras</li>
<li><strong>RouteInfo</strong>: Información de rutas (distancia, duración, polyline)</li>
</ul>
<hr>
<h2>🔧 Acceso a Hardware</h2>
<h3>📷 Cámara</h3>
<ul>
<li>Implementación con <code>ActivityResultContracts.TakePicture()</code></li>
<li>Sistema de permisos con diálogos explicativos</li>
<li>URI temporal mediante FileProvider</li>
<li>Preview con biblioteca Coil</li>
</ul>
<h3>🖼️ Galería</h3>
<ul>
<li>Implementación con <code>ActivityResultContracts.GetContent()</code></li>
<li>Permisos adaptativos: <code>READ_MEDIA_IMAGES</code> (Android 13+) o <code>READ_EXTERNAL_STORAGE</code></li>
<li>Selección de imágenes con preview inmediato</li>
</ul>
<h3>💾 Almacenamiento</h3>
<ul>
<li><strong>FileProvider</strong> configurado para URIs temporales</li>
<li><strong>Firebase Firestore</strong> para persistencia en la nube</li>
<li>Colecciones: <code>location_history</code>, <code>pets</code>, <code>users</code>, <code>groups</code></li>
</ul>
<h3>🔐 Sistema de Permisos</h3>
<ul>
<li><strong>PermissionHandler</strong>: Clase manejadora de permisos</li>
<li><strong>PermissionType</strong>: Enum (CAMERA, READ_MEDIA_IMAGES, READ_EXTERNAL_STORAGE)</li>
<li><strong>Diálogos</strong>: Rationale y PermanentlyDenied con redirección a Settings</li>
</ul>
<hr>
<h2>🌡️ Sensores Implementados</h2>
<h3>1. 📡 Sensor de Ubicación GPS</h3>
<p><strong>Archivos:</strong> <code>MapSensor.kt</code>, <code>LocationRepository.kt</code></p>
<p><strong>Características:</strong></p>
<ul>
<li>Seguimiento en tiempo real con Google Maps</li>
<li>Historial de ubicaciones con timestamps</li>
<li>Detección automática de zonas seguras/inseguras</li>
<li>Cálculo de distancia con <code>Location.distanceBetween()</code></li>
<li>Persistencia en Firebase Firestore</li>
</ul>
<p><strong>Permisos:</strong> <code>ACCESS_FINE_LOCATION</code>, <code>ACCESS_COARSE_LOCATION</code></p>
<h3>2. 🏃 Acelerómetro</h3>
<p><strong>Archivos:</strong> <code>AccelerometerSensor.kt</code>, <code>SensorAccelerometer.kt</code></p>
<p><strong>Características:</strong></p>
<ul>
<li>Detecta movimiento del dispositivo en 3 ejes (x, y, z)</li>
<li>Umbral de detección: magnitud &gt; 11</li>
<li>Actualización continua mediante StateFlow</li>
<li>Útil para detectar actividad de la mascota</li>
</ul>
<p><strong>Algoritmo:</strong> Calcula <code>√(x² + y² + z²)</code> y compara con umbral</p>
<h3>3. 💡 Sensor de Luz Ambiental</h3>
<p><strong>Archivo:</strong> <code>MapSensor.kt</code> - función <code>rememberLightSensor()</code></p>
<p><strong>Características:</strong></p>
<ul>
<li>Detecta niveles de iluminación (Lux)</li>
<li>Cambia automáticamente tema del mapa (claro/oscuro)</li>
<li>Umbral: &lt; 20 lux = modo oscuro</li>
<li>Estilos JSON personalizados: <code>map_style_light.json</code> y <code>map_style_dark.json</code></li>
</ul>
<p><strong>Aplicación:</strong> Mejora experiencia visual según condiciones de luz</p>
<hr>
<h2>🗺️ Integración con Google Maps</h2>
<h3>Características Principales</h3>
<p><strong>Mapa Interactivo</strong></p>
<ul>
<li>Tipos: Normal, Satélite, Terreno</li>
<li>Marcadores circulares personalizados con bordes de color según estado</li>
<li>Zonas seguras con círculos semitransparentes</li>
<li>Estilos JSON para modo claro/oscuro</li>
</ul>
<p><strong>Geofencing Inteligente</strong></p>
<ul>
<li>Zonas configurables (default: 500m)</li>
<li>Notificaciones automáticas al entrar/salir</li>
<li>GeofenceBroadcastReceiver para eventos en segundo plano</li>
</ul>
<p><strong>Ubicación en Tiempo Real</strong></p>
<ul>
<li>Marcador especial para posición del usuario</li>
<li>Botón "Mi ubicación" para centrar mapa</li>
<li>Actualización continua con FusedLocationProviderClient</li>
</ul>
<p><strong>Búsqueda Avanzada</strong></p>
<ul>
<li>Barra de búsqueda con filtrado en tiempo real</li>
<li>Case-insensitive y búsqueda parcial</li>
<li>Animación de cámara al seleccionar mascota</li>
</ul>
<hr>
<h2>🛣️ Sistema de Rutas con Google Directions API</h2>
<h3>Características</h3>
<ul>
<li>Cálculo de rutas entre usuario y mascota</li>
<li>Múltiples modos: walking, driving, bicycling, transit</li>
<li>Decodificación de polylines con PolyUtil</li>
<li>Visualización con color PetSafeGreen y grosor 10f</li>
<li>Información de distancia y duración en formato legible</li>
<li>Historial guardado en Firestore</li>
</ul>
<h3>DirectionsApiService</h3>
<p><strong>Endpoint:</strong> <code>GET maps/api/directions/json</code></p>
<p><strong>Parámetros:</strong></p>
<ul>
<li><code>origin</code>: Coordenadas de inicio</li>
<li><code>destination</code>: Coordenadas de destino</li>
<li><code>key</code>: API Key de Google Maps</li>
<li><code>mode</code>: Modo de transporte</li>
</ul>
<p><strong>Modelos:</strong> DirectionsResponse, Route, Leg, Distance, Duration, Step</p>
<hr>
<h2>🔐 Autenticación con Firebase</h2>
<h3>Registro de Usuarios</h3>
<p><strong>Validaciones:</strong></p>
<ul>
<li>Email válido con <code>Patterns.EMAIL_ADDRESS</code></li>
<li>Contraseña mínima de 6 caracteres</li>
<li>Confirmación de contraseña coincidente</li>
<li>Foto de perfil opcional</li>
</ul>
<p><strong>Método:</strong> <code>createUserWithEmailAndPassword</code></p>
<h3>Inicio de Sesión</h3>
<p><strong>Validaciones:</strong></p>
<ul>
<li>Campos no vacíos</li>
<li>Longitud mínima de contraseña</li>
<li>Trimming de email</li>
</ul>
<p><strong>Método:</strong> <code>signInWithEmailAndPassword</code></p>
<h3>Seguridad</h3>
<ul>
<li>AuthRepository encapsula lógica de Firebase Auth</li>
<li>AuthViewModel gestiona estados reactivos</li>
<li>Uso de Coroutines con <code>viewModelScope</code></li>
<li>Tokens JWT gestionados automáticamente</li>
</ul>
<hr>
<h2>💻 Stack Tecnológico</h2>
<h3>Firebase Suite</h3>
<ul>
<li><strong>Authentication:</strong> Gestión de usuarios</li>
<li><strong>Firestore:</strong> Base de datos en tiempo real</li>
<li><strong>BOM version:</strong> 33.7.0</li>
</ul>
<h3>Google Maps SDK</h3>
<ul>
<li>maps-compose: 4.3.3</li>
<li>play-services-maps: 19.0.0</li>
<li>play-services-location: 21.3.0</li>
<li>android-maps-utils: 3.8.2</li>
</ul>
<h3>Android Jetpack</h3>
<ul>
<li><strong>Compose:</strong> UI declarativa con Material 3</li>
<li><strong>Navigation:</strong> navigation-compose 2.8.5</li>
<li><strong>ViewModel:</strong> Arquitectura MVVM</li>
<li><strong>Lifecycle:</strong> 2.9.3</li>
</ul>
<h3>Networking</h3>
<ul>
<li><strong>Retrofit:</strong> 2.11.0 para APIs REST</li>
<li><strong>Gson:</strong> Serialización JSON</li>
</ul>
<h3>Imágenes</h3>
<ul>
<li><strong>Coil:</strong> 2.6.0 para carga asíncrona</li>
<li><strong>FileProvider:</strong> Compartir archivos seguros</li>
</ul>
<h3>Permisos</h3>
<ul>
<li><strong>Accompanist Permissions:</strong> 0.36.0</li>
</ul>
<h3>Otros</h3>
<ul>
<li><strong>WorkManager:</strong> 2.9.1 para tareas en segundo plano</li>
<li><strong>Material Icons Extended:</strong> 1.7.8</li>
</ul>
<hr>
<h2>🎨 Sistema de Diseño</h2>
<h3>Paleta de Colores</h3>
<p><strong>Principales:</strong></p>
<ul>
<li>PetSafeGreen (#009624)</li>
<li>PetSafeGreenDark (#00C853)</li>
<li>InputGreen (#E8F5E9)</li>
</ul>
<p><strong>Tema Oscuro:</strong> DarkBackground (#121212), DarkSurface (#212121)</p>
<p><strong>Tema Claro:</strong> LightBackground (#FCFCFC), LightSurface (#FFFFFF)</p>
<h3>Tipografía</h3>
<p><strong>Familia:</strong> Montserrat (Regular, Medium, Bold)</p>
<p><strong>Estilos:</strong> displaySmall (36sp), headlineMedium (28sp), titleLarge (22sp), bodyLarge (16sp), labelLarge (14sp)</p>
<hr>
<h2>📊 Funcionalidades Adicionales</h2>
<h3>Notificaciones</h3>
<ul>
<li>Canal "Alertas de Zona Segura" con prioridad ALTA</li>
<li>Diferenciación visual (🟢 entrada / ⚠️ salida)</li>
<li>PendingIntent para abrir app</li>
</ul>
<h3>Historial de Ubicaciones</h3>
<ul>
<li>Lista con timestamps y estados visuales</li>
<li>Filtrado por mascota</li>
<li>Persistencia en Firestore</li>
</ul>
<h3>Sistema de Grupos</h3>
<ul>
<li>Crear grupos familiares</li>
<li>Agregar/eliminar miembros por email</li>
<li>Compartir acceso a ubicaciones</li>
</ul>
<h3>Comunidad</h3>
<ul>
<li>Reportar mascotas perdidas/encontradas</li>
<li>Carga de fotos y descripción</li>
<li>Información de contacto</li>
<li>Estados: Lost/Found</li>
</ul>
<hr>
<h2>⚙️ Configuración</h2>
<p><strong>Android:</strong></p>
<ul>
<li>compileSdk: 36</li>
<li>targetSdk: 36</li>
<li>minSdk: 29</li>
<li>Kotlin: 2.0.21</li>
<li>Java: 11</li>
</ul>
<hr>
<h2>✅ Conclusión</h2>
<p>SafeZonePet ofrece una solución integral que une tecnología, seguridad y comunidad para proteger lo más valioso: <strong>nuestras mascotas 🐶🐾</strong>.</p></body></html><!--EndFragment-->
</body>
</html># 🐾 SafeZonePet  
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

📑 [[Descargar Historias de Usuario (PDF)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Historias%20de%20Usuario.pdf)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Historias%20de%20Usuario.pdf)  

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

📑 [[Descargar Diagrama de clases](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Diagrama%20de%20clases.pdf)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Diagrama%20de%20clases.pdf)  

---

# 🎭 Casos de Uso - SafeZonePet  

Los siguientes diagramas representan los principales casos de uso identificados en la aplicación **SafeZonePet**, incluyendo actores, interacciones con sistemas externos y servicios.  

## 👤 Caso de Uso: Reportar Mascota Perdida  

![Caso de Uso - Reportar Mascota Perdida](https://cdn.imgchest.com/files/648737cbb0fe.jpg)  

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

📑 [[Descargar Casos de uso](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Casos%20de%20uso.jpeg)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Casos%20de%20uso.jpeg)

---

## 📱 Mockups de la aplicación  

Puedes ver todos los mockups en **Figma** aquí 👉 [[🔗 Ver en Figma](https://www.figma.com/design/mR1IXks0BEw3kMhukc62FI/Desarrollo-Movil--SafeZonePet?node-id=0-1&t=SAi9DdCVA20bcGn1-1)](https://www.figma.com/design/mR1IXks0BEw3kMhukc62FI/Desarrollo-Movil--SafeZonePet?node-id=0-1&t=SAi9DdCVA20bcGn1-1)  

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

# 📂 Entregables - Primera Entrega 

- 📌 [[📦 Proyecto completo (ZIP)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Proyecto1_ICM.zip)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Proyecto1_ICM.zip)  
- 📌 [[📑 Presentación PDF](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Sustentaci%C3%B3n%20proyecto%20compumovil_compressed.pdf)](https://github.com/PUJ-ICM-4013/SafezonePet/blob/main/Entregables/Propuesta%20del%20proyecto/Sustentaci%C3%B3n%20proyecto%20compumovil_compressed.pdf)  

---

# 🚀 Segunda Entrega - Implementación Técnica

## 📋 Casos de Uso Implementados

### 🔐 Autenticación
Login y registro con Firebase Auth, validación de email y contraseña (mínimo 6 caracteres), manejo de estados de carga y errores mediante AuthViewModel.

### 👤 Gestión de Perfiles
Creación de perfiles de mascotas con fotos y datos veterinarios, integración con cámara y galería, sistema de permisos adaptativos.

### 📍 Rastreo GPS
Ubicación en tiempo real con Google Maps, historial de ubicaciones con timestamps, zonas seguras configurables, notificaciones automáticas.

### 📢 Reportes de Mascotas Perdidas
Sistema comunitario para reportar mascotas extraviadas, carga de fotos, información de contacto, visualización de reportes activos.

### 👨‍👩‍👧‍👦 Grupos Familiares
Colaboración y rastreo compartido entre miembros, creación y gestión de grupos, agregar/eliminar miembros.

---

## 🏗️ Arquitectura del Sistema

### 📦 Repositorios (Data Layer)

**AuthRepository**
- `signIn(email, password)`: Autenticación de usuarios
- `signUp(email, password)`: Registro de nuevos usuarios
- `signOut()`: Cierre de sesión

**LocationRepository**
- `saveLocation(location)`: Guardar ubicación en Firestore
- `getLocationHistory(petId, limit)`: Obtener historial
- `isInSafeZone(petLocation, centerLocation, radius)`: Verificar zona segura

**GeofenceHelper**
- `addGeofence(geofenceData, onSuccess, onFailure)`: Crear geofence
- `removeGeofence(petName, onSuccess, onFailure)`: Eliminar geofence

### 🎯 ViewModels (Presentation Layer)

**AuthViewModel**
- `login(email, password, onSuccess)`: Manejo de login
- `signup(email, password, onSuccess)`: Manejo de registro
- Estados: `loading`, `error`

### 📊 Modelos de Datos Principales

- **Pet**: Información básica (nombre, imagen)
- **PetLocation**: Ubicación con estado de zona segura
- **LocationHistory**: Historial detallado con timestamps
- **GeofenceData**: Configuración de zonas seguras
- **RouteInfo**: Información de rutas (distancia, duración, polyline)

---

## 🔧 Acceso a Hardware

### 📷 Cámara
- Implementación con `ActivityResultContracts.TakePicture()`
- Sistema de permisos con diálogos explicativos
- URI temporal mediante FileProvider
- Preview con biblioteca Coil

### 🖼️ Galería
- Implementación con `ActivityResultContracts.GetContent()`
- Permisos adaptativos: `READ_MEDIA_IMAGES` (Android 13+) o `READ_EXTERNAL_STORAGE`
- Selección de imágenes con preview inmediato

### 💾 Almacenamiento
- **FileProvider** configurado para URIs temporales
- **Firebase Firestore** para persistencia en la nube
- Colecciones: `location_history`, `pets`, `users`, `groups`

### 🔐 Sistema de Permisos
- **PermissionHandler**: Clase manejadora de permisos
- **PermissionType**: Enum (CAMERA, READ_MEDIA_IMAGES, READ_EXTERNAL_STORAGE)
- **Diálogos**: Rationale y PermanentlyDenied con redirección a Settings

---

## 🌡️ Sensores Implementados

### 1. 📡 Sensor de Ubicación GPS

**Archivos:** `MapSensor.kt`, `LocationRepository.kt`

**Características:**
- Seguimiento en tiempo real con Google Maps
- Historial de ubicaciones con timestamps
- Detección automática de zonas seguras/inseguras
- Cálculo de distancia con `Location.distanceBetween()`
- Persistencia en Firebase Firestore

**Permisos:** `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`

### 2. 🏃 Acelerómetro

**Archivos:** `AccelerometerSensor.kt`, `SensorAccelerometer.kt`

**Características:**
- Detecta movimiento del dispositivo en 3 ejes (x, y, z)
- Umbral de detección: magnitud > 11
- Actualización continua mediante StateFlow
- Útil para detectar actividad de la mascota

**Algoritmo:** Calcula `√(x² + y² + z²)` y compara con umbral

### 3. 💡 Sensor de Luz Ambiental

**Archivo:** `MapSensor.kt` - función `rememberLightSensor()`

**Características:**
- Detecta niveles de iluminación (Lux)
- Cambia automáticamente tema del mapa (claro/oscuro)
- Umbral: < 20 lux = modo oscuro
- Estilos JSON personalizados: `map_style_light.json` y `map_style_dark.json`

**Aplicación:** Mejora experiencia visual según condiciones de luz

---

## 🗺️ Integración con Google Maps

### Características Principales

**Mapa Interactivo**
- Tipos: Normal, Satélite, Terreno
- Marcadores circulares personalizados con bordes de color según estado
- Zonas seguras con círculos semitransparentes
- Estilos JSON para modo claro/oscuro

**Geofencing Inteligente**
- Zonas configurables (default: 500m)
- Notificaciones automáticas al entrar/salir
- GeofenceBroadcastReceiver para eventos en segundo plano

**Ubicación en Tiempo Real**
- Marcador especial para posición del usuario
- Botón "Mi ubicación" para centrar mapa
- Actualización continua con FusedLocationProviderClient

**Búsqueda Avanzada**
- Barra de búsqueda con filtrado en tiempo real
- Case-insensitive y búsqueda parcial
- Animación de cámara al seleccionar mascota

---

## 🛣️ Sistema de Rutas con Google Directions API

### Características

- Cálculo de rutas entre usuario y mascota
- Múltiples modos: walking, driving, bicycling, transit
- Decodificación de polylines con PolyUtil
- Visualización con color PetSafeGreen y grosor 10f
- Información de distancia y duración en formato legible
- Historial guardado en Firestore

### DirectionsApiService

**Endpoint:** `GET maps/api/directions/json`

**Parámetros:**
- `origin`: Coordenadas de inicio
- `destination`: Coordenadas de destino
- `key`: API Key de Google Maps
- `mode`: Modo de transporte

**Modelos:** DirectionsResponse, Route, Leg, Distance, Duration, Step

---

## 🔐 Autenticación con Firebase

### Registro de Usuarios

**Validaciones:**
- Email válido con `Patterns.EMAIL_ADDRESS`
- Contraseña mínima de 6 caracteres
- Confirmación de contraseña coincidente
- Foto de perfil opcional

**Método:** `createUserWithEmailAndPassword`

### Inicio de Sesión

**Validaciones:**
- Campos no vacíos
- Longitud mínima de contraseña
- Trimming de email

**Método:** `signInWithEmailAndPassword`

### Seguridad

- AuthRepository encapsula lógica de Firebase Auth
- AuthViewModel gestiona estados reactivos
- Uso de Coroutines con `viewModelScope`
- Tokens JWT gestionados automáticamente

---

## 💻 Stack Tecnológico

### Firebase Suite
- **Authentication:** Gestión de usuarios
- **Firestore:** Base de datos en tiempo real
- **BOM version:** 33.7.0

### Google Maps SDK
- maps-compose: 4.3.3
- play-services-maps: 19.0.0
- play-services-location: 21.3.0
- android-maps-utils: 3.8.2

### Android Jetpack
- **Compose:** UI declarativa con Material 3
- **Navigation:** navigation-compose 2.8.5
- **ViewModel:** Arquitectura MVVM
- **Lifecycle:** 2.9.3

### Networking
- **Retrofit:** 2.11.0 para APIs REST
- **Gson:** Serialización JSON

### Imágenes
- **Coil:** 2.6.0 para carga asíncrona
- **FileProvider:** Compartir archivos seguros

### Permisos
- **Accompanist Permissions:** 0.36.0

### Otros
- **WorkManager:** 2.9.1 para tareas en segundo plano
- **Material Icons Extended:** 1.7.8

---

## 🎨 Sistema de Diseño

### Paleta de Colores

**Principales:**
- PetSafeGreen (#009624)
- PetSafeGreenDark (#00C853)
- InputGreen (#E8F5E9)

**Tema Oscuro:** DarkBackground (#121212), DarkSurface (#212121)

**Tema Claro:** LightBackground (#FCFCFC), LightSurface (#FFFFFF)

### Tipografía

**Familia:** Montserrat (Regular, Medium, Bold)

**Estilos:** displaySmall (36sp), headlineMedium (28sp), titleLarge (22sp), bodyLarge (16sp), labelLarge (14sp)

---

## 📊 Funcionalidades Adicionales

### Notificaciones
- Canal "Alertas de Zona Segura" con prioridad ALTA
- Diferenciación visual (🟢 entrada / ⚠️ salida)
- PendingIntent para abrir app

### Historial de Ubicaciones
- Lista con timestamps y estados visuales
- Filtrado por mascota
- Persistencia en Firestore

### Sistema de Grupos
- Crear grupos familiares
- Agregar/eliminar miembros por email
- Compartir acceso a ubicaciones

### Comunidad
- Reportar mascotas perdidas/encontradas
- Carga de fotos y descripción
- Información de contacto
- Estados: Lost/Found

---

## ⚙️ Configuración

**Android:**
- compileSdk: 36
- targetSdk: 36
- minSdk: 29
- Kotlin: 2.0.21
- Java: 11

---

## ✅ Conclusión  

SafeZonePet ofrece una solución integral que une tecnología, seguridad y comunidad para proteger lo más valioso: **nuestras mascotas 🐶🐾**.
