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

Sí. De hecho, para la **Wiki → Novedades del Equipo**, conviene agregar una última entrada correspondiente al **07 de junio de 2026**, porque muestra que el equipo continuó trabajando hasta el cierre de la evidencia y deja registro de las correcciones finales solicitadas por la profesora.

Podrías agregar algo así:

---

# Sábado, 7 de junio de 2026

**Tipo:** Cierre de Sprint / Correcciones EV3

## Descripción

El equipo realizó una reunión de seguimiento con el objetivo de finalizar las tareas correspondientes a la Evidencia 3 y verificar que todas las observaciones realizadas en la devolución de la Evidencia 2 hubieran sido atendidas.

Durante la jornada se completaron las vistas pendientes del Dashboard de Usuario y Dashboard de Administrador, incorporando las funcionalidades asociadas a los casos de uso definidos para los módulos de Producción, Productos, Materias Primas y Gestión de Usuarios.

Además, se revisaron los diagramas UML para adecuarlos a las correcciones sugeridas, eliminando elementos que no representaban casos de uso válidos y ajustando las relaciones <<include>> y <<extend>> según las recomendaciones docentes.

También se verificó la correcta integración de Bootstrap en las distintas vistas, la consistencia visual del sistema y la navegación según roles, garantizando coherencia entre el modelado, las historias de usuario y las páginas desarrolladas.

Finalmente, se revisó la documentación general del proyecto, incluyendo Wiki, Casos de Uso, Historias de Usuario, Documento ABP y Sistema de Branching, dejando preparada la versión final para la entrega.

---

## Impacto en el proyecto

* Se completaron todas las vistas requeridas para la Evidencia 3.
* Se alineó el desarrollo visual con los casos de uso definidos.
* Se corrigieron observaciones pendientes de modelado UML.
* Se mejoró la navegación según roles de usuario y administrador.
* Se fortaleció la coherencia entre documentación, modelado y desarrollo.
* Se consolidó la integración de Bootstrap para garantizar responsividad.
* Se preparó una versión final estable del proyecto para su entrega.

---

## Acciones tomadas

* Finalización de las vistas de Producción, Productos y Gestión de Usuarios.
* Revisión y corrección de los diagramas de casos de uso.
* Actualización de historias de usuario y documentación funcional.
* Verificación de la navegación por roles.
* Revisión de estilos compartidos y estructura responsive.
* Corrección de detalles visuales detectados durante las pruebas.
* Sincronización de ramas y revisión de commits pendientes.
* Preparación de la versión final para entrega.

---

## Notas del equipo

* Se verificó que todas las funcionalidades representadas en las maquetas tengan relación con los casos de uso modelados.
* Se mantuvo el flujo de trabajo basado en ramas por funcionalidad.
* Se reforzó la importancia de documentar adecuadamente las decisiones tomadas durante el desarrollo.
* Se acordó realizar una revisión final conjunta antes de la entrega definitiva.
* El proyecto quedó listo para la presentación de la Evidencia 3.

