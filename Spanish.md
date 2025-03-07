# [Legion Killfeed](https://killfeed.co) Wiki

Bienvenido a la **Legion Killfeed Wiki**, tu recurso de referencia para entender y utilizar todas las características del bot. Aquí encontrará documentación sobre comandos, guías de configuración, preguntas frecuentes y más.

<a name="getting-started"></a>

## Primeros pasos

- [Cómo configurar el bot](#how para configurar el bot)
- [Preguntas frecuentes y consejos](#faqs)

---

<a name="how-to-setup-bot"></a>

### Cómo configurar el bot

- ➥ Ser miembro de Discord de `Legion Killfeed`
- ➥ Vaya a [Sitio web de Ko-Fi] (<https://Ko-Fi.com> "Haga clic para abrir el sitio web de Ko-Fi") y cree una cuenta
- ➥ Vincula tu  cuenta de `Ko-Fi` a tu  cuenta de `discord` [Configuración de Discord](https://ko-fi.com/Discord/Settings "Haga clic para abrir el sitio web de configuración de Ko-Fi")
- ➥ Suscríbete en [Ko-Fi](https://ko-fi.com/LegionKillfeed/tiers "Haga clic para abrir el sitio web de Ko-Fi")

**En Nitrado:**

- Mi cuenta ⬎
- [Portal del desarrollador](https://server.nitrado.net/eng/developer/tokens) ⬎
- Fichas de larga vida ⬎
- Iniciar sesión ⬎
- Servicio de garrapatas SOLO ⬎
- Token de nombre (cualquier cosa) ⬎
- Copie el token y use `/setup token NITRADO_TOKEN`
- Si el token tiene éxito, haga `/setup channels` y el bot explica el resto.

<a name="bot-invite"></a>

### [`Bot Invite`](https://discord.com/oauth2/authorize?client_id=1122337769008680971 "Haga clic para agregar bot a su servidor")

---

<a name="commands"></a>

## Comandos

<a name="subscriber-only"></a>

### Solo para suscriptores

| Comando | Descripción |
|---------|-------------|
| `/reset stats player` | Borrar las estadísticas de un jugador. [ADVERTENCIA: Esto no se puede deshacer!!]|
| `/reset stats server` | Borra las estadísticas de un servidor. [ADVERTENCIA: Esto no se puede deshacer!!]|

<a name="subscriber-setup"></a>

### Configuración

| Comando | Descripción |
|---------|-------------|
| `/setup token` |  Agregar servidor/es usando un token de Nitrado (SOLO USUARIO DE TOKEN)|
| `/setup channels` |  Configuración automatizada (creación de canales + permanentes de canales) necesaria para activar killfeed (SOLO USUARIO DE TOKEN)|
| `/setup activate` |  Vuelva a activar el proceso de killfeed si por alguna razón el bot lo ha desactivado. (SOLO USUARIO DE TOKEN)|
| `/set discord` |  Asignar servidor de discordia (SOLO USUARIO DE TOKEN)|

<a name="subscriber-additional"></a>

### Ajustes adicionales

| Comando | Descripción |
|---------|-------------|
| `/settings channels assign` |  Asignar feed al canal (Admin+)|
| `/settings channels create` |  Agregue un canal de la lista de canales para su servidor seleccionado (Admin+)|
| `/settings flag_logs` |  Marcar registros de compilación en un canal separado (Admin)|
| `/legion autostart` |  Reinicie automáticamente su servidor si se detuvo durante 10 minutos |

---

<a name="admin"></a>

### Administrador

| Comando | Descripción |
|---------|-------------|
| `/admin tracker` | Seguimiento del uso de comandos|

<a name="killfeed-settings"></a>

### Configuración para Killfeed (administrador)

| Comando | Descripción |
|---------|-------------|
| `/settings view` |  Consulta la configuración de tu servidor en la base de datos de Legion.|
| `/settings admin roles` |  Agregar permiso de killfeed a un rol de discordia desde una lista de permisos (Administrador)|
| `/settings linked role` |  Rol que se asigna a los miembros cuando vinculan su cuenta|
| `/settings feeds clean` |  Habilitar/deshabilitar mensajes de purga para estado, mapas de calor, tablas de clasificación|
| `/settings economy` |  Todos los ajustes de economía excepto los contratos |
| `/settings bounty` |  Asigne a sus servidores la cantidad de recompensa predeterminada (necesaria para habilitar el canal de recompensas)|
| `/settings plon` |  Habilitar/deshabilitar el uso del  comando `/plon` por parte de los jugadores|
| `/settings set_plon_prefix` |  Cambiar el prefijo al recuento de canales de voz en línea de los jugadores|
| `/logs autofeed` |  Asignar canal de registros de descarga automática|

<a name="server-styling"></a>

### Estilo

| Comando | Descripción |
|---------|-------------|
| `/legion colours view` | Mira qué colores tenemos disponibles para incrustaciones |
| `/legion colours assign` | Asignar color de incrustación para que se muestre en las incrustaciones donde no haya un color de incrustación predefinido|
| `/settings add logo` | Agregue o elimine un logotipo a través de una URL para que un servidor seleccionado se muestre en las incrustaciones donde sea que haya una ranura de imagen de repuesto disponible|
| `/settings locations` | Configuración de ubicación para varios feeds *muchas opciones* (Administrador)|

<a name="server-naming"></a>

### Opciones de cambio de nombre (administrador)

| Comando | Descripción |
|---------|-------------|
| `/settings rename` | Cambiar el nombre del servidor en el killfeed|
| `/server details edit` | Cambiar el nombre/descripción del servidor|
| `/server details view` | Ver el nombre y la descripción del servidor + otros detalles |

<a name="scheduler"></a>

### Programador (solo funciona con daños)

| Comando | Descripción |
|---------|-------------|
| `/schedule server restarts` | Programe reinicios automatizados del servidor a través de un bot. (WIP)|
| `/schedule damage cancel` | Cancelar el programador automático de daños base (Admin)|
| `/schedule damage enabled` | Establecer el día, la hora y la zona horaria para que se active el daño base (Admin)|
| `/schedule damage disabled` | Establecer el día, la hora y la zona horaria para desactivar el daño base (Admin)|

<a name="pve-autoban"></a>

### Prohibición automática de mapa completo

| Comando | Descripción |
|---------|-------------|
| `/settings mode autoban` | Autoban al matar, Autoban al morir, Sin autoban (admin)|
| `/settings mode ignore` | Gamertags que pueden matar cuando el bloqueo automático está activado (Moderador)|

<a name="shoppi-config"></a>

### Trader/Shoppi (Trader + Moderador + Administrador + Fundador + Propietario) (BUGGED RIGHT NOW)

| Comando | Descripción |
|---------|-------------|
| `/shoppi admin location` | Establecer la ubicación del comerciante para que aparezcan los objetos o desactivarlos para permitir en cualquier lugar|
| `/shoppi admin status` | Ver el estado de Shoppi, pedidos pendientes, etc. |
| `/shoppi config start` | Envía archivos de configuración para el comerciante que llegará pronto|
| `/shoppi config setup` | Configuración de configuración (requiere archivo) y asignación de canales para el comerciante |
| `/shoppi config colour` | Establecer el color de las incrustaciones|
| `/shoppi config restarts` | Establecer el tiempo entre reinicios y si el bot se reinicia o no|

<a name="types-editing"></a>

### Types.xml Edición de archivos

| Comando | Descripción |
|---------|-------------|
| `/types local validate` | Validar archivo XML local (archivo local, no en el servidor)|
| `/types local boost` | Aumento masivo de todos los nominales y minutos a 'x' cantidad, por ejemplo, aumente de 100 a 1000 (archivo local, no en el servidor)|
| `/types local edit` | Edición masiva de archivos de Types.XML locales por categoría, etiqueta, uso o valor. (Archivo local, no en el servidor)|
| `/types server boost` | Aumento masivo de todos los nominales y minutos a 'x' cantidad, por ejemplo, aumento de 100 a 1000 (código de servidor en vivo)|
| `/updates` | Compara tus archivos con la última versión de github y obtén una lista de los elementos que faltan de tus archivos (útil para las actualizaciones)|

---

<a name="staff"></a>

### Personal

| Comando | Descripción |
|---------|-------------|
| `/admin getid` | Obtener el ID de un miembro (generalmente se usa para desarrolladores)|
| `/admin search` | Buscar un gamertag o un miembro|
| `/admin plocs` | Ubicaciones actuales de los jugadores en línea|
| `/admin force link` | Forzar el enlace de la discordia de alguien a su gamertag |
| `/admin force unlink` | Forzar la desvinculación de un discord de un miembro de su gamertag |
| `/base damage` | Active/desactive los daños en la base y el contenedor en su servidor |
| `/car_wipe` | Este comando hace un borrado del coche, el servidor se reinicia dos veces|
| `/last locations` | Últimas 20 ubicaciones para un gamertag|
| `/legion embed` | Enviar un mensaje en un archivo incrustado (debe tener menos de 4000 caracteres)|
| `/logs download current` | Descargar archivo de registro actual|
| `/logs download kills` | Descargar el archivo de registro actual de solo muertes|
| `/logs download all` | Descargar todos los archivos de registro|
| `/status` | Obtener el último reinicio y el estado de todos los servidores |

<a name="economy"></a>

### Economía

| Comando | Descripción |
|---------|-------------|
| `/economy amoney user` | Permite a un administrador dar o quitar dinero de la cuenta de un usuario.|
| `/economy amoney all` | Permite a un administrador dar o quitar dinero de todas las cuentas vinculadas.|
| `/economy amoney reset` | Permite a un administrador borrar dinero.|
| `/economy amoney default` | Permite a un administrador asignar saldos predeterminados.|

<a name="file-editing"></a>

### Edición de archivos

| Comando | Descripción |
|---------|-------------|
| `/gameplay edit` | Edita tu archivo de cfggameplay.json para tu servidor seleccionado (Agregar o Eliminar) Archivos de generación de engranaje/generador de objetos en el archivo cfggameplay.json|
| `/admin spawner add` | Agregue elementos para generar a través de Events.xml y CfgEventSpawns.xml|
| `/admin spawner remove` | Eliminar objetos de la generación a través de Events.xml y CfgEventSpawns.xml|
| `/generate teleports` | Coloque 2 elementos separados donde desee que esté la ubicación de teletransporte y la ubicación segura|
| `/generate qrcode` | Proporcione una URL, coordenadas y seleccione la orientación de su brújula para obtener un código QR escaneable en el juego.|

<a name="nitrado-interface"></a>

### Interfaz web de Nitrado

| Comando | Descripción |
|---------|-------------|
| `/webinterface update` | Opciones de actualización en la interfaz web de Nitrado |
| `/webinterface tasks list` | Visualiza tus servidores Tareas automatizadas gestionadas por Nitrado|
| `/webinterface tasks add` | Agregue tareas automatizadas manejadas por Nitrado|
| `/webinterface tasks delete` | Elimine las tareas automatizadas manejadas por Nitrado de su servidor|
| `/webinterface upload` | Cargue el archivo en la carpeta de su servidor |
| `/webinterface download` | Descargue el archivo desde cualquier carpeta de su servidor |
| `/legion restart` | Reinicia tu servidor|
| `/legion stop` | Detenga su servidor |
| `/legion remove` | Eliminar archivo de detención/reinicio|
| `/legion restartloop` | Rompe un bucle de reinicio para tu servidor|

<a name="base-radar-admin"></a>

### Radar base

| Comando | Descripción |
|---------|-------------|
| `/base radar add` | Cree un radar base para el servidor seleccionado |
| `/base radar edit` | Edite un radar base para el servidor seleccionado|
| `/base radar delete` | Eliminar un radar base del servidor seleccionado |
| `/base radar list` | Liste los radares base para su servidor seleccionado |

<a name="shoppi"></a>

### Comerciante/Shoppi

| Comando | Descripción |
|---------|-------------|
| `/shoppi mode` | Habilitar/Deshabilitar el uso de Shoppi Auto Trader|
| `/shoppi items` | Envía detalles de artículos, accesorios, munición, cargadores|
| `/shoppi pricing` | Envía precios al canal de comerciantes|

<a name="heatmaps"></a>

### Mapas de calor

| Comando | Descripción |
|---------|-------------|
| `/heatmap Kills` |  Mapa de calor de las muertes PVP |
| `/heatmap Damage` |  Mapa de calor de daño JcJ|
| `/heatmap Locations` |  Mapa de calor de las ubicaciones de los jugadores |
| `/heatmap Pinmap` |  Mapa preciso de las ubicaciones de los jugadores |
| `/heatmap Nitrado Usage` |  Uso de CPU/RAM|

---

### Guardián (+Moderador +Propietario +Fundador)

<a name="gatekeeper"></a>

### Miscelánea

| Comando | Descripción |
|---------|-------------|
| `/add info_whitelist` | No se proporciona descripción.|
| `/add upload_whitelist` | Cargue un archivo para agregar gamertags a la lista blanca |
| `/remove rebuild_whitelist` | Reconstruir lista blanca|

<a name="banning"></a>

### Prohibición

| Comando | Descripción |
|---------|-------------|
| `/add ban` | Prohibir gamertag/gamertags|
| `/remove ban` | Anular la prohibición de gamertag/gamertags|
| `/view bans` | Ver lista de baneos|

<a name="whitelisting"></a>

### Lista blanca

| Comando | Descripción |
|---------|-------------|
| `/add whitelist` | Lista blanca gamertag/gamertags|
| `/remove whitelist` | Eliminar la lista blanca de gamertags/gamertags|
| `/view whitelist` | Ver lista blanca|

<a name="priority"></a>

### Prioridad

| Comando | Descripción |
|---------|-------------|
| `/add priority` | Priorizar gamertag/gamertags|
| `/remove priority` | Gamertag/gamertags sin prioridad|
| `/view priority` | Ver lista de prioridades|

---

<a name="general"></a>

### General (No se necesitan permanentes)

| Comando | Descripción |
|---------|-------------|
| `/subscribe` | Precio de suscripción premium de Legion Killfeed |
| `/help` | Seleccione una categoría para ver los comandos de ayuda|
| `/info` | Información del bot|
| `/killfeed advert` | Anuncio de Legion Killfeed|
| `/killfeed support` | Recibe una invitación de discordia al discord de soporte de Legion Killfeed|
| `/bug` | Enviar un informe de error a los desarrolladores|
| `/fight` | Desafía a un usuario a una pelea, el perdedor será agotado.|
| `/godmode` | Un falso comando de 'Modo Dios' para los lols|
| `/plon` | Jugadores en línea (la respuesta es lenta para mayor precisión)|
| `/locate` | Jugador vinculado por DM su última ubicación registrada|
| `/last restart` | Obtén el último reinicio, el próximo reinicio y los jugadores actuales en línea |

<a name="stats"></a>

### Estadísticas

| Comando | Descripción |
|---------|-------------|
| `/global` | Tablas de clasificación mundiales|
| `/leaderboard` | Tabla de clasificación del servidor |
| `/link` | Vincula tu discordia a tu gamertag|
| `/unlink` | Desvincula tu discordia de tu gamertag|
| `/stats` | Obtén estadísticas de tu servidor seleccionado |
| `/mine` | Obtén estadísticas de tu servidor seleccionado |

<a name="submit"></a>

### Envíos

| Comando | Descripción |
|---------|-------------|
| `/legion submit suggestion` | Envía una sugerencia/solicitud de característica a la discordia de Legion|
| `/legion submit roast` | Envía `Death Roasts` por insultos de víctima a la discordia de Legion |

<a name="trader"></a>

### Shoppi/Trader (Comandos del jugador) BUGGED AHORA MISMO

| Comando | Descripción |
|---------|-------------|
| `/shoppi cart add` | Agregar artículos al carrito antes de pagar |
| `/shoppi cart clear` | Eliminar artículos/artículos del carrito antes de finalizar la compra |
| `/shoppi cart view` | Ver artículos en el carrito antes de pagar |
| `/shoppi cart checkout` | Pago con carrito (Pay & Upload json)|
| `/shoppi delivery` | Establecer coordenadas para los objetos que van a aparecer|

<a name="base-ignore"></a>

### Ignorar la base (Propietario de la base y moderadores+)

| Comando | Descripción |
|---------|-------------|
| `/base ignore add` | Agregar un gamertag a la lista de ignorados del radar base|
| `/base ignore remove` | Eliminar un gamertag de la lista de ignorados del radar base|
| `/base ignore info` | Enumere la información del radar base del radar base de su canal actual.|

<a name="money"></a>

### Dinero (Debe estar en el canal económico)

| Comando | Descripción |
|---------|-------------|
| `/economy help` | Vea la lista de comandos y una breve descripción.|
| `/economy leaderboard` | Tabla de posiciones de Economy (solo miembros vinculados)|

<a name="banking"></a>

### Banca (Miembros Vinculados)

| Comando | Descripción |
|---------|-------------|
| `/pay` | Pagar a alguien (debe haber jugado en el servidor)|
| `/withdraw` | Retira dinero del banco de tu servidor relacionado|
| `/deposit` | Deposita dinero en tu banco |
| `/bal` | Revisa tu saldo|

<a name="earning"></a>

### Ganando (Miembros vinculados)

| Comando | Descripción |
|---------|-------------|
| `/daily` | Reclama tu recompensa diaria |
| `/fish` | Ir a pescar para ganar dinero |
| `/work` | Trabajar para ganar dinero |
| `/rob` | Roba hasta el 50 por ciento de dinero en efectivo de otro usuario |

<a name="gambling"></a>

### Juegos de azar (miembros vinculados)

| Comando | Descripción |
|---------|-------------|
| `/slots` | Jugar a las tragamonedas|
| `/roulette` | Jugar un juego de ruleta |
| `/rps` | Juega un juego de piedra-papel-tijera |
| `/blackjack` | Juega una partida de blackjack |
| `/diceroll` | Juega un juego de tiradas de dados|

<a name="bounties"></a>

### Recompensas (Debe estar en el canal económico)

| Comando | Descripción |
|---------|-------------|
| `/bounty add` | Añadir una recompensa a alguien|
| `/bounty view` | Ver la lista de recompensas de los servidores|
| `/bounty pay` | Paga una recompensa, ya sea tuya o de otra persona|

---

### <a name="faqs">FAQs Preguntas Frecuentes</a>

---

**P: ¿Cómo configuro el bot?**<br>
**A: [#! !️ instrucciones!!️](https://discord.com/channels/1122399232414990438/1296259339220287529) tiene los pasos exactos descritos en 7 idiomas y enlaces a los lugares apropiados**

> [!NOTE]
> Por favor, no abras un ticket para preguntar cómo configurarlo, a menos que tengas problemas

> [!WARNING]
> Abrir un ticket y no decir nada te dará un tiempo de espera de una semana.

> [!CAUTION]
> El personal que haga ping en los tickets será recibido con enojo, ya estamos en el ticket, responderemos cuando podamos.
---

**P: ¿Hay un comerciante?**<br>
**R: Hay un error con esta función que causa un error, se está corrigiendo, pero es una función codificada muy complejamente, por lo que está llevando algún tiempo resolver el problema, mientras tanto tenemos soluciones alternativas que los administradores pueden hacer:**

> [!NOTE]
> `/admin spawner add selection: xcoord: ycoord: zcoord: item: lifetime: eventname: nominal: maxamount: minamount: restock:` <sub>es construir un evento a través de discord directamente en tus archivos</sub>
> `/admin spawer remove eventname:EXACT EVENT NAME`  <sub>para eliminarlo de tus archivos</sub>

> [!NOTE]
> `/webinterface upload file: folder:` <sub>para cargar un archivo json personalizado en su servidor<sub>
>
> `/gameplay edit choice: option: filename:` <sub>para agregar el nuevo archivo json al ObjectSpawnerArr en cfggameplay.json<sub>
---

**P: ¿Qué características tiene Legion Killfeed?**<br>
**R: Todavía no hay una lista completa de características, pero la mayoría de ellas se enumeran en [#features](https://discord.com/channels/1122399232414990438/1130522659017465966)**

- Tenemos la mayoría de las características que tienen todos los competidores
- Tenemos más de 150 comandos de discordia

> [!NOTE]
> Nuestro panel de control está actualmente en desarrollo
---

**P: ¿Hay un programador?**<br>
**A: Va a haber uno que ayudará a resolver el problema con el comerciante**
> [!WARNING]
> Actualmente, cualquier comando del programador que se muestre en discordia no funcionará hasta que se complete.
---

**P: ¿Siento que la alimentación de muertes está siendo lenta?**<br>
**A: El killfeed solo se retrasa porque Nitrado tarda en actualizar los registros, comprobamos si hay nuevos registros cada 4-7 minutos, lo que se muestra en [#killfeed-loop](https://discord.com/channels/1122399232414990438/1122435730271113258) (canal sólo visible para los suscriptores y su personal)**

> [!NOTE]
> Si han pasado más de 15 minutos desde que se publicó un mensaje en ese canal, comuníquenoslo y los retrasos se investigarán de inmediato si un desarrollador está en línea.
---

**P: ¿Por qué Soul es un imbécil/grosero/un imbécil?**<br>
**R: Hay muchas razones por las que podrías "pensar" que  Soul está siendo un imbécil, no tiene la intención de sonar como un idiota o parecer grosero (la mayoría de las veces).**

- Es australiano, así es como hablan la mayoría de los australianos
- Es directo y crudo/sin filtros.

> [!NOTE]
> Si está depurando un problema mientras te responde, también está comprobando:
>
> - el archivo de registro del bot
> - el uso del comando
> - la base de datos y
> - el código
> - todo a la vez, debido a esto a menudo su velocidad de respuesta es vista como grosera

> [!CAUTION]
> Él maldice, es un adulto, supéralo, no está insultando a nadie, está usando palabrotas para expresar frustración o molestia

> [!WARNING]
> tiene TDAH, la mayoría de las personas con TDAH tienen problemas para comunicarse correctamente y, a menudo, tienen problemas para:
>
> - entender lo que dicen los demás
> - Recordar detalles
> - Comprender los matices sociales
> - Organizar los pensamientos
> - Mantenerse concentrado en la tarea durante las conversaciones
>
---

**P: Mi servidor se quedó sin tiempo, ¿cómo vuelvo a activar el killfeed para él?**<br>
**A: Actualmente, necesita hacer `think` y luego `think` para volver a activarlo**

> [!NOTE]
> El  comando `/setup token` ya no lo volverá a agregar, ya que se abusó de él para evitar el pago de la suscripción.
---

**P: ¿Por qué uno de mis miembros está en la lista negra del bot?**<br>
**R: Puede haber una serie de razones, la mayoría de las personas incluidas en la lista negra tienen;**

- Hizo amenazas hacia el personal aquí
- Hizo amenazas hacia miembros del personal, miembros de la familia.
- Han sido sorprendidos usando dispositivos de trampa para aumentar sus estadísticas (como un cronus)
- Usaron el killfeed y luego, al final de sus suscripciones, solicitaron un reembolso a través de PayPal
- Violó nuestros [ToS](https://killfeed.co/legal#terms-of-service).

> [!CAUTION]
> Estas personas nunca volverán a tener acceso a nuestros servicios, es su culpa y no se harán concesiones.
---

**P: ¿Por qué me dice que me suscriba si ya lo he hecho?**<br>
**R: Hay múltiples razones por las que podría recibir este mensaje, verifique todo lo siguiente antes de abrir un ticket.**

- ¿Tu cuenta de discordia está vinculada a tu cuenta de ko-fi?
  - Si no, enlázalo [aquí](https://ko-fi.com/Discord/Settings)
- ¿Eras miembro de la discordia en el momento de suscribirte o antes de intentar usar el token?
  - Si no lo estabas, abre un ticket [aquí](https://discord.com/channels/1122399232414990438/1138583694517489764) y pídele a un desarrollador que verifique tu activación

> [!NOTE]
> Si todo está activo pero aún recibe el error, como por ejemplo, de un comando, podría ser que no esté en el canal asignado para esos comandos, el mensaje de suscripción es una respuesta de reserva en algunos comandos, los estamos actualizando para que sean precisos para el error.
---

**P: ¿Cómo configuro el sistema de tickets?**<br>
**A: El sistema de tickets se elimina automáticamente si no está completamente configurado correctamente, una vez que haya hecho:**

- `/setup activate` & `/setup activate` y `/setup activate` que haces `/setup activate`
>
> - El bot creará un:
> - categoría
> - Canal de tickets
> - Canal de archivo

> [!NOTE]
>
> - Panel de tickets es el mensaje que se utiliza para abrir tickets
> - El primer mensaje en el ticket es el Panel de Bienvenida

![ticket-system.png](https://i.postimg.cc/tCvbTtQY/ticket-system.png)

> [!NOTE]
> Cuando se abren son solo hilos privados
> Se hace ping al rol de ticket, lo que agrega el personal al subproceso privado
> Solo los administradores y el propietario pueden agregar personas a un ticket, pero para hacerlo solo tienes que hacer ping a alguien y se agregarán

> [!CAUTION]
> Al hacer ping a un rol, se agregarán todos los miembros con el rol al ticket

---

**P: ¿Qué es un killfeed en DayZ?**<br>
**R:** Killfeed es una función que rastrea y muestra las muertes, muertes y otros eventos importantes del juego de los jugadores en tiempo semi-real. Los killfeeds se usan comúnmente en los servidores de DayZ para proporcionar a los jugadores información sobre actividades relacionadas con el combate.

---

**P: ¿Por qué debería usar un killfeed para mi servidor DayZ?**<br>
**R:** Usar un killfeed como [Legion Killfeed](https://killfeed.co) tiene muchos beneficios como:

> - Mejora la experiencia del jugador
> - Mejorar la gestión del servidor
> - Ayuda a los administradores a monitorear las actividades en el juego
> - Permite a los jugadores realizar un seguimiento de su rendimiento

---

**P: ¿En qué se diferencia Legion Killfeed de otros killfeeds?**<br>
**R:** Legion Killfeed, disponible en [Killfeed.co](https://killfeed.co), es el killfeed más avanzado y fiable para los servidores DayZ. Algunas de sus características clave incluyen:

- Actualizaciones casi en tiempo real
- Estilo de incrustación personalizable
- Características únicas y geniales
- Integración perfecta con Discord
- Sistema de tickets incorporado
- Soporte de expertos
- Mucho más

Lo que lo convierte en la mejor opción para las comunidades de PS4/PS5 y Xbox DayZ, como se puede ver en las legítimas [Reseñas de Trustpilot](https://www.trustpilot.com/review/killfeed.co).

---

**P: ¿Puedo personalizar los eventos registrados por Legion Killfeed?**<br>
**R:** Sí, [Legion Killfeed](https://killfeed.co) es altamente personalizable. Puede configurar qué eventos se rastrean, como:

- Asesinatos
- Fallecimientos
- Teletransportes
- inconsciente/consciente
- Conexión
- y acumula más alimentos

Además, puedes personalizar las incrustaciones de killfeed con el logotipo de tu servidor y el color de tu incrustación.

---

**P: ¿Cómo configuro Legion Killfeed en mi servidor DayZ?**<br>
**R:** La configuración de [Legion Killfeed](https://killfeed.co) está programada de antemano para ser extremadamente sencilla siempre y cuando se sigan los pasos. Después de suscribirse al servicio y vincular su cuenta de discordia a su [cuenta de Ko-Fi] (<https://ko-fi.com/Discord/Settings>), el bot de discordia de Ko-Fi le agregará un papel en [Discord de Legion] (<https://discord.gg/LegionKillfeed>) que será detectado por **Legion** que activará el `/setup new` para tu cuenta y recibirás un DM con una guía de configuración detallada. El proceso de configuración es sencillo, son solo dos comandos y el bot hace la mayor parte del trabajo.

> [!CAUTION]
> Debes asegurarte de vincular absolutamente, al 100% tu [cuenta de discordia a tu cuenta de Ko-Fi](https://ko-fi.com/Discord/Settings), este paso se pasa por alto con frecuencia.
> <sub>Si necesitas ayuda, ¡abre un ticket!</sub>

---

**P: ¿Legion borra algo?**<br>
**R:** ¡Absolutamente no! [Legion Killfeed](https://killfeed.co) está diseñado solo para crear canales, los únicos mensajes que elimina son los suyos propios y eso es solo para reducir el spam. Legion no puede acceder a los mensajes ya que no tiene [intenciones de mensaje](https://support-dev.discord.com/hc/en-us/articles/4404772028055-Message-Content-Privileged-Intent-FAQ) habilitado, sin esas intenciones nuestro bot solo ve a los miembros, lo cual es necesario para vincular, asignar administrador, agregar roles, etc.

---

**P: ¿Puedo usar Legion Killfeed con otros bots y herramientas de DayZ?**<br>
**R:** Sí, [Legion Killfeed](https://killfeed.co) no puede afectar a otro bot de ninguna manera.

---

**P: ¿Legion Killfeed afecta al rendimiento del servidor?**<br>
**A:** No, [Legion Killfeed](https://killfeed.co) pasa menos de 5 segundos conectado a su servidor al descargar registros, todo es manejado por el bot una vez que se recuperan los registros, excepto los comandos de administración del servidor Nitrado (por supuesto, tienen que conectarse al servidor).

---

**P: ¿Con qué frecuencia actualiza Legion Killfeed sus características?**<br>
**R:** [Legion Killfeed](https://killfeed.co) se actualiza continuamente con nuevas características y mejoras. El equipo de desarrollo publica regularmente actualizaciones basadas en los comentarios de la comunidad para garantizar que el killfeed siga siendo la mejor opción para los servidores DayZ, Soul trabaja día y noche actualizando el código y el sitio web.

---

**P: ¿Cómo me pongo en contacto con el servicio de asistencia de Legion Killfeed?**<br>
**R:** Si necesitas ayuda con [Legion Killfeed](https://killfeed.co), puedes ponerte en contacto con el equipo de soporte a través del [servidor de Discord](https://discord.gg/LegionKillfeed). El equipo de soporte es receptivo y está listo para ayudarlo con cualquier pregunta o problema que pueda tener.

---

**P: ¿Puedo probar Legion Killfeed antes de suscribirme?**<br>
**A:** <sub>'Solo cuesta $ 7 USD / mes para hasta 10 servidores por cuenta de Nitrado < / sub>

Actualmente, [Legion Killfeed](https://killfeed.co) ofrece servicios basados en suscripción. Sin embargo, el precio asequible y las características mejor calificadas lo convierten en una inversión que vale la pena para cualquier propietario de servidor DayZ que busque mejorar su servidor con el killfeed más confiable y útil, por el bajo precio de un café.

---

**P: ¿Cuáles son los beneficios de usar Legion Killfeed en comparación con las alternativas gratuitas?**<br>
**R:** Los killfeeds gratuitos pueden ofrecer una funcionalidad básica, pero los killfeeds gratuitos tienen un mayor riesgo (e historial) de vender tus datos a terceros.

Mientras que [Legion Killfeed](https://killfeed.co) proporciona un conjunto completo de características que incluyen:

- Actualizaciones en tiempo semi-real
- Alta personalización
- Soporte transparente y honesto

combinado con:

- Su fiabilidad
- Integración experta con Nitrado
- Asequibilidad
- Seguimiento global del servidor
- y montones más

Cuando se trata de eso, Legion es la opción preferida para las comunidades serias de servidores DayZ.

---

**P: ¿Cómo maneja Legion Killfeed la privacidad de los datos?**<br>
**A:** [Legion Killfeed](https://killfeed.co) prioriza la privacidad y la seguridad de los datos. Legion no almacena datos personales más allá de lo necesario para que el servicio funcione. Además, toda la transmisión de datos está protegida con cifrado estándar de la industria, obtenga más información leyendo nuestra [Política de privacidad](https://killfeed.co/legal#privacy-policy).

---

**P: ¿Puedo usar Legion Killfeed en varios servidores con una sola suscripción?**<br>
**R:** Sí, [Legion Killfeed](https://killfeed.co) ofrece hasta 10 servidores por cuenta de Nitrado (el tamaño de la ranura no importa), sin planes de suscripción restrictivos, siempre te permitimos usar el killfeed en múltiples servidores.

---

**P: ¿Hay una comunidad en torno a Legion Killfeed?**<br>
**R:** Sí, [Legion Killfeed](https://killfeed.co) tiene una comunidad activa de propietarios de servidores DayZ y una dedicación a los jugadores de la tabla de clasificación global. Puedes unirte a la comunidad a través del [Servidor de Discord](https://discord.gg/LegionKillfeed), donde puedes compartir consejos, solicitar funciones, encontrar servidores y obtener ayuda de otros usuarios.

---

![Logotipo de Legion Killfeed](https://killfeed.co/a/i/LK.gif) [![ LegionKillfeed](https://killfeed.co/a/i/lkb.png)](https://killfeed.co)
