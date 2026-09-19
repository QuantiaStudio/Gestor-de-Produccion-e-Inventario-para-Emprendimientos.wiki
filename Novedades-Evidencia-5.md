# Informe de reuniones — Proyecto ProdManager

## Seguimiento del proyecto

---

# Reunión del 30/08/2026

## 1. Datos de la reunión

* **Fecha:** 30/08/2026
* **Proyecto:** ProdManager — Gestor de Producción e Inventario para Microemprendimientos
* **Modalidad:** Reunión virtual
* **Participantes:** Cesia Fiorella Cáceres Giménez, Genaro Cura, Matías Emanuel Sánchez, Mauro Ezequiel Mendieta Vargas y Rocío Altamirano.

## 2. Objetivo

Realizar un seguimiento del estado del proyecto, revisar las funcionalidades desarrolladas para la evidencia correspondiente y detectar aspectos pendientes de integración, organización de componentes y adecuación de las interfaces a las maquetas.

## 3. Temas tratados

* Revisión de la organización de componentes, servicios y modelos dentro del proyecto Angular.
* Revisión de las vistas correspondientes al dashboard y a los módulos de administración.
* Revisión del formulario de creación de productos y de las funcionalidades relacionadas.
* Detección de botones y funcionalidades que todavía no estaban reflejados correctamente en algunas vistas.
* Revisión de la interfaz de productos terminados y de los atributos presentes en la maqueta/modelos.
* Revisión de aspectos de responsividad del dashboard.
* Coordinación de cambios para la integración del trabajo realizado por los distintos integrantes.
* Revisión de documentación y novedades a incorporar en la Wiki para la entrega.

## 4. Decisiones y acuerdos

* Ajustar la organización de componentes y servicios para mantener una estructura coherente dentro del proyecto.
* Revisar las diferencias entre las maquetas, los modelos y las interfaces implementadas.
* Eliminar o corregir atributos de las vistas que no correspondan con el modelo definido.
* Continuar con la integración de los cambios realizados por los integrantes mediante Git.
* Registrar en la Wiki las novedades, herramientas y recursos utilizados durante el desarrollo, de acuerdo con las observaciones de la devolución docente.

## 5. Tareas y responsables

* **Equipo:** revisar las vistas y detectar diferencias entre las maquetas, modelos e implementación.
* **Matías:** revisar y ajustar los atributos correspondientes a la interfaz de productos terminados.
* **Genaro:** continuar con los cambios correspondientes al dashboard y su integración.
* **Cesia:** coordinar la integración y seguimiento de los cambios, además de mantener actualizada la documentación del proyecto.
* **Equipo:** revisar aspectos de responsividad y completar las funcionalidades pendientes antes de la entrega.

## 6. Pendientes

* Completar las funcionalidades faltantes de las vistas.
* Corregir problemas de responsividad.
* Revisar la coherencia entre modelos, formularios y vistas.
* Integrar los cambios pendientes.
* Completar la documentación de la Wiki.

---

# Reunión del 05/09/2026

## 1. Datos de la reunión

* **Fecha:** 05/09/2026
* **Proyecto:** ProdManager — Gestor de Producción e Inventario para Microemprendimientos
* **Modalidad:** Reunión virtual
* **Duración:** aproximadamente 41 minutos
* **Participantes:** Cesia Fiorella Cáceres Giménez, Genaro Cura, Lautaro Villafañe, Matías Emanuel Sánchez y Mauro Ezequiel Mendieta Vargas.

## 2. Objetivo

Definir la planificación del siguiente sprint interno, establecer las historias de usuario prioritarias, distribuir responsabilidades y acordar criterios para la integración de los cambios y el posterior consumo de una API de prueba.

## 3. Temas tratados

* Próxima etapa del proyecto y preparación de la siguiente evidencia.
* Organización de un nuevo sprint interno.
* Revisión de historias de usuario pendientes.
* Desarrollo de las vistas correspondientes al operador.
* Revisión de las funcionalidades pendientes del administrador.
* Posible utilización de una API de prueba.
* Criterios para el trabajo con Git y las ramas del proyecto.
* Actualización de la matriz de descomposición de historias de usuario.
* Distribución de tareas entre los integrantes.

## 4. Decisiones y acuerdos

* Establecer un sprint interno desde el **lunes 07/09 hasta el domingo 13/09**, tomando el fin de semana como instancia de revisión.
* Priorizar un alcance realista considerando la disponibilidad de los integrantes.
* Trabajar principalmente sobre las funcionalidades pendientes de las vistas del operador y sobre las historias que habían quedado del sprint anterior.
* Priorizar las historias relacionadas con el operador, incluyendo HU12, HU13, HU14 y HU16, y revisar también HU4 y HU6.
* Utilizar preferentemente **Pull Requests y merges hacia `develop`**, dejando el uso de `cherry-pick` para casos excepcionales.
* La integración de una API falsa no se consideró un requisito obligatorio del sprint y podía utilizarse para pruebas en ramas personales.
* Cada integrante debía descomponer las historias asignadas en tareas concretas y actualizar la matriz compartida.
* Se acordó mantener una cantidad de tareas realista por integrante, considerando las demás obligaciones académicas.

## 5. Tareas y responsables

* **Cesia:** coordinar la organización de la matriz de descomposición y el seguimiento de prioridades.
* **Mauro:** trabajar sobre HU12 y revisar HU6.
* **Matías:** evaluar y asumir HU14.
* **Equipo:** completar la descomposición de las historias asignadas y actualizar la matriz.
* **Equipo:** desarrollar las vistas y formularios correspondientes y realizar los Pull Requests hacia `develop`.

## 6. Pendientes

* Confirmar formalmente todas las asignaciones.
* Completar las tareas correspondientes al sprint.
* Finalizar las historias pendientes del sprint anterior.
* Revisar la integración entre las distintas ramas.
* Realizar una revisión general durante el fin de semana del 12 y 13/09.

---

# Reunión del 14/09/2026

## 1. Datos de la reunión

* **Fecha:** 14/09/2026
* **Horario de inicio:** 18:29
* **Duración:** aproximadamente 53 minutos
* **Proyecto:** ProdManager — Gestor de Producción e Inventario para Microemprendimientos
* **Modalidad:** Reunión virtual
* **Participantes:** Cesia Fiorella Cáceres Giménez, Genaro Cura, Lautaro Villafañe, Matías Emanuel Sánchez y Mauro Ezequiel Mendieta Vargas.

## 2. Objetivo

Revisar el estado del Sprint 2, analizar las tareas que quedaron pendientes y organizar las prioridades para el siguiente sprint, orientado principalmente al desarrollo de la **Evidencia 5**. También se buscó definir una estrategia común para eliminar los datos hardcodeados, incorporar una API de prueba y completar las funcionalidades principales del sistema.

## 3. Estado del Sprint 2

Durante la reunión se revisó el avance de los integrantes.

* **Lautaro** informó que había comenzado inicialmente con la **HU06 — Editar producto y fórmula**, pero decidió continuar con la funcionalidad de redirección según rol. Indicó que había avanzado poco en la primera historia.
* **Genaro** informó que había comenzado una historia durante el fin de semana, pero todavía no la había terminado y tampoco la había asignado formalmente en el planificador.
* Se señaló que algunas tareas del Sprint 2 no habían avanzado según lo previsto.
* Se acordó priorizar las tareas necesarias para la nueva evidencia sin dejar de considerar los pendientes del sprint anterior.

## 4. Temas tratados

### 4.1. Evidencia 5 y eliminación de datos hardcodeados

Se revisó la consigna de la Evidencia 5 y se identificó como requisito principal eliminar los datos hardcodeados del proyecto y comenzar a consumir una **API de prueba en formato JSON**.

Se planteó utilizar una API como base de datos de prueba, de manera que los usuarios y demás entidades utilizadas por el sistema no estén definidos directamente dentro del código.

También se mencionó `JSONPlaceholder` como referencia para comprender el funcionamiento de este tipo de API, aunque se planteó la necesidad de contar con una estructura propia que represente las entidades del proyecto.

### 4.2. API de prueba y coherencia de los datos

Se discutió la necesidad de que la API de prueba sea única y que sus datos mantengan relaciones coherentes.

Se identificaron como entidades principales:

* Usuarios.
* Materias primas.
* Productos terminados.
* Órdenes de producción.

Se remarcó que los datos deben respetar las relaciones definidas en el modelo. Por ejemplo:

* Una orden de producción debe referenciar un producto existente.
* El operador asociado a una orden debe corresponder a un usuario existente.
* Las fórmulas de los productos deben utilizar materias primas que existan en la información disponible.
* Los datos utilizados por las vistas deben corresponder con los registros existentes en la API.

El objetivo es que la API funcione como una fuente de datos común para los distintos módulos del proyecto.

### 4.3. Priorización funcional

Se propuso concentrar el siguiente sprint en las funcionalidades básicas y centrales del sistema.

Las funcionalidades priorizadas fueron:

**Administrador**

* Administración de usuarios.
* Creación de productos terminados y sus fórmulas.

**Operador**

* Gestión y mantenimiento de materias primas.
* Gestión de la producción y de las órdenes de producción.

Además, se consideró necesario implementar el inicio de sesión y la redirección según el rol tanto para administrador como para operador.

Las funcionalidades relacionadas con filtros y refinamientos visuales quedaron en un segundo plano frente a las funcionalidades centrales.

### 4.4. Historias de usuario priorizadas

Luego de revisar las historias disponibles, se acordó priorizar seis historias:

* **HU03**
* **HU12**
* **HU13**
* **HU15**
* **HU16**
* **HU17**

La **HU14** quedó fuera de esta priorización.

También se mencionó la **HU06 — Editar producto y fórmula** como una tarea pendiente que no había avanzado significativamente.

Se identificó además que **HU15 y HU16** están relacionadas con el inicio de sesión, autenticación y redirección según el rol.

### 4.5. Módulo de materias primas

Se revisó el estado del módulo de materias primas y se detectaron diferencias entre las vistas, formularios y el modelo relacional.

Entre los aspectos mencionados se encontraron:

* Falta de algunos atributos en el modelo.
* Necesidad de revisar el manejo de categorías.
* Ausencia o revisión de claves foráneas.
* Falta del atributo correspondiente al nivel mínimo.
* Diferencias entre la información representada en las maquetas y la estructura del modelo.

Se acordó revisar el módulo para mejorar la coherencia entre el modelo relacional y las vistas implementadas.

### 4.6. Login y autorización

Se revisó la implementación existente relacionada con el login y la autorización.

Se observó que existe una carpeta específica relacionada con autorización que contiene componentes, modelos y servicios. Se planteó revisar esta implementación y adaptarla para que utilice los datos provenientes de la API de prueba.

Las historias relacionadas con el inicio de sesión y la redirección según rol quedaron entre las prioridades del nuevo sprint.

### 4.7. Modelado y diagrama BPMN

Además del desarrollo frontend, se recordó que la evidencia incluye una instancia de modelado.

Cesia compartió el documento de entregables ubicado en la carpeta correspondiente de Drive y explicó que allí se encuentra la información desarrollada y los requerimientos para el diagrama.

Se planteó realizar un **diagrama BPMN del proceso principal de producción**, tomando como proceso central la gestión de una orden de producción.

También se mencionó una herramienta de escritorio utilizada anteriormente para realizar este tipo de diagramas. Se aclaró que la herramienta no posee un modo colaborativo, por lo que quedó pendiente definir si el diagrama será realizado por una sola persona o mediante coordinación entre los integrantes.

### 4.8. Correcciones de la devolución docente

Se revisaron algunas observaciones realizadas en la devolución de la evidencia anterior.

Entre ellas se mencionaron:

* Corrección de estilos `inline` presentes en las plantillas.
* Documentación explícita de las herramientas utilizadas durante el proyecto.
* Necesidad de mantener esta información registrada en la Wiki.

También se remarcó la importancia de revisar la coherencia entre las vistas, formularios y el modelo relacional.

## 5. Decisiones y acuerdos

1. Crear una **única API de prueba en JSON** para todo el equipo, evitando que cada integrante utilice una fuente de datos diferente.
2. Utilizar esta API como fuente común para usuarios, materias primas, productos terminados y órdenes de producción.
3. Mantener coherencia entre los registros de las distintas entidades y el modelo relacional definido.
4. Eliminar progresivamente los datos hardcodeados y reemplazarlos por datos obtenidos desde la API.
5. Priorizar las seis historias **HU03, HU12, HU13, HU15, HU16 y HU17** para el nuevo sprint.
6. Priorizar las funcionalidades centrales de usuarios, login, materias primas, productos terminados y producción.
7. Dejar los filtros y otros refinamientos como funcionalidades secundarias frente a los módulos principales.
8. Revisar y corregir las inconsistencias detectadas en el módulo de materias primas.
9. Preparar el diagrama BPMN correspondiente al proceso de gestión de una orden de producción.
10. Revisar las observaciones de la devolución docente relacionadas con estilos `inline` y documentación de herramientas.
11. Mantener actualizado el planificador y asignar formalmente las historias y tareas a cada integrante.

## 6. Tareas y responsables

### Lautaro

* Crear la API de prueba centralizada.
* Incorporar las tablas necesarias para usuarios, materias primas, productos terminados y órdenes de producción.
* Mantener una estructura de datos coherente con el modelo relacional.
* Continuar con las tareas relacionadas con login/redirección según rol.

### Cesia

* Coordinar la definición de prioridades funcionales.
* Compartir y explicar el documento de entregables.
* Coordinar la organización de las tareas en el planificador.
* Facilitar la guía para la elaboración del diagrama BPMN.
* Realizar el seguimiento de la coherencia entre las funcionalidades, el modelo y los entregables.

### Genaro

* Asignar formalmente la historia correspondiente en el planificador.
* Continuar con la historia seleccionada y actualizar su estado.

### Matías

* Continuar con las tareas asignadas para el sprint.
* Revisar los pendientes correspondientes al sprint anterior.

### Mauro

* Incorporarse a la asignación de historias y tareas del nuevo sprint.
* Participar en las tareas correspondientes a las funcionalidades priorizadas.

### Equipo

* Eliminar datos hardcodeados.
* Adaptar los servicios para consumir la API de prueba.
* Revisar el modelo de datos.
* Corregir las diferencias entre vistas, formularios y modelo relacional.
* Preparar el diagrama BPMN.
* Actualizar la Wiki con las herramientas utilizadas.
* Corregir los estilos `inline` observados en la devolución docente.

## 7. Pendientes

* Crear y completar la API de prueba.
* Adaptar los servicios y componentes para consumir la API.
* Finalizar las historias priorizadas.
* Revisar y corregir el módulo de materias primas.
* Completar las funcionalidades de login y redirección según rol.
* Resolver los pendientes del Sprint 2 que sean necesarios para la entrega.
* Definir quién o quiénes realizarán el diagrama BPMN.
* Completar el diagrama del proceso de orden de producción.
* Revisar y corregir los estilos `inline`.
* Documentar las herramientas utilizadas en la Wiki.
* Asignar formalmente todas las tareas en el planificador.

## 8. Próxima instancia

La siguiente instancia de trabajo estará orientada al desarrollo de la **Evidencia 5**, con especial atención a la integración de la API de prueba y a las historias priorizadas.

El equipo deberá avanzar en paralelo sobre los módulos funcionales, manteniendo una fuente de datos común y coherente para evitar inconsistencias entre las distintas implementaciones.
