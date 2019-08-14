### Enunciado de la práctica
* Nombre del proyecto: **apaw-ep-_nombre-apellido_**.
* Detalles del enunciado en la entrega: `APAW. EP. Diagrama de Clases & API (0%)(OBLIGATORIO)`, junto con su `retroalimentación`.
* [Plantilla de la práctica en: _docs/apaw-ep-template.zip_](docs/apaw-ep-template.zip).

#### Indicar como texto en la subida las siguientes URLs:
* URL de GitHub.
* URL de Travis-CI.
* URL de Sonarcloud.
* URL de Better Code Hub.
* URL del despliegue en Heroku.

#### Criterios de evaluación (ver rúbrica)
* Completud y corrección de lo entregado respecto al enunciado.
* Adecuación de la temporalidad de desarrollo según el enunciado.
* Mantenimiento de calidad del código según Travis-CI, Sonar, Better Code Hub.
* Uso correcto del flujo de trabajo ramificado.
* Commits correctos y completos.
* Gestión adecuada y completa (estimación, tiempo real...) durante el desarrollo.
* Planificación temporal adecuada y equilibrada en el desarrollo.
* Calidad del código.
   * Formatear.
      * Herramienta del IDE.
      * Líneas en blanco.
      * Ordenar métodos.
      * Repasar nombres de clases, métodos, atributos, parámetros y variables.
   * Sencillez del código.
      * Simplificar el código.
      * Estructuras anidadas: <3.
      * Complejidad ciclomática: <8-12.
   * Métricas.
      * Paquete: <20 clases.
      * Clases: <500-200 líneas, <20 métodos.
      * Métodos: <3-5 parámetros, <15 líneas.
      * Cobertura de test: >80%.
   * Eliminar redundancias (copy & paste).
   * Eliminar código muerto.
   * Tratamiento de errores. 
   * Calidad de la arquitectura (GRASP, SOLID, **patrones**...).


Ejercicios
(+2). Factoría con patrón Singleton de una entidad. Se almacenan y se buscan las entidades por la id de la entidad . La factoría no los crea, solo gestiona los objetos. Debe ir con test de prueba
(+2). Builder de una entidad. Debe ir con test de prueba
(+2). Patrón Composite de una entidad . La entidad no puede ser cambiada de su interfaz publico dado. Mediante el método view() se visualiza la id si es una entidad y name (String) si es una agrupación. Debe ir con test de prueba
(+2). Patrón Strategy. Buscar, comprender , explicar y realizar un ejemplo propio de su funcionamiento
(+2). A la Factoría anterior,  aplicarle el patrón Observer, para que cada vez que se añade un objeto nuevo, provoque un evento, es decir, se notifique a todos los observadores.  Debe ir con test de prueba


Establecer las notas en un proyecto de github (To Do) de 8 peticiones del API, con al menos:

Un GET, PUT, PATCH  y DELETE
Un POST con relación 0..1
Un POST con relación 0..n
Una búsqueda (query)
Documentarlo en el README.md y realizar commit. 

Cuando se va a programar una petición del API, se convierte en issue y se trabajará en la rama. Se programa de principio a fin. commit al funcionar con los test. Se debe REFACTORIZAR, commit después de refactorizar

Dos liberaciones de código para producción, a mitad camino (release-1.0.0) y al final (release-1.1.0)



Evaluación
(+2) Preparación del proyecto, 1º API
(+1,5) 2º API al 3º API
(+1,5) 4º API con liberación de la release
(+1) 5º API al 7º API
(+0,5) 8º API
Proyecto de ejemplo: https://github.com/miw-upm/APAW-themes-layers