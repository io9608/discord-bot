# Discord Bot

Este bot de Discord está diseñado para gestionar un canal de Discord. Incluye funcionalidades de bienvenida a nuevos miembros, asignación automática de roles y moderación básica en canales.

## Características

- **Bienvenida a nuevos miembros**: Envía un mensaje de bienvenida personalizado en un canal específico cuando un usuario se une al servidor.
- **Asignación automática de roles**: Asigna un rol específico a los nuevos miembros al unirse.
- **Moderación básica**: Elimina mensajes que contengan palabras prohibidas y registra acciones de moderación.

## Configuración

1. Crea una aplicación de bot en el [Portal de Desarrolladores de Discord](https://discord.com/developers/applications).
2. Para habilitar intents privilegiados (necesarios para funcionalidades completas), agrega una política de privacidad y términos de servicio en la sección "General Information" de tu aplicación. Usa los archivos `privacy_policy.md` y `terms_of_service.md` incluidos.
3. En la sección "Bot", habilita los "Privileged Gateway Intents":
   - Server Members Intent
   - Message Content Intent
4. Copia el token del bot.
5. Genera el enlace de invitación: Ve a "OAuth2" > "URL Generator", selecciona "bot" y permisos: Manage Roles, Send Messages, Read Message History, Manage Messages, etc. Copia el enlace y úsalo para invitar al bot.
6. Copia `.env.example` a `.env` y rellena los valores:
   - `DISCORD_BOT_TOKEN`: Tu token de bot.
   - `GUILD_ID`: ID de tu servidor (guild).
   - `ROLE_ID`: ID del rol a asignar a nuevos miembros.
   - `WELCOME_CHANNEL_ID`: ID del canal para mensajes de bienvenida.
   - `MODERATION_LOG_CHANNEL_ID`: ID del canal para logs de moderación (opcional).

## Instalación y Ejecución

1. Crea un entorno virtual: `python -m venv venv`
2. Activa el entorno: `source venv/bin/activate` (Linux/Mac) o `venv\Scripts\activate` (Windows)
3. Instala dependencias: `pip install -r requirements.txt`
4. Ejecuta el bot: `python bot.py`

## Personalización

- Edita `config.py` para cambiar mensajes, listas de palabras prohibidas, etc.
- Agrega más funcionalidades extendiendo `bot.py` con nuevos eventos o comandos.

## Notas

- Asegúrate de que el bot tenga permisos suficientes en tu servidor.
- Las IDs se pueden obtener habilitando el modo desarrollador en Discord y haciendo clic derecho en servidores/canales/roles.
