### :page_with_curl: Enunciado de la práctica
* Nombre del proyecto: **apaw-ep-_nombre-apellido_**.
* Detalles del enunciado en la entrega: `APAW. EP. Diagrama de Clases & API (0%)(OBLIGATORIO)`, junto con su `retroalimentación`.
   * **Crear el proyecto local y remoto**. Preparar un proyecto de gestión (tipo **Scrum**) en GitHub.
   * **1º Issue#**. Crear el ecosistema completo y las 8 end-points en el proyecto de gestión. **Hito: viernes, 4 de octubre, 16:00**.
   * **2º..9º Issue#**. Se deben implementar un **API con 8 end-points**, cada **end-point** asociado a un **issue#** diferente. Deberá tener un GET, PUT, PATCH, DELETE, POST con relación 0..1, POST con relación 0..n y una búsqueda (query). Se debe aplicar la arquitectura dada en la retroalimentación (**layers** VS **resources**).
      * **10º Issue#**. **1ª liberación (v1.0.0-release)**, una vez cerrado el **4º end-point**.
      * **11º Issue#**. **2ª liberación (v1.1.0-release)**, una vez cerrado el **8º end-point**.
   * **12º Issue#**. Aplicar el patrón **Builder**.
   * **13º Issue#**. Aplicar el patrón **Composite**.
   * **14º Issue#**. Aplicar el patrón **Observer**.
   * **15º Issue#**. **3ª liberación (v1.2.0-release)**, una vez cerrado los patrones.
   * Además, se podrán utilizar las issues adicionales que se consideren convenientes.

### :dvd: [Plantilla de la práctica en: _docs/apaw-ep-template.zip_](docs/apaw-ep-template.zip)

### :dvd: [Proyecto de ejemplo: _https://github.com/miw-upm/apaw-ep-themes_](https://github.com/miw-upm/apaw-ep-themes)

### :clap: Entraga de la práctica
Indicar como texto en la subida de la práctica las siguientes URLs:
* URL de GitHub.
* URL de Travis-CI.
* URL de Sonarcloud.
* URL de Better Code Hub.
* URL del despliegue en Heroku.
> **NOTA. Acordarse de dar al botón de envío**.

### :ballot_box_with_check: Criterios de evaluación (ver rúbrica)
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
