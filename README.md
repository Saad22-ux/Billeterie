## Estrategia de Ramas y Convención de Commits

### Estrategia de Ramas
El flujo de trabajo del repositorio sigue una estructura controlada para garantizar la estabilidad del código en cada entrega:
* **`main`**: rama principal que contiene únicamente versiones estables y listas para producción (correspondientes a los hitos completados).
* **`develop`**: rama de integración donde se unifican las nuevas funcionalidades y documentos antes de fusionarse con `main`.
* **Ramas de trabajo (`feat/*`, `fix/*`, `docs/*`)**: cada Historia de Usuario o tarea técnica se desarrolla en una rama independiente creada a partir de `develop` (por ejemplo: `docs/hito1-setup`, `feat/catalog-api`) y se integra mediante un *Pull Request*.

### Convención de Commits Semánticos
Todos los mensajes de commit adoptan el estándar *Conventional Commits* bajo el formato `<tipo>: <descripción breve>`:
* `feat:` implementación de una nueva funcionalidad en los microservicios.
* `fix:` corrección de errores en la lógica de negocio.
* `docs:` creación o actualización de documentación (`README.md`, diagramas, plantillas).
* `chore:` tareas de configuración del repositorio, dependencias de Maven o `.gitignore`.
* `refactor:` reestructuración de código sin alterar su funcionamiento.
* `test:` incorporación o ajuste de pruebas unitarias y de integración.