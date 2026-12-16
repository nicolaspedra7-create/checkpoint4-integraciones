# Checkpoint 4 - Integraciones

Workflow que recibe mails en Gmail y los procesa contra HubSpot (CRM), Gmail (borrador) y Slack (canal del equipo).

## Flujo
1. **Gmail Trigger**: detecta mails nuevos.
2. **IF anti auto-respuesta**: descarta Auto-reply, Out of office, Undeliverable y remitentes no-reply/noreply. Evita loops de respuestas automáticas.
3. **Edit Fields (Datos del mail)**: deja solo remitente, asunto y texto.
4. **HubSpot Search contacts + IF**: busca al remitente antes de crearlo (Look up before Create), así se evita el error 409 de duplicados.
5. **HubSpot Create contact**: solo si el contacto no existe.
6. **Gmail Create Draft**: crea la respuesta como borrador. No envía nada, una persona la revisa (Human-in-the-loop).
7. **Edit Fields (Preparar Slack)**: arma un payload limpio de 3 campos para evitar el error 400.
8. **Slack Send a message**: avisa al canal del equipo.

## Credenciales
Las tres conexiones usan OAuth2:
<img width="1073" height="349" alt="credenciales png" src="https://github.com/user-attachments/assets/6f93acc9-0d07-498b-a813-eae6cf6f7fd0" />


## Permisos (mínimo privilegio)
- Slack: conexión OAuth2 gestionada por n8n Cloud. El workflow usa únicamente la operación "Send a message" (publicar en un canal), sin leer ni modificar otros datos del workspace.
- HubSpot: conexión OAuth2. El workflow solo busca contactos por email y crea uno si no existe (lectura y escritura de contactos), sin acceder a otros objetos del CRM.
- Gmail: conexión OAuth2. n8n usa un scope amplio de Gmail que no se puede reducir desde la plataforma. El workflow solo lee mails y crea borradores, nunca envía.

## Pruebas realizadas
- Mail de contacto existente: sale por la rama "existe", se crea el borrador y se avisa en Slack.
- Mail con asunto "Out of office": cortado por el IF, no llega a HubSpot ni a Slack.
- Remitente nuevo: se crea el contacto antes del borrador.

## Cómo importar
En n8n: Workflows > Import from file > `checkpoint4_nicolas_pedra.json`. Hay que reconectar las credenciales propias.
