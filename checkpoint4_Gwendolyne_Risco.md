# **<mark>Integraciones Avanzadas e Interconexión de Sistemas</mark>** 

**Proyecto:** Asistente de la Clínica Viva Salud 

## **1. Objetivo** 

El asistente recibe correos de pacientes, redacta una respuesta con IA, registra o actualiza al contacto en el CRM y avisa al equipo por Slack. Nada se envía sin aprobación humana: la respuesta queda como borrador en Gmail. 

|Rol|Herramienta|Uso en el flujo|
|---|---|---|
|Casilla de correo|Gmail|Gmail Trigger de entrada|
|||y salida solo con Create|
|||Draft|
|CRM|HubSpot CRM|Look up del contacto y|
|||luego Update o Create|
|Canal del equipo|Slack|Aviso con texto limpio|



## **2. Flujo en n8n** 



<!-- Start of picture text -->
Descartar (sinemail<br>で<br>1. ¿Es auto-reply?<br><!-- End of picture text -->

Gmail Trigger -> 1. IF auto – reply (Si o No) -> AI Agent -> 4. Set limpia/valida -> ¿email valido? -> 2. Look up HubSpot -> ¿existe? -> Update o Create -> 3. Create Draft -> Set de limpieza -> Slack 

Detallo los cuatro controles de la consigna: 

|Nodo|Configuración||¿Què evita?|
|---|---|---|---|
|1.<br>¿Es auto -<br>reply?|IF con condiciones<br>mayúsculas.<br>Asunto<br>Automatic<br>reply,<br>Undeliberable, Respu<br>Fuera de la oficina; re<br>@, noreply@ o mailer<br>termina en un Descarta|OR, sin distinguir<br> <br>con<br>Auto-reply,<br>Out<br>of<br>office,<br>esta automática o<br>mitente con no-reply<br>-deamon, Si cumple,<br>r.|Bucle infinito de auto<br>– respuestas.|
|2.<br>Look up<br>contacto<br>(HubSpot)|Búsqueda por email<br>¿contacto existe?: Si v<br>Create.|antes de crear. IF<br>a a Update y No va a|Error 409 (contactos<br>duplicados)|



|3.<br>Crear|Operación Create Draft, con destinatario y|Envío sin aprobación|
|---|---|---|
|borrador(Gmail)|asunto <<Re:...>>. No se usa Send.|(Human in the loop)|
|4.<br>Limpiar y<br>validar payload|Set que deja solo email, nombre, asunto,<br>threadid y respuesta. Un IF comprueba que el<br>email no este vacioycontenga <<@>>.|Error 400 (playload<br>mal formado)|



## **3. Conexión segura y mínimo privilegio** 

|Herramienta|Permisos|Operaciones|
|---|---|---|
|Gmail|Leer mensajesycrear borradores|Trigger,Create Draft(nunca Send)|
|HubSpot|crm.objects.contacts.read<br>y|Search, Upsert|
||crm.objects.contacts.write||
|Slack|Chat: write en un solo canal|Post message|



## Credenciales 



<!-- Start of picture text -->
Overview Create credential<br>All the workflows, credentials and data tables you have access to<br>Prod. executions Failed prod. executions Failure rate Time saved Run time (avg.)<br>0 0 0% ① 0s<br>Workflows Agents Previe Credentials Executions Variables Data tables<br>Search credentials... Sort by last updated<br>Gmail OAuth2 API | Last updated 58 minutes ago | Created 25 OctoberGmail account é 12 8 Personal<br>Slack APi | Last updated 1 hour ago | Created 9 DecemberSlack account 8 Personal<br>HubSpot Service Key | Last updated 1 hour ago | Created 9 DecemberHubSpot Service Key account º Personal<br><!-- End of picture text -->

## Canal creado en Slack 



<!-- Start of picture text -->
n8n Clinica ☆ #todo-n8n-clinica<br>Obtén un 50 % de descuento en los planes de pago Agregar canvas<br>TOaos estall aqur ell # tuuu"nom"cIIIica<br> Juntas Comparte anuncios y noticias acerca de la empresa, eventos próximos o compañeros de trabajo que merecen un reconocimiento. ★<br> Sesiones de agentes<br>Agregar el manual Personaliza un<br> Canales<br># informal<br># nuevo-canal<br># todo-nBn-clinica<br>+ Agregar canales<br>Mensajes directos<br> Gwendolyne Aracelle Risco Valdez túù<br>+ Invitar a personas<br> Aplicaciones<br>n8n Clinica Bot<br> Slack<br>Google Calendar<br>AGoogle Drive<br>+ Conectar aplicaciones<br>| Asunto: Consulta de cita | CRM: contacto creado | Borrador listo para revisión humana.<br>Automoted with this nÜn workflow<br>5 tareas restantes Enviar un mensaje a #todo-nBn-clinica<br>Configura tu primer canal + Aa ∈ @<br><!-- End of picture text -->

Usuario creado en HubSpot 



<!-- Start of picture text -->
Contactos<br>Coritos<br>Propietario del contacto Empresa principal Ültima actividad<br>Sin propieterio<br>Sin propietario Hoy a la(s) 20:30 GMT-5<br>Sin propietario HubSpot Hoy a la(s) 20:30 GMT-5<br>Correo recibido en la pestaña Borrador<br>M Gmail incdraft ×=<br>Consulta de citaecbidos 区<br>wendolyne 21/13 (hace 50 mins<br>品<br>Etiquetas<br>Gracies por su n sted a le brevedad pera confimar la disponibilidad de citas en Pediatria.<br>inica Viva Salud.<br><!-- End of picture text -->



<!-- Start of picture text -->
Correo con asunto "Out of office"<br>1. ¿Es auto-reply?<br><!-- End of picture text -->

