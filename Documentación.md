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