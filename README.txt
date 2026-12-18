GESTIÓN ESCUELA CADISTA - FIREBASE

CONTENIDO
- index.html: aplicación conectada al proyecto gestion-escuela-cadista.
- firestore.rules: reglas de acceso para administrador y respuestas de Benjamines.
- firebase.json: configuración de Firebase Hosting y Firestore Rules.

ANTES DE PUBLICAR
1. En Firebase Authentication > Método de acceso, habilita Correo electrónico/contraseña y Anónimo.
2. En Authentication > Usuarios, confirma el usuario administrador.
3. En Firestore, confirma usuarios/{UID} con rol (string) = admin.
4. En Firestore > Reglas, publica el contenido de firestore.rules.
5. Publica Hosting desde la carpeta que contiene estos archivos (Firebase CLI).

ESTRUCTURA DE DATOS
- app/estado: plantilla, entrenamiento y convocatoria (solo administrador escribe).
- app/respuestas: respuestas Sí/No (usuarios autenticados anónimos o administrador).
- usuarios/{UID}: rol del administrador.

IMPORTANTE
La configuración web de Firebase está incluida en index.html. La apiKey web identifica el proyecto; la seguridad real depende de Authentication y las reglas de Firestore.
