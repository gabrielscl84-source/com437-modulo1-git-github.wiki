# MedAlert - Wiki de instrucciones

## 1. Propósito

Esta Wiki documenta de manera progresiva los conceptos aprendidos en COM
437 y su aplicación al proyecto **MedAlert**. El objetivo es que otro
estudiante pueda comprender cómo se relacionan el diseño, la
arquitectura, los datos y la comunicación dentro de una aplicación
Android sencilla.

## 2. Definición del problema

MedAlert busca organizar información personal sobre medicamentos. El
usuario debe poder registrar un medicamento, consultar sus datos,
modificarlo cuando sea necesario y eliminarlo. También se contempla una
ficha básica de emergencia.

## 3. Wireframes

Un wireframe representa la organización de una pantalla antes de
programarla. En MedAlert se utilizan como guía para:

-   Pantalla principal.
-   Lista de medicamentos.
-   Formulario de alta/edición.
-   Ficha de emergencia.

El wireframe permite decidir qué información aparece primero, dónde se
ubican las acciones y cómo se mueve el usuario entre pantallas.

## 4. Arquitectura Android

Una aplicación mantenible debe evitar concentrar todas las
responsabilidades en una sola pantalla. En MedAlert se separan
conceptualmente:

-   **Interfaz de usuario:** presenta datos y recibe acciones.
-   **Lógica de navegación:** controla el paso entre pantallas.
-   **Datos:** conserva y recupera los registros locales.

Activities, Fragments e Intents permiten organizar la interacción y
navegación de la aplicación según las necesidades del proyecto.

## 5. Diseño y Material Design

La interfaz debe ser comprensible y consistente. Para MedAlert se
priorizan:

-   Jerarquía visual clara.
-   Botones con acciones reconocibles.
-   Formularios breves.
-   Listas o tarjetas para medicamentos.
-   Retroalimentación visual después de agregar, editar o eliminar
    información.
-   Uso moderado de elementos para evitar sobrecarga.

## 6. Bases de datos y CRUD

Los datos deben persistir después de cerrar la aplicación. Los registros
de medicamentos se organizan mediante cuatro operaciones fundamentales:

1.  **Create:** crear un nuevo medicamento.
2.  **Read:** recuperar y mostrar registros.
3.  **Update:** modificar un registro existente.
4.  **Delete:** eliminar un medicamento.

La estructura de datos debe corresponder con los campos mostrados en el
wireframe y en los formularios.

## 7. SMS en Android

El SMS puede utilizarse para enviar información desde una aplicación,
pero requiere considerar permisos y privacidad. En MedAlert se plantea
únicamente como una extensión opcional para compartir información
seleccionada por el usuario.

Antes de incorporar SMS se debe:

-   Definir exactamente qué información se enviará.
-   Solicitar únicamente los permisos necesarios.
-   Evitar incluir datos sensibles innecesarios.
-   Informar al usuario de la acción.
-   Mantener la función separada del núcleo CRUD.

## 8. Flujo propuesto de MedAlert

**Inicio -\> Medicamentos -\> Agregar/Editar -\> Guardar -\> Lista
actualizada**

**Inicio -\> Ficha de emergencia -\> Consultar/Editar -\> Guardar**

Una futura función opcional podría permitir seleccionar información y
preparar un mensaje para un contacto, siempre bajo control del usuario.

## 9. Control de versiones

Git y GitHub permiten registrar el desarrollo del proyecto. Cada cambio
relevante debe incluir un commit descriptivo. El archivo `CHANGELOG.md`
resume los cambios pasados, actuales y futuros.

Ejemplo de commit para este avance:

`docs: actualizar MedAlert con avance M6 y changelog`

## 10. Estado actual

MedAlert se encuentra en desarrollo. El alcance vigente es una
aplicación sencilla con CRUD local de medicamentos, ficha básica de
emergencia, interfaz coherente y documentación progresiva.

## 11. Próximos pasos

-   Completar las pantallas.
-   Verificar persistencia local.
-   Probar creación, lectura, edición y eliminación.
-   Revisar navegación y validación de campos.
-   Actualizar documentación.
-   Preparar la versión final para el módulo 8.
