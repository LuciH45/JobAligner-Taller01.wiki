# Actividad 4
## Decisión detrás de la elección del patrón:
Optamos por implementar el patrón Singleton porque en nuestro sistema es necesario garantizar que la conexión y la creación del cliente de inteligencia artificial se haga por medio de una sola instancia. Este patrón asegura que solo exista un único punto de acceso responsable de manejar la conexión con OpenAI del cliente, evitando así la creación de múltiples instancias.

## Mejora en la implementación:
Gracias al uso del patrón Singleton, la aplicación mantiene una única conexión centralizada para el manejo la conexión con OpenAI del cliente. Esto no solo evita redundancias y conflictos en los datos, sino que también optimiza el control de acceso y la coherencia dentro del sistema. De esta manera, se garantiza un punto único de acceso a la información, mejorando la eficiencia, la organización y la seguridad en la gestión de las hojas de vida.