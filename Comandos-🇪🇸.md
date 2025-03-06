# [Comandos de corte de Legion Killfeed](https://killfeed.co/commands)
![Legion Killfeed is rated the best](https://i.ibb.co/VYG3WVvg/Legion-Best.png)

### Propietario
| Comando | Descripción |
|---------|--------------|
| `/reset stats player` | Borra las estadísticas de un jugador. [ADVERTENCIA: ¡Esto no se puede deshacer!]|
| `/reset stats server` | Borra las estadísticas de un servidor. [ADVERTENCIA: ¡Esto no se puede deshacer!]|

### Configuración
| Comando | Descripción |
|---------|--------------|
| `/setup token` | Agregar servidor/es usando un token Nitrado (SOLO USUARIO DE TOKEN)|
| `/setup channels` | Configuración automática (creación de canal + permisos de canal) requerida para activar killfeed (SOLO USUARIO DE TOKEN)|
| `/setup activate` | Activar nuevamente el proceso killfeed si por alguna razón el bot lo ha desactivado. (SOLO USUARIO DE TOKEN)|
| `/set discord` | Asignar servidor de Discord (SOLO USUARIO DE TOKEN)|

### Configuración adicional
| Comando | Descripción |
|---------|--------------|
| `/settings channels allow` | Asignar feed a canal (Administrador+)|
| `/settings channels create` | Agregar un canal de la lista de canales para el servidor seleccionado (Administrador+)|
| `/settings flag_logs` | Marcar registros de compilación en un canal separado (Administrador)|
| `/legion autostart` | Reiniciar automáticamente el servidor si se detiene durante 10 minutos|

### Administrador
| Comando | Descripción |
|---------|--------------|
| `/admin tracker` | Realizar un seguimiento del uso del comando|

### Configuración para Killfeed (Administrador)
| Comando | Descripción |
|---------|--------------|
| `/settings view` | Ver la configuración de su servidor en la base de datos de Legion.|
| `/settings admin roles` | Agregar permiso de killfeed a un rol de Discord desde una lista de permisos (Administrador)|
| `/settings linked role` | Rol que se asigna a los miembros cuando vinculan su cuenta|
| `/settings feeds clean` | Habilitar/Deshabilitar mensajes de purga para Estado, Mapas de calor, Tablas de clasificación|
| `/settings economy` | Todos los ajustes de economía excepto las recompensas|
| `/settings bounty` | Asignar la cantidad de recompensa predeterminada de tus servidores (necesaria para habilitar el canal de recompensas)|
| `/settings plon` | Habilitar/Deshabilitar el uso del comando `/plon` por parte de los jugadores|
| `/settings set_plon_prefix` | cambiar el prefijo al recuento del canal de voz en línea de los jugadores|
| `/logs autofeed` | Asignar canal de descarga automática de registros|

### Estilo
| Comando | Descripción |
|---------|--------------|
| `/legion colors view` | Ver qué colores tenemos disponibles para las incrustaciones|
| `/legion colors allow` | Asignar el color de incrustación que se mostrará en las incrustaciones donde no haya un color de incrustación predefinido|
| `/settings add logo` | Agregar o eliminar un logotipo a través de la URL para que se muestre un servidor seleccionado en las incrustaciones donde haya un espacio de imagen disponible |
| `/settings location` | Configuración de ubicación para múltiples feeds *muchas opciones* (Administrador) |

### Opciones de cambio de nombre (Administrador)
| Comando | Descripción |
|---------|--------------|
| `/settings rename` | Cambiar el nombre del servidor en el killfeed |
| `/server details edit` | Cambiar el nombre/descripción del servidor |
| `/server details view` | Ver el nombre y la descripción del servidor + otros detalles |

### Programador (solo funciona el daño)
| Comando | Descripción |
|---------|--------------|
| `/schedule server restarts` | Programar reinicios automáticos del servidor a través de un bot. (WIP) |
| `/schedule damage cancel` | Cancelar el programador automático de daños básicos (Administrador) |
| `/schedule damage enabled` | Establece el día, la hora y la zona horaria para que se active el daño base (Administrador)|
| `/schedule damage disabled` | Establece el día, la hora y la zona horaria para que se desactive el daño base (Administrador)|

### Prohibición automática de mapa completo
| Comando | Descripción |
|---------|--------------|
| `/settings mode autoban` | Prohibición automática al matar, Prohibición automática al morir, Sin prohibición automática (Administrador)|
| `/settings mode ignore` | Gamertags a los que se les permite matar cuando la prohibición automática está activada (Moderador)|

### Comerciante/Shoppi (Comerciante + Moderador + Administrador + Fundador + Propietario) (CON ERRORES AHORA MISMO)
| Comando | Descripción |
|---------|--------------|
| `/shoppi admin location` | Establece la ubicación del comerciante para que aparezcan los objetos o deshabilítala para permitir que se muestren en cualquier lugar|
| `/shoppi admin status` | Ver el estado de Shoppi, pedidos pendientes, etc. |
| `/shoppi config start` | Envía archivos de configuración para el comerciante que se incorporará próximamente |
| `/shoppi config setup` | Configurar la configuración (requiere archivo) y asignar canales para el comerciante |
| `/shoppi config colour` | Establecer el color de las incrustaciones |
| `/shoppi config restarts` | Establecer el tiempo entre reinicios y si el bot se reinicia o no |

### Edición de archivos Types.xml
| Comando | Descripción |
|---------|--------------|
| `/types local validation` | Validar archivo XML local (archivo local, no en el servidor)|
| `/types local boost` | Aumentar en masa todos los valores nominales y mínimos a una cantidad 'x', p. ej., aumentar de 100 a 1000 (archivo local, no en el servidor)|
| `/types local edit` | Edición en masa de archivo Types.XML local por categoría, etiqueta, uso o valor. (archivo local, no en el servidor)|
| `/types server boost` | Aumentar en masa todos los valores nominales y mínimos a una cantidad 'x', p. ej., aumentar de 100 a 1000 (código de servidor en vivo)|
| `/updates` | Compara tus archivos con la última versión de Github y obtén una lista de elementos faltantes de tus archivos (útil para actualizaciones)|

### Staff
| Comando | Descripción |
|---------|--------------|
| `/admin getid` | Obtener el ID de un miembro (usualmente usado por desarrolladores) |
| `/admin search` | Buscar un gamertag o miembro |
| `/admin plocs` | Ubicaciones de jugadores en línea actuales |
| `/admin force link` | Forzar la vinculación del discord de alguien a su gamertag |
| `/admin force unlink` | Forzar la desvinculación del discord de un miembro de su gamertag |
| `/base damage` | Activar o desactivar el daño a la base y al contenedor en tu servidor |
| `/car_wipe` | Este comando borra el auto y reinicia el servidor dos veces |
| `/last location` | Últimas 20 ubicaciones para un gamertag |
| `/legion embed` | Enviar un mensaje en un archivo incrustado (debe tener menos de 4000 caracteres) |
| `/logs download current` | Descargar archivo de registro actual |
| `/logs download kills` | Descargar solo archivo de registro de kills actual |
| `/logs download all` | Descargar todos los archivos de registro |
| `/status` | Obtener el último reinicio y estado de todos los servidores |

### Economía
| Comando | Descripción |
|---------|--------------|
| `/economy amoney user` | Permite a un administrador dar o quitar dinero de la cuenta de un usuario. |
| `/economy amoney all` | Permite a un administrador dar o quitar dinero de todas las cuentas vinculadas. |
| `/economy amoney reset` | Permite a un administrador borrar dinero. |
| `/economy amoney default` | Permite a un administrador asignar saldos predeterminados. |

### Edición de archivos
| Comando | Descripción |
|---------|--------------|
| `/gameplay edit` | Edita tu archivo cfggameplay.json para el servidor seleccionado (Agregar o Quitar) los archivos de generación de objetos/equipos en el archivo cfggameplay.json|
| `/admin spawner add` | Agrega elementos para generar mediante Events.xml y CfgEventSpawns.xml|
| `/admin spawner remove` | Elimina elementos de la generación mediante Events.xml y CfgEventSpawns.xml|
| `/generate teleports` | Coloca 2 elementos separados donde quieres que esté la ubicación del teletransporte y la ubicación segura|
| `/generate qrcode` | Proporciona una URL, coordenadas y selecciona la orientación de tu brújula para obtener un código QR escaneable en el juego|

### Interfaz web de Nitrado
| Comando | Descripción |
|---------|--------------|
| `/webinterface update` | Actualizar las opciones de la interfaz web de Nitrado|
| `/webinterface task list` | Ver las tareas automatizadas controladas por Nitrado de su servidor|
| `/webinterface task add` | Agregar tareas automatizadas controladas por Nitrado|
| `/webinterface task delete` | Eliminar tareas automatizadas controladas por Nitrado de su servidor|
| `/webinterface upload` | Subir archivo a una carpeta de su servidor|
| `/webinterface download` | Descargar archivo de cualquier carpeta de su servidor|
| `/legion restart` | Reiniciar su servidor|
| `/legion stop` | Detener su servidor|
| `/legion remove` | Eliminar archivo de detención/reinicio|
| `/legion restartloop` | Romper un bucle de reinicio para su servidor|

### Base Radar
| Comando | Descripción |
|---------|-------------|
| `/base radar add` | Crear un radar base para su servidor seleccionado|
| `/base radar edit` | Edita un radar base para el servidor seleccionado|
| `/base radar delete` | Elimina un radar base del servidor seleccionado|
| `/base radar list` | Lista de radares base para el servidor seleccionado|

### Trader/Shoppi
| Comando | Descripción |
|---------|--------------|
| `/shoppi mode` | Habilita o deshabilita el uso del Trader automático de Shoppi|
| `/shoppi items` | Envía detalles de los artículos, accesorios, munición, cargadores|
| `/shoppi pricing` | Envía precios al canal del comerciante|

### Heatmaps
| Comando | Descripción |
|---------|--------------|
| `/heatmap Kills` | Mapa de calor de asesinatos JcJ|
| `/heatmap Damage` | Mapa de calor de daños JcJ|
| `/heatmap Locations` | Mapa de calor de las ubicaciones de los jugadores|
| `/heatmap Pinmap` | Mapa de localización de jugadores|
| `/heatmap Nitrado Usage` | Uso de CPU/Ram|

### Gatekeeper (+ Owner + Founder)
| Command | Description |
|---------|-------------|
| `/add info_whitelist` | No se proporcionó descripción.|
| `/add upload_whitelist` | Subir un archivo para agregar gamertags a la lista blanca|
| `/remove rebuild_whitelist` | Reconstruir lista blanca|

### Banning
| Command | Description |
|---------|-------------|
| `/add ban` | Banear gamertag/gamertags|
| `/remove ban` | Anular ban gamertag/gamertags|
| `/view bans` | Ver lista de baneos|

### Whitelisting
| Command | Description |
|---------|-------------|
| `/add whitelist` | Gamertag/s en lista blanca|
| `/eliminar lista blanca` | Quitar gamertag/s de lista blanca|
| `/ver lista blanca` | Ver lista blanca|

### Prioridad
| Comando | Descripción |
|---------|--------------|
| `/agregar prioridad` | Priorizar gamertag/s|
| `/eliminar prioridad` | Quitar gamertag/s de prioridad|
| `/ver prioridad` | Ver lista de prioridades|

### General (no se necesitan permisos)
| Comando | Descripción |
|---------|--------------|
| `/subscribe` | Precio de suscripción premium de Legion Killfeed|
| `/help` | Selecciona una categoría para ver los comandos de ayuda|
| `/info` | Información del bot|
| `/killfeed advert` | Anuncio de Legion Killfeed|
| `/killfeed support` | Obtén una invitación de Discord para el Discord de soporte de Legion Killfeed |
| `/bug` | Envía un informe de error a los desarrolladores |
| `/fight` | Desafía a un usuario a una pelea, el perdedor será eliminado. |
| `/godmode` | Un comando falso de "Modo Dios" para los lols|
| `/plon` | Jugadores en línea (la respuesta es lenta para lograr precisión)|
| `/locate` | Envía por DM al jugador vinculado su última ubicación registrada|
| `/last restart` | Obtén el último reinicio, el próximo reinicio y los jugadores en línea actuales|

### Estadísticas
| Comando | Descripción |
|---------|-------------|
| `/global` | Tablas de clasificación globales|
| `/leaderboard` | Tabla de clasificación del servidor|
| `/link` | Vincula tu discord a tu gamertag|
| `/unlink` | Desvincula tu discord de tu gamertag|
| `/stats` | Obtén las estadísticas de tu servidor seleccionado|
| `/mine` | Obtén las estadísticas de tu servidor seleccionado|

### Envíos
| Comando | Descripción |
|---------|-------------|
| `/legion enviar sugerencia` | Enviar una sugerencia de killfeed/solicitud de función al discord de Legion|
| `/legion submission roast` | Enviar `Death Roasts` | por insultos a las víctimas al discord de Legion|

### Shoppi/Trader (comandos de jugador) BUGGED RIGHT NOW
| Comando | Descripción |
|---------|--------------|
| `/shoppi cart add` | Agregar artículos al carrito antes de pagar|
| `/shoppi cart clear` | Eliminar artículos/artículos del carrito antes de pagar|
| `/shoppi cart view` | Ver artículos en el carrito antes de pagar|
| `/shoppi cart checkout` | Pagar con el carrito (Pagar y cargar json)|
| `/shoppi delivery` | Establecer coordenadas para que aparezcan los artículos|

### Base Ignore (Propietario de la base y moderadores+)
| Comando | Descripción |
|---------|--------------|
| `/base ignore add` | Agregar un gamertag a la lista de ignorados del radar base |
| `/base ignore remove` | Eliminar un gamertag de la lista de ignorados del radar base |
| `/base ignore info` | Listar la información del radar base del radar base de tu canal actual. |

### Dinero (Debe estar en el canal económico)
| Comando | Descripción |
|---------|--------------|
| `/economy help` | Ver la lista de comandos y una breve descripción. |
| `/economy leaderboard` | Clasificación económica (solo para miembros vinculados) |

### Banca (miembros vinculados)
| Comando | Descripción |
|---------|--------------|
| `/pay` | Pagar a alguien (debe haber jugado en el servidor) |
| `/withdraw` | Retirar dinero del banco de tu servidor relacionado |
| `/deposit` | Depositar dinero en tu banco |
| `/bal` | Consultar tu saldo |

### Ganancias (Miembros vinculados)
| Comando | Descripción |
|---------|--------------|
| `/daily` | Reclama tu recompensa diaria|
| `/fish` | Ve a pescar para ganar dinero|
| `/work` | Trabaja para ganar dinero|
| `/rob` | Roba hasta el 50 por ciento del efectivo de otro usuario|

### Apuestas (Miembros vinculados)
| Comando | Descripción |
|---------|--------------|
| `/slots` | Jugar tragamonedas|
| `/roulette` | Jugar a la ruleta|
| `/rps` | Jugar a piedra, papel o tijera|
| `/blackjack` | Jugar a blackjack|
| `/diceroll` | Jugar a un juego de dados|

### Recompensas (Deben estar en el canal económico)
| Comando | Descripción |
|---------|--------------|
| `/bounty add` | Agregar una recompensa a alguien|
| `/bounty view` | Ver la lista de recompensas de los servidores|
| `/bounty pay` | Pagar una recompensa, ya sea la propia o la de otra persona|

[![LegionKillfeed](https://killfeed.co/a/i/lkb.png)](https://killfeed.co) ![Logotipo de Legion Killfeed](https://killfeed.co/a/i/LK.gif)

## [Sitio web de Killfeed](https://killfeed.co/)
## [Comandos](https://killfeed.co/commands)
## [Preguntas frecuentes](https://killfeed.co/faqs)
## [Legal](https://killfeed.co/legal)
## [Herramienta de comercio y economía](https://killfeed.co/tools)
## [Tutoriales en video](https://killfeed.co/videos)

# Preguntas frecuentes Preguntas frecuentes - Legion Killfeed

## ¿Qué es un killfeed en DayZ?
Un killfeed es una función que rastrea y muestra las muertes, muertes y otros eventos importantes del juego en tiempo semi-real. Los killfeeds se usan comúnmente en los servidores DayZ para proporcionar a los jugadores información sobre las actividades relacionadas con el combate.

## ¿Por qué debería usar un killfeed para mi servidor DayZ?
El uso de un killfeed como [Legion Killfeed](https://killfeed.co) mejora la experiencia del jugador al brindar transparencia y mejorar la administración del servidor. Ayuda a los administradores a monitorear las actividades del juego y permite a los jugadores realizar un seguimiento de su desempeño.

## ¿En qué se diferencia Legion Killfeed de otros killfeeds?
Legion Killfeed, disponible en [Killfeed.co](https://killfeed.co), es el killfeed más avanzado y confiable para los servidores DayZ. Ofrece actualizaciones en tiempo semi-real, funciones personalizables e integración perfecta con Discord, lo que lo convierte en la mejor opción para las comunidades de PS4/PS5 y Xbox DayZ.

## ¿Puedo personalizar los eventos rastreados por Legion Killfeed?
Sí, [Legion Killfeed](https://killfeed.co) es altamente personalizable. Puedes configurar qué eventos se rastrean, como asesinatos, muertes y recolección de botín. Además, puedes personalizar las incrustaciones de killfeed con el logotipo de tu servidor y el color de tu incrustación.

## ¿Cómo configuro Legion Killfeed en mi servidor DayZ?
Configurar [Legion Killfeed](https://killfeed.co) es sencillo. Después de suscribirte al servicio, un bot de Discord te agregará automáticamente un rol que será detectado por Legion, lo que activará los comandos para tu cuenta y recibirás un DM con una guía de configuración detallada. El proceso de configuración es sencillo, dos comandos y el bot hace la mayor parte del trabajo.

## ¿Legion elimina algo?
¡Absolutamente no! [Legion Killfeed](https://killfeed.co) está diseñado únicamente para crear canales, los únicos mensajes que elimina son los suyos propios y eso es solo para reducir el spam. Legion no puede acceder a los mensajes porque no tiene habilitadas las [intenciones de mensajes](https://support-dev.discord.com/hc/en-us/articles/4404772028055-Message-Content-Privileged-Intent-FAQ), sin esas intenciones nuestro bot solo ve a los miembros, lo cual es necesario para vincular, asignar administradores, agregar roles, etc.

## ¿Puedo usar Legion Killfeed con otros bots y herramientas de DayZ?
Sí, [Legion Killfeed](https://killfeed.co) no puede afectar a otro bot de ninguna manera.

## ¿Legion Killfeed afecta el rendimiento del servidor?
No, [Legion Killfeed](https://killfeed.co) pasa menos de 5 segundos conectado a tu servidor cuando descarga registros, todo lo maneja el bot una vez que se recuperan los registros, excepto los comandos de administración del servidor Nitrado (por supuesto, deben conectarse al servidor).

## ¿Con qué frecuencia actualiza Legion Killfeed sus funciones?
[Legion Killfeed](https://killfeed.co) se actualiza continuamente con nuevas funciones y mejoras. El equipo de desarrollo lanza actualizaciones regularmente en función de los comentarios de la comunidad para garantizar que el killfeed siga siendo la mejor opción para los servidores DayZ. Soul trabaja día y noche actualizando el código y el sitio web.

## ¿Cómo me comunico con el soporte de Legion Killfeed?
Si necesitas ayuda con [Legion Killfeed](https://killfeed.co), puedes comunicarte con el equipo de soporte a través del [servidor de Discord](https://discord.gg/LegionKillfeed). El equipo de soporte es receptivo y está listo para ayudarte con cualquier pregunta o problema que puedas tener.

## ¿Puedo probar Legion Killfeed antes de suscribirme?
Actualmente, [Legion Killfeed](https://killfeed.co) ofrece servicios basados ​​en suscripción. Sin embargo, el precio asequible y las características mejor calificadas lo convierten en una inversión que vale la pena para cualquier propietario de un servidor DayZ que busque mejorar su servidor con un killfeed profesional; el mínimo es de $7 USD.

## ¿Cuáles son los beneficios de usar Legion Killfeed en comparación con las alternativas gratuitas?
Si bien los killfeed gratuitos pueden ofrecer una funcionalidad básica, [Legion Killfeed](https://killfeed.co) proporciona un conjunto integral de características, que incluyen actualizaciones en tiempo semi-real, alta personalización y soporte profesional. Su confiabilidad y su integración perfecta con Discord lo convierten en la opción preferida de los administradores de servidores DayZ serios, además, las alternativas gratuitas tienen un mayor riesgo de vender sus datos a terceros y otras preocupaciones relacionadas con ellos.

## ¿Cómo maneja Legion Killfeed la privacidad de los datos?
[Legion Killfeed](https://killfeed.co) prioriza la privacidad y la seguridad de los datos. No almacena datos personales más allá de lo necesario para que el servicio funcione. Además, toda la transmisión de datos está protegida con cifrado estándar de la industria.

## ¿Puedo usar Legion Killfeed en varios servidores con una sola suscripción?
Sí, [Legion Killfeed](https://killfeed.co) ofrece planes de suscripción flexibles que te permiten usar el killfeed en varios servidores. Consulta los detalles de la suscripción en el sitio web para obtener más información sobre la compatibilidad con varios servidores.

## ¿Cómo se integra Legion Killfeed con Discord?
[Legion Killfeed](https://killfeed.co) se integra con Discord enviando notificaciones en tiempo semi-real directamente a los canales designados de tu servidor. Esto permite que los jugadores y administradores se mantengan informados sobre los eventos del juego, incluso cuando no están conectados al juego.

## ¿Existe una comunidad en torno a Legion Killfeed?
Sí, [Legion Killfeed](https://killfeed.co) tiene una comunidad activa de propietarios y jugadores de servidores DayZ. Puedes unirte a la comunidad a través del [servidor de Discord](https://discord.gg/LegionKillfeed), donde puedes compartir consejos, solicitar funciones y obtener ayuda de otros usuarios.

## ¿Cómo empiezo a usar Legion Killfeed?
Para comenzar a usar [Legion Killfeed](https://killfeed.co), simplemente visita el sitio web, elige un plan de suscripción y sigue las instrucciones de configuración. ¡En poco tiempo estarás listo para usar el mejor killfeed de DayZ!

## [Sitio web de Killfeed](https://killfeed.co/)
## [Comandos](https://killfeed.co/commands)
## [Preguntas frecuentes](https://killfeed.co/faqs)
## [Legal](https://killfeed.co/legal)
## [Herramienta de economía y comercio](https://killfeed.co/tools)
## [Tutoriales en video](https://killfeed.co/videos)

![Legion Killfeed is rated the best](https://i.ibb.co/VYG3WVvg/Legion-Best.png)