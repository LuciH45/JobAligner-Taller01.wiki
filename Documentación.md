# Actividad 2
## Usabilidad
### Aspectos positivos:
El sistema presenta una interfaz sencilla e intuitiva para el usuario. Las vistas están diferenciadas por funcionalidad, lo que facilita la navegación y el entendimiento del flujo de trabajo.
El uso de formularios validados en Django garantiza que el usuario reciba retroalimentación ante errores, mejorando la experiencia y reduciendo la posibilidad de ingreso de datos incorrectos.
### Aspectos a mejorar:
La usabilidad podría optimizarse mediante un diseño más visual y dinámico (por ejemplo, usando frameworks como TailwindCSS) y mensajes más descriptivos para cada acción del usuario.
También se podría implementar una barra de progreso o guía para mostrar el avance del proceso de creación del CV, mejorando la percepción de control y comprensión del sistema.

## Compatibilidad
### Aspectos positivos:
El proyecto está desarrollado sobre Django, lo que asegura una alta compatibilidad con distintos sistemas operativos, navegadores y bases de datos.
Además, la estructura modular permite una fácil integración con servicios externos como OpenAI, lo que amplía la capacidad de interoperabilidad del sistema.
### Aspectos a mejorar:
Sería recomendable realizar pruebas más amplias en distintos navegadores y dispositivos móviles para asegurar que la interfaz se adapte correctamente.

## Rendimiento
### Aspectos positivos:
El sistema mantiene un rendimiento aceptable al manejar operaciones con volúmenes moderados de datos.
Las consultas a la base de datos son directas y bien definidas, lo que reduce la redundancia y mejora los tiempos de respuesta.
### Aspectos a mejorar:
Se podría optimizar la generación de PDFs de los CVs, ya que este proceso implica operaciones intensivas en CPU y lectura/escritura de archivos.

## Seguridad
### Aspectos positivos:
El sistema aprovecha el manejo de autenticación y permisos de Django, restringiendo el acceso a vistas mediante decoradores como @login_required.
Además, se protege la información sensible (como la clave de la API de OpenAI) usando variables de entorno con dotenv, evitando exponer datos confidenciales en el código fuente.
### Aspectos a mejorar:
Podrían fortalecerse las políticas de seguridad mediante la implementación de validación adicional de formularios sobre todo con archivos subidos por el usuario.

## Aplicación del Principio de Inversión de Dependencias
Actualmente, la lógica para la generación de CVs está fuertemente acoplada a la vista vacancy en el módulo jobalignment/views.py, lo cual dificulta su prueba y mantenimiento.
Siguiendo el principio de inversión de dependencias, esta funcionalidad podría aislarse en una clase o servicio independiente (por ejemplo, services/openai_client.py) que se encargue de la comunicación con la API de OpenAI.

# Actividad 3: Inversión de Dependencias

Se implementó el principio de inversión de dependencias en la integración con OpenAI:

- Se creó la interfaz OpenAIClientInterface en Suggestions/ai.py.
- La clase OpenAIConnection ahora implementa esta interfaz.
- En Accounting/views.py, la función obtener_sugerencia_ai utiliza la interfaz para conectarse a OpenAI.
- Esto permite desacoplar el código de la implementación concreta y facilita futuras pruebas o cambios de proveedor.

Ejemplo de uso:

python
ai_client: OpenAIClientInterface = OpenAIConnection()
response = ai_client.chat_completion(...)

# Actividad 4
## Decisión detrás de la elección del patrón:
Optamos por implementar el patrón Singleton porque en nuestro sistema es necesario garantizar que la conexión y la creación del cliente de inteligencia artificial se haga por medio de una sola instancia. Este patrón asegura que solo exista un único punto de acceso responsable de manejar la conexión con OpenAI del cliente, evitando así la creación de múltiples instancias.

## Mejora en la implementación:
Gracias al uso del patrón Singleton, la aplicación mantiene una única conexión centralizada para el manejo la conexión con OpenAI del cliente. Esto no solo evita redundancias y conflictos en los datos, sino que también optimiza el control de acceso y la coherencia dentro del sistema. De esta manera, se garantiza un punto único de acceso a la información, mejorando la eficiencia, la organización y la seguridad en la gestión de las hojas de vida.

# Actividad 5
## Decisión detrás de la elección del patrón (CRUD):
Se optó por implementar el patrón CRUD en la vista de la app jobalignment, debido a que el sistema requiere operaciones básicas de gestión sobre la entidad vacancia.
El patrón CRUD facilita la organización del código en la vista al separar cada operación según su propósito, permitiendo una estructura mantenible.
Además, este patrón promueve la reutilización del código y la coherencia entre las diferentes partes del sistema.

## Mejora en la implementación (CRUD):
Con la implementación del patrón CRUD, el código de la vista en la app JobAlignment se volvió más modular y escalable.
Por ejemplo, la clase JobVacancyDeleteView sigue una estructura uniforme para eliminar registros de la vacancia, mientras que JobVacancyCreateView manejan la creación de nuevos elementos.
Esta organización reduce el acoplamiento entre vistas y modelos, mejora la lectura del código y facilita futuras extensiones del sistema.
Gracias a este patrón, la interacción entre usuario y base de datos se volvió más eficiente y estandarizada.

## Decisión detrás de la elección del patrón (Normalización):
Se decidió aplicar el patrón de Normalización en la capa de modelos de Accounting para garantizar la integridad y coherencia de los datos.
En versiones anteriores del sistema, algunos campos dentro del modelo User podían provocar redundancias o inconsistencias al coexistir con el modelo User de Django.
Al aplicar la normalización, se eliminó la duplicidad conceptual y se establecieron relaciones claras entre entidades, asegurando que cada pieza de información se almacene solo una vez y pueda ser reutilizada de manera eficiente.

## Mejora en la implementación (Normalización):
Gracias a la normalización, el modelo User actúa como una extensión directa del usuario base de Django, evitando redundancias y simplificando la gestión de datos personales.
Como resultado, el sistema mantiene una base de datos más limpia, consistente y fácilmente escalable, reduciendo el riesgo de conflictos en los datos y mejorando el rendimiento en consultas relacionadas con la generación de hojas de vida optimizadas.