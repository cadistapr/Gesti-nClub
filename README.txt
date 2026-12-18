GESTIÓN ESCUELA CADISTA — ACTUALIZACIÓN DE ACCESOS INDIVIDUALES
Proyecto Firebase: gestion-escuela-cadista

ARCHIVOS
- index.html: aplicación web actualizada.
- firestore.rules: reglas de seguridad para administrador, perfiles y respuestas individuales.
- firebase.json: configuración de Hosting y Firestore Rules.

CAMBIOS
- Benjamines aparece antes que Administrador.
- Administrador incorpora la pestaña Usuarios.
- El administrador crea una cuenta para cada jugador existente en la plantilla y asigna su contraseña.
- El jugador inicia sesión con su nombre de plantilla y su contraseña.
- Cada jugador solo ve y responde por su propio perfil.
- Cada publicación tiene un identificador nuevo. Cada jugador puede crear una única respuesta por publicación.
- Las contraseñas las gestiona Firebase Authentication; nunca se guardan en Firestore.
- Las respuestas anteriores permanecen en app/respuestas como datos históricos, pero el nuevo sistema usa la colección respuestas con un documento por jugador y publicación.

ANTES DE PUBLICAR
1. En Firebase Authentication > Método de acceso, mantén habilitado Correo electrónico/contraseña.
2. No es necesario usar autenticación anónima para esta versión.
3. Conserva el documento usuarios/{UID} del administrador con rol (string) = admin.
4. Publica primero las reglas nuevas: firebase deploy --only firestore:rules
5. Publica después la aplicación: firebase deploy --only hosting

IMPORTANTE
Las cuentas de jugadores se crean desde la pestaña Administrador > Usuarios. El acceso visible para el jugador es su nombre, pero internamente Firebase Authentication utiliza un identificador de inicio sintético, no un correo real. No se necesita que el jugador tenga correo electrónico.

La respuesta queda bloqueada después de enviarse. Para una nueva asistencia o convocatoria, el administrador debe volver a publicarla; se genera un identificador distinto y se habilita una respuesta nueva.
