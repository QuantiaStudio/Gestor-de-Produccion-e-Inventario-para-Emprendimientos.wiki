## Novedades para Corrección
### Evidencia 3

#### Recursos utilizados

Para el desarrollo de la interfaz se tomó como referencia una plantilla de sidebar disponible en:

https://bootstrapexamples.com/@alaric-sloane/collapsible-sidebar

De dicha referencia se utilizó únicamente la estructura base del componente. Posteriormente se realizaron modificaciones para adaptarlo a los requisitos funcionales y de diseño definidos para el proyecto y a las consignas establecidas por la cátedra.

Entre las modificaciones realizadas se incluyen:

* Eliminación de dependencias externas incluidas en la plantilla original.
* Eliminación del código JavaScript utilizado para la interacción del componente.
* Adaptación completa del diseño visual al estilo definido para la aplicación.
* Reestructuración del código para cumplir con el requisito de no utilizar frameworks, librerías externas ni código JavaScript adicional.

#### Uso de herramientas de Inteligencia Artificial

Se utilizaron herramientas de Inteligencia Artificial (Copilot) como apoyo durante el desarrollo, principalmente para automatizar tareas repetitivas y reducir tiempos de implementación.

Algunos ejemplos de uso fueron:

* Generación de bloques repetitivos de código HTML a partir de una estructura previamente diseñada por el equipo.
* Completar filas o columnas de tablas cuando la estructura ya estaba definida y solamente variaba el contenido.
* Replicación de modales con el mismo diseño visual pero con información correspondiente a distintos productos o elementos del sistema.

En todos los casos, la estructura, diseño, organización y contenido base fueron desarrollados previamente por el equipo. La Inteligencia Artificial fue utilizada únicamente como herramienta de asistencia para evitar tareas manuales repetitivas, sin intervenir en las decisiones de diseño, análisis o implementación del proyecto.

#### Observaciones y mejoras pendientes

Durante las pruebas finales identificamos algunos detalles visuales menores en determinadas pantallas, así como algunos ajustes de maquetación que pueden mejorarse. Somos conscientes de estas situaciones y se encuentran registradas para ser corregidas en las próximas iteraciones del proyecto.

Asimismo, se detectaron algunos errores puntuales en las validaciones realizadas con las herramientas de W3C. Si bien el equipo revisó los resultados obtenidos, por cuestiones de tiempo y priorización de tareas no fue posible resolver la totalidad de las observaciones antes de la fecha de entrega. Estos errores se encuentran identificados y serán corregidos en la próxima versión del proyecto.

De manera similar, algunas páginas presentan observaciones en las métricas de Lighthouse para dispositivos móviles. Si bien la interfaz fue desarrollada siguiendo criterios responsive y puede utilizarse correctamente en distintos tamaños de pantalla, aún existen aspectos de optimización pendientes que serán abordados en las próximas etapas de desarrollo.

El equipo es consciente de estos puntos y los considera parte del trabajo de mejora continua del proyecto. Debido a las limitaciones de tiempo de la presente entrega, se priorizó la implementación de funcionalidades, la documentación requerida y la integración general del sistema, dejando estas correcciones técnicas para una próxima iteración.



### Evidencia 4

#### Modelado de la base de datos

Para esta etapa se realizó el modelado de la base de datos del sistema, definiendo las entidades, atributos y relaciones necesarias de acuerdo con los requerimientos funcionales y las Historias de Usuario del proyecto.

El diseño y análisis del modelo fueron realizados por el equipo de trabajo, definiendo la estructura de las entidades, sus atributos y las relaciones existentes entre ellas.

A partir de este diseño se elaboraron dos representaciones del modelo:

* **Diagrama Entidad-Relación (E-R):** representación conceptual del modelo, utilizando entidades, atributos, relaciones y cardinalidades.
* **Diagrama Entidad-Relación (DER):** representación del modelo de datos con sus entidades, atributos, claves y relaciones.

#### Uso de herramientas de Inteligencia Artificial

Para la generación de los diagramas se utilizó **ChatGPT** como herramienta de asistencia.

El equipo proporcionó previamente el diseño y la estructura del modelo de datos y, a partir de esta información, se utilizó la herramienta para generar el código necesario para representar los diagramas en las plataformas seleccionadas.

La Inteligencia Artificial fue utilizada principalmente para transformar el diseño previamente definido por el equipo en código compatible con las herramientas de diagramación, facilitando su generación y posterior modificación.

Las plataformas utilizadas fueron:

* **dbdiagram.io:** utilizada para generar el Diagrama Entidad-Relación (DER) a partir del código proporcionado.
* **Mermaid:** utilizada para generar el modelo Entidad-Relación (E-R) mediante código.

El diseño de las entidades, atributos, relaciones y cardinalidades fue definido previamente por el equipo. La herramienta de Inteligencia Artificial se utilizó como apoyo para la implementación del código correspondiente y la representación gráfica del modelo. 

#### Recursos utilizados

Como parte de la documentación del proceso, se adjuntan los códigos utilizados para la generación de ambos diagramas:

* **Código del DER:** utilizado en dbdiagram.io para generar la representación del modelo de datos.
* **Código del E-R:** utilizado en Mermaid para generar la representación conceptual del modelo.

Estos recursos permiten consultar la estructura utilizada para generar los diagramas y facilitan su actualización ante futuras modificaciones del modelo.

#### Consideraciones sobre el proceso de trabajo

Debido a las limitaciones de tiempo de la presente entrega y a las distintas situaciones que afectaron el desarrollo durante esta etapa, el equipo priorizó optimizar aquellas tareas que podían realizarse de manera asistida sin comprometer las decisiones propias del proyecto.

En este contexto, se decidió utilizar Inteligencia Artificial como herramienta de apoyo para la generación del código correspondiente a los diagramas, evitando invertir tiempo de manera manual en la escritura y estructuración del código necesario para las plataformas de diagramación.

Esta decisión permitió al equipo concentrar el tiempo disponible en el análisis del modelo, la revisión de las entidades y relaciones, la validación de la estructura y el cumplimiento de los demás requerimientos de la entrega.

El uso de esta herramienta no reemplazó el trabajo de análisis y diseño realizado por el equipo, sino que permitió agilizar una parte específica del proceso de implementación y representación del modelo.

### [MMD (Mermaid Syntax Code)](https://docs.google.com/document/d/1xuATPCvXgYMz-pTZyP2eXDBzauNahujpU9XqdROuaJA/edit?usp=drive_link)
### [MySQL Code](https://docs.google.com/document/d/1TAlrTIu5OmO_vb2tWeE7S_QX78fXsSI5lNl8yUaCGBA/edit?usp=drive_link)


# Herramienta utilizada para creación del Diagrama BPMN
Para diagramar el BPMN utilizamos el programa Bizagi Modeler
#### https://www.bizagi.com/es/plataforma/modeler