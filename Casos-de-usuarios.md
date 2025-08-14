<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>SafeZone Pets - Historias de Usuario</title>
</head>
<body>
  <h1>SafeZone Pets - Historias de Usuario</h1>
  <h2>Usuario Principal: Dueño de Mascota</h2>

  <h3>1. Registro y Configuración</h3>
  <p>Como dueño de mascota, quiero crear un perfil completo de mi mascota con información básica, médica y de contacto de emergencia para tener toda la información centralizada en caso de emergencia.</p>
  <ul>
    <li>Dado que soy un nuevo usuario</li>
    <li>Cuando registro mi mascota</li>
    <li>Entonces puedo ingresar nombre, edad, raza, información médica, veterinario y contactos de emergencia</li>
  </ul>

  <h3>2. Rastreo GPS en Tiempo Real</h3>
  <p>Como dueño de mascota, quiero visualizar la ubicación exacta de mi mascota en tiempo real en un mapa para saber dónde está en todo momento.</p>
  <ul>
    <li>Dado que mi mascota tiene un collar GPS conectado</li>
    <li>Cuando abro la aplicación</li>
    <li>Entonces veo la ubicación actual de mi mascota en un mapa interactivo</li>
  </ul>

  <h3>3. Detección de Compañía</h3>
  <p>Como dueño de mascota, quiero recibir notificaciones cuando mi mascota esté con personas desconocidas para detectar posibles situaciones de riesgo.</p>
  <ul>
    <li>Dado que mi mascota está con una persona no registrada como conocida</li>
    <li>Cuando el sistema detecta compañía desconocida</li>
    <li>Entonces recibo una alerta push inmediata</li>
  </ul>

  <h3>4. Zonas Seguras</h3>
  <p>Como dueño de mascota, quiero establecer zonas seguras (casa, parque habitual) para recibir alertas solo cuando mi mascota salga de estas áreas.</p>
  <ul>
    <li>Dado que quiero definir zonas seguras</li>
    <li>Cuando selecciono un área en el mapa</li>
    <li>Entonces puedo establecer un perímetro de seguridad y recibir alertas si mi mascota lo abandona</li>
  </ul>

  <h3>5. Historial de Ubicaciones</h3>
  <p>Como dueño de mascota, quiero acceder al historial de ubicaciones de mi mascota para analizar sus patrones de movimiento y rutinas.</p>
  <ul>
    <li>Dado que soy usuario premium</li>
    <li>Cuando accedo al historial</li>
    <li>Entonces veo las ubicaciones de los últimos 30 días con fechas y horas</li>
  </ul>

  <h3>6. Cámara de Evidencia</h3>
  <p>Como dueño de mascota, quiero activar remotamente la cámara del collar inteligente para capturar evidencia visual en caso de situaciones sospechosas.</p>
  <ul>
    <li>Dado que detecto una situación anormal</li>
    <li>Cuando activo la cámara remotamente</li>
    <li>Entonces puedo capturar fotos/videos que se guardan en la nube</li>
  </ul>

  <h2>Usuario Secundario: Miembro de la Comunidad</h2>

  <h3>7. Reportar Mascota Perdida</h3>
  <p>Como miembro de la comunidad, quiero reportar el avistamiento de una mascota perdida para ayudar a reunirla con su dueño.</p>
  <ul>
    <li>Dado que veo una mascota perdida</li>
    <li>Cuando subo una foto y ubicación</li>
    <li>Entonces el sistema notifica a dueños de mascotas similares en el área</li>
  </ul>

  <h3>8. Red Comunitaria Gamificada</h3>
  <p>Como miembro de la comunidad, quiero ganar puntos por ayudar a encontrar mascotas para sentirme motivado a participar activamente en la red.</p>
  <ul>
    <li>Dado que ayudo a encontrar una mascota perdida</li>
    <li>Cuando mi reporte lleva a una reunión exitosa</li>
    <li>Entonces gano puntos y badges en mi perfil comunitario</li>
  </ul>

  <h3>9. Mapa de Zonas Peligrosas</h3>
  <p>Como miembro de la comunidad, quiero reportar zonas donde han ocurrido robos o accidentes de mascotas para alertar a otros dueños.</p>
  <ul>
    <li>Dado que conozco de un incidente con mascotas</li>
    <li>Cuando marco la ubicación y tipo de incidente</li>
    <li>Entonces otros usuarios ven alertas en esas zonas</li>
  </ul>

  <h2>Usuario Secundario: Veterinario</h2>

  <h3>10. Directorio Veterinario</h3>
  <p>Como veterinario, quiero registrar mi clínica en la aplicación para que los dueños puedan contactarme en emergencias.</p>
  <ul>
    <li>Dado que soy un veterinario registrado</li>
    <li>Cuando completo mi perfil profesional</li>
    <li>Entonces aparezco en el directorio de veterinarios cercanos</li>
  </ul>

  <h3>11. Acceso a Información Médica</h3>
  <p>Como veterinario, quiero acceder al perfil médico de una mascota (con autorización del dueño) para brindar atención de emergencia más efectiva.</p>
  <ul>
    <li>Dado que el dueño me autoriza acceso</li>
    <li>Cuando escaneo el QR del collar o ingreso el código</li>
    <li>Entonces veo el historial médico, alergias y medicamentos de la mascota</li>
  </ul>

  <h2>Usuario Secundario: Cuidador/Paseador</h2>

  <h3>12. Acceso Temporal</h3>
  <p>Como cuidador de mascotas, quiero recibir acceso temporal al rastreo de las mascotas bajo mi cuidado para demostrar responsabilidad y ubicación durante el servicio.</p>
  <ul>
    <li>Dado que el dueño me asigna temporalmente el cuidado</li>
    <li>Cuando acepto la responsabilidad en la app</li>
    <li>Entonces puedo ver la ubicación y recibir alertas durante mi turno</li>
  </ul>

  <h3>13. Reporte de Actividades</h3>
  <p>Como cuidador de mascotas, quiero generar reportes automáticos de las actividades realizadas para enviar al dueño un resumen del cuidado brindado.</p>
  <ul>
    <li>Dado que finalizo mi turno de cuidado</li>
    <li>Cuando genero el reporte</li>
    <li>Entonces el dueño recibe un resumen con ubicaciones visitadas, tiempo de ejercicio y fotos</li>
  </ul>

  <h2>Funcionalidades Premium</h2>

  <h3>14. Alertas Inteligentes</h3>
  <p>Como usuario premium, quiero recibir alertas inteligentes basadas en patrones de comportamiento para reducir falsas alarmas y recibir solo notificaciones relevantes.</p>
  <ul>
    <li>Dado que soy usuario premium</li>
    <li>Cuando el sistema detecta un patrón inusual (no rutinario)</li>
    <li>Entonces recibo alertas personalizadas basadas en el comportamiento histórico de mi mascota</li>
  </ul>

  <h3>15. Múltiples Mascotas (Plan Familia)</h3>
  <p>Como usuario del plan familia, quiero gestionar hasta 5 mascotas en una sola cuenta para monitorear toda mi familia de mascotas desde una aplicación.</p>
  <ul>
    <li>Dado que tengo el plan familia</li>
    <li>Cuando agrego mascotas adicionales</li>
    <li>Entonces puedo alternar entre diferentes mascotas y ver todas en un mapa conjunto</li>
  </ul>

  <h3>16. Soporte Prioritario</h3>
  <p>Como usuario premium, quiero acceder a soporte técnico prioritario para resolver problemas críticos de seguridad rápidamente.</p>
  <ul>
    <li>Dado que soy usuario premium con una emergencia</li>
    <li>Cuando contacto soporte</li>
    <li>Entonces recibo respuesta en menos de 30 minutos</li>
  </ul>

  <h2>Funcionalidades Técnicas</h2>

  <h3>17. Integración con Collares GPS</h3>
  <p>Como dueño de mascota, quiero conectar fácilmente diferentes marcas de collares GPS para no estar limitado a un solo fabricante.</p>
  <ul>
    <li>Dado que tengo un collar GPS compatible</li>
    <li>Cuando sigo el proceso de emparejamiento</li>
    <li>Entonces mi dispositivo se conecta automáticamente via Bluetooth/WiFi</li>
  </ul>

  <h3>18. Funcionamiento Offline Limitado</h3>
  <p>Como dueño de mascota, quiero acceder a información básica de mi mascota sin conexión a internet para tener datos importantes disponibles en cualquier momento.</p>
  <ul>
    <li>Dado que no tengo conexión a internet</li>
    <li>Cuando abro la aplicación</li>
    <li>Entonces puedo ver información médica, contactos de emergencia y última ubicación conocida</li>
  </ul>
</body>
</html>
