# Google Cloud · movimiento de proyectos

Script Bash de referencia para mover proyectos de Google Cloud con la CLI gcloud.

<!-- station-x-repository-guide:start -->

## Guía de esta copia

### Archivo de entrada
[move-project.sh](./move-project.sh) contiene el flujo y las llamadas a gcloud. Lee la lista de proyectos y el destino antes de ejecutarlo. Registra la cuenta activa, la organización y la carpeta o destino de la operación.
### Preparación
Usa la CLI de Google Cloud con permisos autorizados para el origen y el destino. La revisión actual falla al comprobar su sintaxis con `bash -n move-project.sh`: Bash encuentra un `done` inesperado en la línea 8. Corrige ese fallo y repite la comprobación antes de ejecutar el script. Comprueba el acceso y la configuración de cada proyecto mediante consultas de solo lectura.
### Aplicación y verificación
El movimiento cambia la jerarquía del proyecto. Ensaya con un proyecto de prueba y verifica el nuevo padre y el acceso efectivo antes de procesar el siguiente.

<!-- station-x-repository-guide:end -->
