# Gamebling

**Gamebling** es una aplicación web conectada a **Steam** que ayuda a las personas a redescubrir los videojuegos que tienen olvidados, poco jugados o sin estrenar en su propia biblioteca. En lugar de pasar horas decidiendo qué jugar, el usuario vincula su cuenta y gira una **ruleta aleatoria personalizada** donde los juegos con menos horas o que llevan más tiempo sin abrirse tienen más posibilidades de salir, todo acompañado de un sistema social de amigos y rangos humorísticos que van desde **Bolsa de Plástico** hasta **Champion de Plutonio**.

---

## Cómo está planteado el proyecto (paso a paso)

### 1. Organización y separación de tareas (UT5)
1. **Separar la vista de la lógica:** La parte visual (lo que ve el usuario) nunca debe contener reglas de negocio ni consultas a la base de datos.
2. **Dividir por módulos:** Separar el proyecto en responsabilidades claras: gestión de usuarios, conexión con Steam, biblioteca personal, ruleta aleatoria y sistema de amigos.
3. **Usar reglas independientes:** Las normas del juego (como el cálculo de probabilidades de la ruleta o los criterios de rango) se escriben en servicios propios para poder cambiarlas sin romper las pantallas.

### 2. Guardado y seguridad de los datos (UT6)
1. **Guardar en base de datos real:** Sustituir los datos temporales en memoria por **PostgreSQL** para que los usuarios, bibliotecas, estadísticas, amistades y rangos no se pierdan al reiniciar el servidor.
2. **Proteger credenciales:** Guardar contraseñas y claves de forma segura, usando variables de entorno y sin subir nunca datos sensibles al repositorio.
3. **Consultar sin riesgos:** Utilizar parámetros en las búsquedas (mediante Spring Data JPA / Hibernate) para evitar ataques de inyección SQL y garantizar que cada operación se guarde completa o se deshaga si ocurre un fallo.

### 3. Conexión con Steam y comunicación (UT7)
1. **Importar juegos automáticamente:** Conectar el servidor con la API de Steam para obtener los datos públicos de la biblioteca del usuario (nombre, portada, género, horas jugadas y última fecha de juego, si está disponible).
2. **Comunicar con contratos claros:** Usar respuestas en formato **JSON** con objetos específicos (DTO) para no exponer datos internos de la base de datos.
3. **Gestionar errores con claridad:** Si un juego no existe, faltan datos o Steam no responde, devolver mensajes de error comprensibles y códigos HTTP adecuados (como 400, 404 o 409).

### 4. Interfaz dinámica y ruleta interactiva (UT8)
1. **Mostrar datos reales en pantalla:** Generar el contenido inicial desde el servidor (Thymeleaf) para mostrar perfiles, bibliotecas, listas de amigos, estadísticas y resultados.
2. **Validar siempre doble:** Comprobar los formularios en el navegador para avisar rápido al usuario, y volver a validarlos en el servidor por seguridad.
3. **Actualizar sin recargar:** Usar JavaScript y peticiones asíncronas (Fetch API) para aplicar filtros por género, girar la ruleta y actualizar estados al momento sin refrescar toda la página.

### 5. Integración y reutilización (UT9)
1. **Reutilizar lo que ya funciona:** Aprovechar los mismos servicios y librerías externas necesarias en lugar de duplicar código.
2. **Preparar datos para comparar:** Normalizar la información de distintas fuentes (base de datos propia y datos externos de Steam) para poder mostrar rankings, estadísticas y comparativas fiables.
3. **Vigilar el estado de la app:** Incluir comprobaciones básicas y registros claros para saber si la aplicación y sus conexiones externas funcionan correctamente.

---

## Alcance mínimo del proyecto (MVP)

1. **Registro e inicio de sesión:** Crear cuenta personal y acceder al perfil propio.
2. **Conexión con Steam:** Vincular la cuenta e importar los videojuegos públicos sin meterlos a mano.
3. **Biblioteca y ruleta:** Ver los juegos importados y usar la ruleta con probabilidades ajustadas y filtro por género.
4. **Sistema de amigos:** Consultar la lista de amigos, visitar perfiles y ver estadísticas o juegos en común.

**Ampliaciones previstas si hay tiempo:** Rankings globales y entre amigos, progresión completa de rangos y recompensas, historial de juegos elegidos, filtros adicionales, personalización visual de la ruleta y adaptación a dispositivos móviles.

---

## Preguntas frecuentes (FAQ)

| Pregunta | Respuesta |
| :--- | :--- |
| **¿Gamebling es una casa de apuestas?** | **No.** El nombre es un juego de palabras con *gaming* y *gambling*. No se usa dinero real ni se hacen apuestas; solo sirve para elegir qué videojuego jugar de tu propia biblioteca. |
| **¿Tengo que darle mi contraseña de Steam?** | **No.** La vinculación usa únicamente los datos públicos que permite la API de Steam. Nunca se pide tu contraseña de Steam. |
| **¿Qué pasa si mi perfil de Steam es privado?** | La aplicación solo puede importar los juegos que Steam hace públicos. Si tu perfil o tu lista de juegos están en privado, tendrás que cambiarlos a público para importarlos. |
| **¿La ruleta elige completamente al azar?** | **No.** Está diseñada para favorecer lo olvidado: los juegos con menos horas, los que nunca se han jugado y los que llevan mucho tiempo sin abrirse tienen más probabilidades de salir. |
| **¿Puedo elegir solo juegos de un género?** | **Sí.** La ruleta permite aplicar filtros por género para limitar los resultados. |
| **¿Necesito tener amigos registrados para usarla?** | **No.** Puedes gestionar tu biblioteca y girar la ruleta por tu cuenta. El apartado de amigos, comparativas y rankings es un extra social. |
| **¿Para qué sirven los rangos?** | Sirven para progresar y competir de forma divertida con amigos según tus estadísticas de juego, desde *Bolsa de Plástico* hasta *Champion de Plutonio*. |
| **¿Quién puede usar este proyecto?** | Está pensado como un proyecto educativo de Desarrollo Web en Entorno Servidor (2º DAW) y puede ser leído y entendido por cualquier persona, sepa o no programar. |

---

## Información legal: qué se puede y qué no se puede hacer

### Qué SÍ se puede hacer
* **Usar con fines educativos y de demostración:** Mostrar, probar, estudiar y evaluar la aplicación dentro del entorno académico de 2º DAW.
* **Consultar datos públicos de Steam:** Mostrar información pública de videojuegos y bibliotecas respetando las normas de uso de la API de Steam.
* **Compartir el código de forma segura:** Publicar el código fuente del proyecto siempre que no incluya contraseñas, tokens ni claves reales.

### Qué NO se puede hacer
* **Apostar o usar dinero real:** Queda prohibido usar la ruleta o cualquier función del proyecto para apuestas económicas, rifas de pago o mecánicas de juego con dinero real.
* **Vender o explotar comercialmente sin permiso:** No se puede comercializar la aplicación ni usar marcas, logotipos o imágenes de **Steam / Valve** como si fueran propios o dando a entender que existe afiliación oficial.
* **Almacenar datos privados sin consentimiento:** No se pueden recopilar ni publicar datos personales sensibles, contraseñas en texto plano ni información privada de usuarios sin su permiso.
* **Abusar de la API externa:** No se pueden hacer peticiones masivas o automatizadas que saturen o incumplan los límites de uso de la API de Steam.