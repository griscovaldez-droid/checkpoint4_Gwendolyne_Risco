[checkpoint4_Gwendolyne_Risco (2).md](https://github.com/user-attachments/files/36136020/checkpoint4_Gwendolyne_Risco.2.md)
## Integraciones Avanzadas e Interconexión de Sistemas

Proyecto: Asistente de la Clínica Viva Salud

## 1. Objetivo

El asistente recibe correos de pacientes, redacta una respuesta con IA, registra o actualiza al contacto en el CRM y avisa al equipo por Slack. Nada se envía sin aprobación humana: la respuesta queda como borrador en Gmail.

| Rol | Herramienta | Uso en el flujo |
| --- | --- | --- |
| Casilla de correo | Gmail | Gmail Trigger de entrada y salida solo con Create Draft |
| CRM | HubSpot CRM | Look up del contacto y luego Update o Create |
| Canal del equipo | Slack | Aviso con texto limpio |

## 2. Flujo en n8n

Gmail Trigger -> 1. IF auto – reply (Si o No) -> AI Agent -> 4. Set limpia/valida -> ¿email valido? -> 2. Look up HubSpot -> ¿existe? -> Update o Create -> 3. Create Draft -> Set de limpieza -> Slack

Detallo los cuatro controles de la consigna:

| Nodo | Configuración | ¿Què evita? |
| --- | --- | --- |
| 1. ¿Es auto - reply? | IF con condiciones OR, sin distinguir mayúsculas. Asunto con Auto-reply, Automatic reply, Out of office, Undeliberable, Respuesta automática o Fuera de la oficina; remitente con no-reply @, noreply@ o mailer-deamon, Si cumple, termina en un Descartar. | Bucle infinito de auto – respuestas. |
| 2. Look up contacto (HubSpot) | Búsqueda por email antes de crear. IF ¿contacto existe?: Si va a Update y No va a Create. | Error 409 (contactos duplicados) |


| 3. Crear borrador (Gmail) | Operación Create Draft, con destinatario y asunto <<Re:...>>. No se usa Send. | Envío sin aprobación (Human in the loop) |
| --- | --- | --- |
| 4. Limpiar y validar payload | Set que deja solo email, nombre, asunto, threadid y respuesta. Un IF comprueba que el email no este vacio y contenga << @>>. | Error 400 (playload mal formado) |

## 3. Conexión segura y mínimo privilegio

| Herramienta | Permisos | Operaciones |
| --- | --- | --- |
| Gmail | Leer mensajes y crear borradores | Trigger, Create Draft (nunca Send) |
| HubSpot | crm.objects.contacts.read y crm.objects.contacts.write | Search, Upsert |
| Slack | Chat: write en un solo canal | Post message |

## Credenciales

## Canal creado en Slack

Usuario creado en HubSpot


## Correo recibido en la pestaña Borrador

Correo con asunto "Out of office"
