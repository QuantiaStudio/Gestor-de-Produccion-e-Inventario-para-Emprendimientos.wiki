# Novedades del Equipo

## Integrantes

| Nombre | Apellido | Rol | Usuario de GitHub |
|--------|----------| --- | ------------------|
|Matías Emanuel|Sanchez|Frontend Dev|sanchez-matias|
|Lautaro Emanuel|Villafañe|Frontend Dev|Lautiiv|
|Cesia         | Cáceres         |Scrum Master/ Frontend Dev     |Cesiaf                   |
|Genaro        | Cura         |Backend Dev     |GenaroCura                   |
|Rocío        |Altamirano          |Backend Dev     |rocioaltamirano19            |
|Mauro        |Mendieta          |Backend Dev     |Mauroo8                   |
---

# Registro de Novedades 

## Domingo, 12 de abril, 2026
**Tipo:** Organización  

#### Descripción:
Se realizó la primera reunión del equipo con el objetivo de definir las bases del proyecto. Se acordó desarrollar un sistema de gestión de inventario y producción orientado a pequeños fabricantes de muebles, enfocando el alcance en un nicho específico para reducir la complejidad.

Durante la reunión se definieron las funcionalidades principales del sistema, incluyendo la gestión de materia prima y productos terminados, el uso de recetas para la producción y la implementación de órdenes de producción con control de estados.

También se establecieron decisiones técnicas iniciales, como la organización del trabajo mediante GitHub.

Además, se asignaron roles provisionales dentro del equipo y se discutió la organización general del trabajo, incluyendo la planificación de la primera entrega (Evidencia de Aprendizaje 1).

---

#### Impacto en el proyecto:
Permitió establecer una base sólida para el desarrollo, definiendo claramente el alcance, la arquitectura inicial y la organización del equipo, lo que facilita la planificación y ejecución de las próximas etapas.

---

#### Acciones tomadas:
- Definición del alcance inicial del proyecto  
- Selección del nicho (fabricación de muebles)  
- Identificación de funcionalidades principales  
- Creación del repositorio y wiki en GitHub  
- Asignación de roles provisionales
- Planificación de tareas para la Evidencia de Aprendizaje 1  
- Asignación de responsables para modelado de base de datos y documentación  
- Definición preliminar del flujo de trabajo con Git  

---

#### Notas del equipo:
- Se acordó priorizar un alcance acotado para evitar complejidad innecesaria.  
- Se plantearon funcionalidades adicionales (como seguimiento tipo Kanban y ajustes de producción), a evaluar según el avance del proyecto.  
- Se estableció la importancia de mantener comunicación constante y reuniones periódicas para el seguimiento del trabajo.  
- Se continuará completando la organización en GitHub y la documentación en la Wiki.

## Lunes, 11 de mayo, 2026

### **Descripción:**

En la reunión se definió la organización general del sprint, estableciendo la distribución de tareas entre los integrantes para el desarrollo de la Landing Page, el Dashboard de Administrador, el Dashboard de Usuario y la sección “Quiénes Somos”, además de los elementos comunes como el header, footer y la hoja de estilos global.

Se acordó trabajar con una estructura visual unificada, utilizando una paleta de colores basada en violeta como color principal y aplicando un diseño coherente y minimalista en todas las vistas, siguiendo una guía de estilos compartida para garantizar consistencia.

En cuanto a la organización del código, se estableció utilizar la rama `develop` como base, desde la cual cada integrante creará su propia rama de funcionalidad, incorporando el uso de una rama tipo `hotfix` para correcciones si fueran necesarias.

Para el modelado y la documentación de casos de uso y diagramas, se decidió utilizar una herramienta colaborativa en línea (draw.io) dentro de un mismo proyecto compartido, trabajando de manera conjunta en un único archivo estructurado por secciones.

Finalmente, se confirmó la fecha de entrega del sprint y el compromiso de mantener una organización clara y coordinada del desarrollo.

---

### **Impacto en el proyecto:**

* Mejora la organización del equipo y evita superposición de tareas.
* Define una estructura clara de trabajo colaborativo.
* Establece estándares visuales unificados.
* Reduce inconsistencias en el diseño.
* Formaliza el flujo de trabajo con Git.
* Asegura coherencia entre páginas.
* Facilita la evaluación docente al tener accesos completos a todas las vistas.
* Permite avanzar en paralelo sin conflictos estructurales.

Estas decisiones fortalecen la escalabilidad y mantenibilidad del sistema.

---

### **Acciones tomadas:**

1. Se asignaron responsabilidades individuales:

   * Landing Page → Matías + Genaro.
   * Dashboard Administrador → Cesia.
   * Dashboard Usuario → Mauro + Lautaro.
   * Quiénes Somos → Rocío.
   * Hoja de estilos global → Cesia.
   * Elementos comunes (Navbar/Footer) → Lautaro + Matías (con integración posterior).
2. Se definió la paleta de colores, Familia Tipográfica, Sistema de Espaciado y Layout y Componente ([Documentado Aquí](https://docs.google.com/document/d/1knX3b1HcgE2DmTPd626OQcvmkE9fu1brx9l6XgO-7oc/edit?usp=sharing)).
3. Se acordó el uso de una estructura de diseño tipo dashboard moderno.
4. Se estableció la creación de:
   * Documento de sistema de branching.
   * Documento específico para casos de uso.
5. Se acordó el uso de la herramienta draw.io en un proyecto compartido.
6. Se estableció trabajar desde la rama `develop`.
7. Se definió el uso de ramas individuales por funcionalidad.
8. Se determinó que las páginas deberán incluir navegación accesible para la revisión docente.
9. Se decidió mantener coherencia visual en todas las vistas.

---

### **Notas del equipo:**

* Se priorizó mantener un diseño minimalista y profesional.
* Se evitó el uso excesivo de colores llamativos o íconos que generen ruido visual.
* Se acordó que el sistema debe ser escalable a otros tipos de microemprendimientos.
* Se discutió la importancia de utilizar unidades relativas en el diseño (evitar uso incorrecto de dimensiones).
* Se acordó mantener buenas prácticas de Git.
* Se estableció el compromiso de trabajar en la documentación de forma colaborativa.
* Se aclaró que el sistema tendrá estructura diferente entre landing y dashboards.
* Se resolvió mantener coherencia entre navbar y footer en las páginas públicas.
* Se confirmó la fecha límite de entrega para la Evidencia 2.

--- 

## Viernes, 5 de junio, 2026

### Descripción

El equipo realizó una reunión extraordinaria de coordinación mediante meet con el objetivo de revisar la devolución de la Evidencia 2 y organizar las tareas necesarias para implementar las correcciones solicitadas.

Durante el encuentro se analizaron los aspectos observados en el modelado UML y en la documentación entregada, identificando los cambios requeridos para adecuar el proyecto a los criterios de evaluación. Asimismo, se avanzó en la elaboración de las historias de usuario y en la documentación del flujo completo de casos de uso, contemplando tanto la perspectiva del usuario como la del administrador.

En paralelo, se realizaron tareas técnicas vinculadas al desarrollo de las vistas, incluyendo la integración de Bootstrap para mejorar la adaptabilidad de la interfaz y la corrección de errores detectados mediante las validaciones W3C. También se repasó la estrategia de trabajo colaborativo definida previamente, verificando la utilización de ramas por funcionalidad y las convenciones de commits establecidas por el equipo.

Al finalizar la reunión, las tareas pendientes quedaron distribuidas entre los integrantes para continuar el trabajo de forma paralela y completar las correcciones antes de la entrega.

--- 

### Impacto en el proyecto

* Permitió organizar las actividades necesarias para atender las observaciones realizadas sobre la Evidencia 2.
* Se avanzó en la corrección del modelado UML y de la documentación asociada.
* La integración de Bootstrap mejora la responsividad y mantenibilidad de las interfaces.
* La corrección de errores de validación fortalece la calidad técnica de las vistas desarrolladas.
* La documentación del flujo completo de casos de uso amplía el nivel de detalle del análisis funcional.
* El repaso de las prácticas de trabajo colaborativo contribuye a mantener la consistencia del desarrollo.
* La distribución de tareas facilita el avance simultáneo de las actividades pendientes.
--- 
### Acciones tomadas

1. Se realizaron correcciones menores en las ramas `main` y `develop`, solucionando enlaces rotos y preparando la base del proyecto para continuar el desarrollo.
2. Se integró Bootstrap en la rama `develop`, permitiendo que el resto del equipo incorporara los cambios mediante sincronización con el repositorio.
3. Se corrigieron errores de validación W3C presentes en las vistas del Landing Page y del Dashboard de Usuario.
4. Se revisó la estrategia de trabajo basada en ramas por funcionalidad derivadas de `develop`, previamente definida por el equipo.
5. Se repasaron las convenciones de commits acordadas con anterioridad para mantener la claridad y trazabilidad del historial del repositorio.
6. Se avanzó con la documentación de historias de usuario en un documento compartido.
7. Se identificó la necesidad de completar el flujo integral de casos de uso del sistema, contemplando la interacción entre los distintos módulos y actores.
8. Se realizaron correcciones sobre los diagramas UML en el proyecto colaborativo de draw.io.
--- 
### Notas del equipo

* Se mantuvo la estrategia de trabajo colaborativo y control de versiones definida en reuniones anteriores.
* Se recordó que las historias de usuario y el flujo completo de casos de uso constituyen documentos independientes y complementarios.
* Se acordó representar el flujo completo del sistema mediante la secuencia de operaciones entre los distintos módulos y actores involucrados.
* Las tareas pendientes quedaron asignadas a responsables específicos para facilitar su seguimiento.
* Se continuará actualizando la documentación principal con las correcciones realizadas en modelado y análisis antes de la entrega final.

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Domingo 23 de Agosto</h1><h2>Objetivo de la reunión</h2><p>Definir y organizar el alcance del Sprint correspondiente a la <strong>Evidencia de Aprendizaje 4</strong>, establecer el criterio para la descomposición de Historias de Usuario en tareas y acordar la modalidad de trabajo y seguimiento del equipo.</p><hr><h2>1. Descomposición de Historias de Usuario</h2><p>Se explicó al equipo el funcionamiento de la <strong>matriz de composición/descomposición de Historias de Usuario</strong>, tomando como referencia el manual elaborado para el proyecto.</p><p>Se estableció que una Historia de Usuario puede descomponerse en tareas correspondientes a diferentes áreas de trabajo:</p><ul><li><p>Interfaz / Frontend.</p></li><li><p>Datos.</p></li><li><p>Lógica.</p></li><li><p>Servicios.</p></li><li><p>Formularios y validaciones.</p></li><li><p>Integración.</p></li><li><p>Testing.</p></li></ul><p>Para la <strong>Evidencia 4</strong>, el trabajo se concentrará inicialmente en el <strong>Frontend</strong>, utilizando datos simulados. Las tareas relacionadas con Backend, persistencia e integración se abordarán en etapas posteriores.</p><p>También se aclaró la diferencia entre <strong>tareas y subtareas</strong>. Una tarea debe poder asignarse, estimarse y gestionarse de manera independiente. Los pasos internos necesarios para completar una tarea se consideran <strong>subtareas o actividades</strong> y funcionan como una guía o checklist durante la implementación.</p><hr><h2>2. Relación entre la matriz y el Sprint Planning</h2><p>Se explicó que la matriz de composición mantiene una <strong>visión completa del trabajo técnico necesario para cada Historia de Usuario</strong>, mientras que el Sprint Planning determina qué tareas serán ejecutadas durante un Sprint determinado.</p><p>La relación establecida es:</p><blockquote><p><strong>Historia de Usuario → Descomposición en tareas → Selección de tareas para el Sprint → Sprint Planning → Ejecución y seguimiento</strong></p></blockquote><p>Una misma Historia de Usuario puede contener tareas que sean ejecutadas en diferentes Sprints. Por ejemplo, inicialmente pueden desarrollarse las tareas correspondientes al Frontend con datos simulados y posteriormente las relacionadas con Backend, persistencia e integración.</p><p>Por lo tanto, completar las tareas correspondientes a una etapa no implica necesariamente que la Historia de Usuario se encuentre completamente implementada e integrada.</p><hr><h2>3. Organización del trabajo y dependencias</h2><p>Se planteó la necesidad de reducir, siempre que sea posible, las dependencias entre integrantes del equipo, considerando que cada persona posee diferentes horarios y disponibilidad.</p><p>Se acordó procurar que cada integrante pueda asumir <strong>conjuntos de tareas que puedan desarrollarse de manera relativamente independiente</strong>, aunque se reconoció que determinadas dependencias técnicas son inevitables.</p><p>También se estableció que una misma Historia de Usuario puede ser abordada por varios integrantes, siempre que cada uno trabaje sobre diferentes tareas asociadas a ella.</p><hr><h2>4. Referentes de Historias de Usuario</h2><p>Se propuso establecer un <strong>referente para cada Historia de Usuario</strong>.</p><p>El referente tendrá como función conocer el estado general de las tareas asociadas a dicha Historia y facilitar la comunicación sobre su avance.</p><p>Esta organización busca evitar que una única persona tenga que realizar el seguimiento detallado de todas las Historias de Usuario del proyecto.</p><hr><h2>5. Alcance del Sprint de la Evidencia 4</h2><p>Se discutió que intentar implementar todas las Historias de Usuario durante las dos semanas disponibles representaría un alcance demasiado amplio.</p><p>El equipo consideró prioritario desarrollar las funcionalidades necesarias para contar con un <strong>MVP funcional del Frontend</strong>, en lugar de intentar abarcar la totalidad del sistema.</p><p>Entre las funcionalidades consideradas prioritarias se encuentran:</p><ul><li><p>Inicio de sesión.</p></li><li><p>Registro y administración de usuarios.</p></li><li><p>Gestión de materia prima.</p></li><li><p>Consulta y visualización del stock de materia prima.</p></li><li><p>Visualización y consulta de productos registrados.</p></li><li><p>Visualización del inventario de productos terminados.</p></li></ul><p>Se debatió especialmente la inclusión de las funcionalidades relacionadas con productos e inventario, considerando sus dependencias y complejidad.</p><p>Finalmente, se acordó <strong>mantener el alcance definido inicialmente para el Sprint y comenzar el desarrollo</strong>, evaluando durante la semana siguiente la posibilidad de incorporar tareas adicionales según el avance del equipo.</p><p>También se confirmó que las páginas públicas desarrolladas previamente, como <strong>Home</strong> y <strong>Quiénes Somos</strong>, forman parte del entregable de la Evidencia 4.</p><hr><h2>6. Planificación y asignación de tareas</h2><p>Se acordó incorporar las tareas descompuestas al documento de <strong>Sprint Planning</strong>, donde cada integrante podrá seleccionar y asignarse las tareas que desarrollará.</p><p>Al momento de la reunión ya se encontraban descompuestas las tareas correspondientes a varias Historias de Usuario.</p><p>Quedó pendiente completar la descomposición correspondiente a las <strong>HU-15 y HU-17</strong>.</p><p>Una vez finalizada la planilla, será compartida con el equipo para que cada integrante pueda seleccionar las tareas que realizará.</p><hr><h2>7. Story Points</h2><p>Se decidió <strong>no asignar Story Points de manera anticipada en este primer Sprint</strong>.</p><p>El equipo todavía no cuenta con suficiente experiencia práctica con las tareas como para estimar su complejidad de forma precisa.</p><p>Se planteó utilizar este Sprint como referencia para que, una vez finalizadas las tareas, el equipo pueda evaluar el esfuerzo requerido y utilizar esa experiencia para realizar estimaciones más realistas en futuros Sprints.</p><hr><h2>8. Componentes compartidos</h2><p>Quedó pendiente revisar durante la semana cuáles serán los <strong>componentes compartidos y reutilizables</strong> que deberán implementarse en Angular.</p><p>El objetivo será favorecer la reutilización, evitar duplicación de código y mantener una estructura consistente entre las diferentes vistas del sistema.</p><hr><h2>9. Documentación del flujo de trabajo con Git</h2><p>Se solicitó actualizar la documentación correspondiente al <strong>flujo de trabajo del repositorio</strong>.</p><p>La documentación existente deberá conservarse en los aspectos que continúan vigentes y modificarse únicamente en aquellos puntos afectados por el nuevo flujo de trabajo definido para el proyecto.</p><p>También se recordó la necesidad de <strong>eliminar las ramas una vez finalizado su propósito</strong>, con el objetivo de mantener el repositorio limpio y ordenado.</p><hr><h2>10. Próxima reunión</h2><p>Se acordó realizar la próxima reunión el:</p><p><strong>Viernes 04/09/2026 — 18:30 h.</strong></p><p>El objetivo será revisar el avance del Sprint y evaluar, en función del progreso alcanzado, si existe capacidad para incorporar nuevas tareas.</p><hr><h2>Acuerdos y acciones</h2>
Acción | Responsable
-- | --
Completar la descomposición de HU-15 y HU-17 | Cesia
Finalizar y compartir la planilla de Sprint Planning | Cesia
Seleccionar y asignarse tareas en la planilla | Todo el equipo
Comenzar el desarrollo de las tareas seleccionadas | Todo el equipo
Revisar los componentes compartidos | Equipo
Actualizar la documentación del flujo de trabajo con Git | Matías
Mantener limpia la estructura de ramas del repositorio | Todo el equipo
Evaluar los Story Points a partir de la experiencia obtenida | Equipo
Revisar el avance y el alcance del Sprint | Todo el equipo

<hr><h2>Conclusión</h2><p>La reunión permitió establecer una organización concreta para el desarrollo de la <strong>Evidencia de Aprendizaje 4</strong>.</p><p>Se acordó trabajar con un <strong>alcance acotado y viable para un Sprint de dos semanas</strong>, priorizando el desarrollo del Frontend y utilizando datos simulados, mientras que el Backend, la persistencia y la integración serán abordados posteriormente.</p><p>Asimismo, se definió un mecanismo de trabajo basado en la <strong>descomposición de Historias de Usuario en tareas independientes, su selección mediante el Sprint Planning y el seguimiento de su ejecución</strong>, incorporando referentes para facilitar la coordinación entre los integrantes.</p><p>Finalmente, se establecieron las tareas pendientes de organización, actualización de documentación y seguimiento, junto con la fecha de la próxima reunión.</p></body></html><!--EndFragment-->
</body>
</html>

## Sábado 29 de Agosto - Reunión de Seguimiento y coordinación del proyecto

### Descripción

Durante el día **29/08/2026** se realizó una instancia conjunta de coordinación y seguimiento del Sprint, orientada a revisar el estado general del proyecto, ajustar prioridades de cara a la **Evidencia 4**, validar avances funcionales, identificar bloqueos y organizar las tareas necesarias para la integración de los distintos desarrollos.

Durante la reunión se revisó el alcance actual del Sprint y se analizaron los requisitos prioritarios para la entrega. Se determinó concentrar los esfuerzos en las funcionalidades indispensables para la Evidencia 4, dejando para etapas posteriores aquellas funcionalidades que no resultaban necesarias para la entrega inmediata, especialmente aquellas que dependen de la implementación del backend y de la persistencia real de datos.

En este contexto, se decidió **retirar la Historia de Usuario N.º 4 del alcance del Sprint**, debido a las restricciones de tiempo disponibles. La decisión permitió reducir la carga del Sprint y priorizar las funcionalidades que podían ser finalizadas, integradas y verificadas dentro del plazo establecido.

También se revisó el sistema de navegación requerido para la evidencia, confirmando como prioritarios el **ruteo general de la aplicación, las rutas hijas, las redirecciones, el manejo de rutas no encontradas mediante una vista 404, la Home/Landing y la implementación de formularios reactivos con sus respectivas validaciones**.

### Revisión de historias de usuario y documentación

Durante la revisión del Sprint se detectó una inconsistencia en la documentación relacionada con la asignación de las Historias de Usuario según los roles del sistema. Se aclaró que las **Historias de Usuario 1 a 11 corresponden al rol administrador**, por lo que se acordó corregir la organización de la documentación para evitar interpretaciones diferentes durante la implementación.

Asimismo, se revisó la correspondencia entre historias de usuario, roles, permisos y tareas de desarrollo. Se confirmó que las vistas de administrador y operador presentan diferencias funcionales determinadas por sus respectivos permisos, aunque puedan compartir determinados elementos visuales.

También se acordó continuar con la actualización de la documentación y la Wiki del proyecto, incluyendo los apartados requeridos para la entrega. Se planteó además la posibilidad de migrar progresivamente la documentación de historias de usuario y planificación a GitHub, con el objetivo de centralizar su control de versiones.

### Coordinación del desarrollo e integración

Se revisó el estado real de las tareas registradas en el planning y se indicó que cada integrante debe mantener actualizada la situación de sus actividades, diferenciando correctamente entre tareas realizadas, en progreso y pendientes.

Respecto al desarrollo de las funcionalidades, se coordinó la integración entre los formularios, las vistas de inventario y el sistema de navegación, considerando las dependencias existentes entre los distintos componentes.

Se establecieron las siguientes responsabilidades:

* **Genaro:** implementar la ruta 404 y revisar la configuración general del sistema de ruteo, incluyendo rutas y redirecciones.
* **Matías:** finalizar el formulario correspondiente a su Historia de Usuario y coordinar posteriormente su integración con la vista de productos.
* **Lautaro:** continuar con el desarrollo de los formularios de materia prima, contemplando registro, edición, actualización y eliminación, y coordinar su integración con la vista de inventario.
* **Mauro:** adaptar la maqueta de la vista de inventario a Angular y coordinar con Lautaro la vinculación de los botones con los formularios correspondientes.

Se acordó utilizar **datos mock y objetos temporales** para simular determinadas interacciones entre formularios y vistas, dado que la persistencia real mediante backend será implementada posteriormente. De esta manera, se podrá demostrar el funcionamiento de las interfaces sin bloquear el avance del frontend por la ausencia de la capa de persistencia.

### Seguimiento del módulo de inicio de sesión

Dentro de la misma instancia de seguimiento se revisó específicamente el avance del **módulo de inicio de sesión**, desarrollado por Rocío.

Se informó que la funcionalidad principal ya se encontraba implementada y que, luego de reorganizar los archivos del componente, quedaban principalmente pendientes la validación de los criterios de aceptación, algunos ajustes de integración y la finalización de los estilos visuales.

Se revisó la configuración de las rutas de Angular para permitir el acceso al módulo mediante la ruta **`/login`**. Inicialmente se evaluó la posibilidad de crear un `LoginLayout`, pero se determinó que no era necesario para esta funcionalidad, por lo que se optó por utilizar directamente el componente de login y configurar su correspondiente ruta.

También se revisó la integración del botón **Login** presente en la barra de navegación. Se estableció como pendiente incorporar la directiva `RouterLink` para que el botón permita acceder correctamente a la vista de inicio de sesión.

### Validación funcional del login

Durante la reunión se realizó una comprobación funcional del módulo de inicio de sesión. Se verificaron los principales criterios de aceptación:

* Acceso a la vista de inicio de sesión.
* Ingreso mediante credenciales válidas.
* Manejo de credenciales incorrectas.
* Validación del formulario ante campos vacíos.
* Visualización de los mensajes de error correspondientes.

La comprobación permitió confirmar que la **funcionalidad principal del login se encontraba operativa**.

También se aclaró que el testing automatizado o formal no será un requisito de evaluación durante el presente año, por lo que no resulta necesario desarrollar pruebas automatizadas para esta etapa. No obstante, se mantuvo la necesidad de realizar pruebas funcionales locales para verificar el cumplimiento de los criterios de aceptación y detectar errores de integración.

### Estado del inventario y formularios

Se revisó el avance del **inventario de productos**, cuyo desarrollo se encontraba en curso. Se estableció que su finalización constituye una dependencia importante para continuar con la integración del formulario de creación de nuevos productos.

También se coordinó la integración de los formularios de materia prima con la vista correspondiente del inventario. Para esta etapa se utilizarán datos mock, permitiendo verificar la navegación y las interacciones de las interfaces mientras la persistencia de datos queda pendiente para la incorporación del backend.

Se acordó priorizar la finalización de estas funcionalidades y realizar posteriormente una revisión conjunta para comprobar el funcionamiento integrado.

### Alcance y prioridades para la Evidencia 4

A partir de la revisión realizada, se confirmó que determinadas funcionalidades no son indispensables para la entrega actual y podrán ser desarrolladas posteriormente junto con el backend. Entre ellas se encuentra el **filtrado avanzado y la persistencia real de los datos**.

Esta decisión permitió concentrar el trabajo en los requisitos considerados esenciales para la Evidencia 4:

* Sistema de ruteo.
* Rutas hijas y redirecciones.
* Manejo de rutas no encontradas mediante una vista 404.
* Home/Landing.
* Formularios reactivos.
* Validaciones de formularios.
* Integración de las vistas y componentes desarrollados.
* Funcionamiento demostrable mediante datos mock cuando sea necesario.

### Pendientes y acuerdos

Como resultado de la instancia de seguimiento, se establecieron los siguientes acuerdos:

1. Mantener fuera del alcance inmediato la **HU N.º 4**, debido a las restricciones de tiempo del Sprint.
2. Priorizar las funcionalidades indispensables para la Evidencia 4.
3. Finalizar la configuración del sistema de ruteo y la vista 404.
4. Incorporar `RouterLink` al botón Login de la barra de navegación y verificar la navegación hacia `/login`.
5. Finalizar los estilos visuales del módulo de login.
6. Realizar commit y push de los cambios efectuados, incluyendo las modificaciones realizadas en las rutas.
7. Finalizar el inventario de productos para permitir la integración del formulario de creación de nuevos productos.
8. Completar los formularios de materia prima y coordinar su integración con la vista de inventario.
9. Continuar con la adaptación de la vista de inventario a Angular y vincular sus acciones con los formularios correspondientes.
10. Utilizar datos mock para las demostraciones funcionales hasta disponer de la persistencia mediante backend.
11. Corregir en la documentación la organización de las Historias de Usuario según los roles correspondientes.
12. Mantener actualizado el planning con el estado real de cada tarea.
13. Continuar con la actualización de la Wiki y documentación requerida para la entrega.
14. Brindar apoyo entre integrantes para resolver problemas relacionados con ramas, merges e integración.
15. Realizar una revisión conjunta del estado del proyecto y de la integración de los distintos desarrollos.
16. Coordinar una nueva instancia de seguimiento para consolidar los avances y efectuar pruebas generales antes de la entrega.

### Resultado del seguimiento

La instancia de trabajo del **29/08/2026** permitió ajustar el alcance del Sprint de acuerdo con el tiempo disponible, establecer con mayor precisión las prioridades de la Evidencia 4 y coordinar las dependencias entre los distintos desarrollos.

Asimismo, se identificaron y corrigieron inconsistencias en la documentación relacionada con los roles, se definieron responsabilidades concretas para las tareas pendientes y se estableció una estrategia de trabajo basada en **datos mock y desarrollo progresivo del frontend**, evitando que la ausencia temporal del backend bloqueara la entrega.

En particular, el **módulo de inicio de sesión quedó funcionalmente operativo**, restando principalmente ajustes visuales, navegación e integración final. Paralelamente, se continuó avanzando sobre las vistas de inventario y los formularios asociados.

Como siguiente paso, se acordó realizar una instancia conjunta de integración y pruebas, con el objetivo de consolidar los componentes desarrollados por los distintos integrantes y verificar el cumplimiento de los requisitos prioritarios antes de la entrega.
