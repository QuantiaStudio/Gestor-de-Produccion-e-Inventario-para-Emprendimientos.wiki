## 8 de octubre de 2026.

Durante la reunión del 8 de octubre se definió como prioridad para la Evidencia 6 completar el flujo principal de producción, integrando el frontend desarrollado en Angular con el backend en Django REST Framework y la base de datos MySQL.

### Acuerdos y prioridades

- **Backend y base de datos:** Matías se comprometió a inicializar el backend y avanzar con la configuración de MySQL, evaluando el uso de Docker para facilitar la creación y reproducción del entorno.
- **Materias primas:** Se utilizarán registros iniciales cargados en la base de datos. El desarrollo del CRUD completo de materias primas queda fuera de las prioridades inmediatas.
- **Productos y fórmulas:** Se priorizará la creación de productos terminados y sus fórmulas, vinculando las materias primas existentes con las cantidades necesarias para la producción.
- **Órdenes de producción:** Se implementarán las validaciones de disponibilidad de materiales, la reserva automática al iniciar una orden, la actualización de inventarios al finalizarla y la liberación de reservas cuando se cancele.
- **Integración:** Se reemplazarán progresivamente los datos de prueba del frontend por información persistida en la base de datos.
- **Documentación y entregables:** Cesia trabajará en la documentación del proyecto y el README; Matías, en el diagrama de secuencia; y Mauro, en el diagrama de componentes.

### Próximos pasos

1. Inicializar el backend y verificar la conexión con MySQL.
2. Implementar los modelos, las relaciones y las reglas de negocio del flujo de producción.
3. Integrar las funcionalidades del frontend con los endpoints del backend.
4. Probar el ciclo completo de producción, incluyendo las validaciones de stock, las reservas, la finalización y la cancelación de órdenes.
5. Actualizar la documentación y realizar las verificaciones finales de funcionamiento y accesibilidad.

La prioridad es asegurar el funcionamiento integral del flujo de producción antes de abordar funcionalidades secundarias, con vistas a la entrega de la Evidencia 6 del 18 de octubre.