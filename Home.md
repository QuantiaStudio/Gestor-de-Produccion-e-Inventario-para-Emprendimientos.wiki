# Wiki del Gestor de Producción e Inventario para Emprendimientos

Bienvenido/a a la documentación del proyecto **Gestor de Producción e Inventario para Emprendimientos**, desarrollado por QuantiaStudio.

## Descripción general

El sistema está orientado a microemprendimientos y pequeños talleres que elaboran sus propios productos. Busca centralizar la gestión de materias primas, productos terminados, inventario y procesos de producción.

## Estado del proyecto

## Estado del proyecto

🟡 **Desarrollo en curso.**

ProdManager es una aplicación web orientada a la gestión de la producción y los inventarios de microemprendimientos. El sistema integra un frontend desarrollado con Angular, un backend implementado con Django REST Framework y una base de datos MySQL para la persistencia de la información.

La aplicación permite gestionar el flujo principal de producción, desde la creación de productos terminados con sus respectivas fórmulas de fabricación hasta la administración de órdenes de producción y la actualización de los inventarios.

Las funcionalidades principales del sistema son:

- **Gestión de productos terminados:** permite crear productos y asociarlos con fórmulas que especifican las materias primas necesarias y las cantidades requeridas para su fabricación.
- **Consulta de materias primas:** utiliza materias primas registradas en la base de datos para definir las fórmulas de producción.
- **Gestión de órdenes de producción:** permite crear órdenes y controlar sus estados, aplicando validaciones según la disponibilidad de los materiales.
- **Control de inventario:** reserva las materias primas necesarias al iniciar una orden, descuenta los materiales utilizados e incrementa el stock de productos terminados al finalizarla.
- **Cancelación de órdenes:** libera las reservas de materiales cuando corresponde, sin descontar físicamente las materias primas.
- **Integración y persistencia de datos:** conecta el frontend con el backend para gestionar información almacenada en MySQL, reemplazando los datos de prueba utilizados durante el desarrollo.
- **Documentación técnica:** incluye el README del proyecto, la documentación funcional y los diagramas correspondientes a la arquitectura y al funcionamiento del sistema.

El alcance funcional prioriza la integración del proceso de producción y la consistencia de los inventarios. La carga y edición completa de materias primas y otras funcionalidades secundarias quedan fuera de las prioridades principales de esta etapa.

ProdManager proporciona una base funcional para administrar la producción y los inventarios de un microemprendimiento, con una arquitectura que permite incorporar nuevas funcionalidades y mejoras en futuras etapas.

## Secciones de la wiki

- [Documentación del Proyecto](https://github.com/QuantiaStudio/Gestor-de-Produccion-e-Inventario-para-Emprendimientos/wiki/Documentaci%C3%B3n-del-Proyecto) — entregables académicos, arquitectura, diseño, casos de uso, historias de usuario y documentación interna.
- [Novedades de equipo](https://github.com/QuantiaStudio/Gestor-de-Produccion-e-Inventario-para-Emprendimientos/wiki/Novedades-de-equipo) — reuniones, coordinación, acuerdos y seguimiento del desarrollo.
- [Novedades Evidencia 5](https://github.com/QuantiaStudio/Gestor-de-Produccion-e-Inventario-para-Emprendimientos/wiki/Novedades-Evidencia-5) — seguimiento de reuniones, Sprint 2, prioridades, tareas y pendientes.
- [Novedades Evidencia 6](https://github.com/QuantiaStudio/Gestor-de-Produccion-e-Inventario-para-Emprendimientos/wiki/Novedades-Evidencia-6) — acuerdos, prioridades y próximos pasos registrados el 8 de octubre de 2026.
- [Novedades para Corrección](https://github.com/QuantiaStudio/Gestor-de-Produccion-e-Inventario-para-Emprendimientos/wiki/Novedades-para-Correcci%C3%B3n) — observaciones, recursos y mejoras relacionadas con las evidencias del proyecto.

## Uso de la wiki

Esta wiki centraliza la documentación y el seguimiento del proyecto. Se actualizará a medida que avance el desarrollo y se generen nuevos entregables.

Para consultar los detalles técnicos de instalación, ejecución y estado de integración, visitá el [README del repositorio](https://github.com/QuantiaStudio/Gestor-de-Produccion-e-Inventario-para-Emprendimientos#readme).