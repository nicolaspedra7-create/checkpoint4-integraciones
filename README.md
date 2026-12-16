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

![Credentials](credenciales.png)

## Permisos (mínimo privilegio)
- Slack: solo permiso para publicar mensajes en el canal.
- HubSpot: solo lectura y escritura de contactos.
- Gmail: solo lectura de mails y creación de borradores, sin envío.

## Pruebas realizadas
- Mail de contacto existente: sale por la rama "existe", se crea el borrador y se avisa en Slack.
- Mail con asunto "Out of office": cortado por el IF, no llega a HubSpot ni a Slack.
- Remitente nuevo: se crea el contacto antes del borrador.

## Cómo importar
En n8n: Workflows > Import from file > `checkpoint4_nicolas_pedra.json`. Hay que reconectar las credenciales propias.
