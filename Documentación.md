# Actividad 4
## Decisión detrás de la elección del patrón:
Optamos por implementar el patrón Singleton porque en nuestro sistema es necesario garantizar que la creación y gestión de las hojas de vida del cliente se realice desde una única instancia. Este patrón asegura que solo exista un objeto responsable de manejar la información del cliente, evitando así la creación de múltiples instancias con datos duplicados o inconsistentes.

## Mejora en la implementación:
Gracias al uso del patrón Singleton, la aplicación mantiene una única conexión centralizada para el manejo de la información del cliente. Esto no solo evita redundancias y conflictos en los datos, sino que también optimiza el control de acceso y la coherencia dentro del sistema. De esta manera, se garantiza un punto único de acceso a la información, mejorando la eficiencia, la organización y la seguridad en la gestión de las hojas de vida.