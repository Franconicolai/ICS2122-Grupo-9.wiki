# Preset Documentación para Wiki

## [Día y Mes]
**Responsable:** [Nombre del responsable]

### [Nombre de la Tarea / Etapa]

#### Objetivo
[Descripción directa y precisa del propósito de la tarea o etapa desarrollada].

#### Entregables / Acciones Realizadas
* **[Herramienta o Componente 1]:** [Descripción de lo ejecutado o configurado].
  * [Enlace al recurso si aplica]
* **[Herramienta o Componente 2]:** [Descripción de lo ejecutado o configurado].
  * [Enlace al recurso si aplica]

#### Elementos Estructurales (Si aplica)
* **Restricciones:** [Lista de restricciones del modelo o sistema].
* **Indicadores:** [Lista de métricas clasificadas por área técnica, operativa o financiera].
* **Consideraciones Centrales:** [Explicación causal de interdependencias, problemas raíz o reglas de negocio críticas].

#### Enlaces y Anexos
* [Nombre del documento] - [Enlace]

#### Pendientes (Si aplica)
* [Acción específica requerida para finalizar la tarea].

# Documentación de Avances

## 19 de agosto
**Responsable:** Franco Nicolai

Se desarrolló el entorno de trabajo necesario para centralizar la documentación y gestionar el desarrollo del proyecto. Este entorno se compone de dos herramientas principales:

* **Google Drive:** Se habilitó un espacio destinado a almacenar y organizar la documentación del proyecto.
  * [Enlace a Google Drive](https://drive.google.com/drive/folders/1q3ne588TAamvAYnCrG-y4OgG73mBeb6q?usp=drive_link)
* **GitHub:** Se creó el repositorio del proyecto en GitHub, donde se desarrolló el `README` y se realizó la carga de los datos iniciales.
  * [Enlace a GitHub](https://github.com/Franconicolai/ICS2122-Grupo-9)

---

## 21 de agosto
**Responsable:** Franco Nicolai

### Modelo: Etapa 1

#### Objetivo de la etapa
Desarrollar un modelo de optimización que determine simultáneamente qué vuelos debe operar cada aeronave y cómo asignar la carga sobre dichos vuelos, maximizando la eficiencia operativa de la red carguera.

#### Restricciones fundamentales
El modelo incorpora las siguientes restricciones estructurales:
* Capacidad máxima de transporte de cada aeronave.
* Balance de la flota, garantizando que cada avión complete un recorrido cerrado durante el horizonte de planificación.
* Satisfacción de la demanda para cada par origen-destino.
* Conservación del flujo de carga durante el tránsito entre aeropuertos.

#### Indicadores de desempeño preliminares
* **Financieros:**
  * Margen neto semanal.
  * Ingreso / Costo.
* **Operacionales:**
  * Factor de ocupación por vuelo.
  * Cantidad de vuelos vacíos.
  * Densidad por tramo.
  * RATK (Revenue Available Ton-Kilometer): Indicador más utilizado en la industria aérea de carga.
* **Mercado:**
  * Captura de demanda.
* **Optimización:**
  * Gap de optimalidad.
  * Tiempo de resolución.

> *Nota:* Para incorporar más indicadores o justificarlos, es necesario analizar los estudios de [IATA Economics](https://www.iata.org/economics).

#### Consideración central del modelo
El problema está compuesto por dos flujos interdependientes que coexisten sobre una misma red logística:
1. **Flujo de aeronaves:** Determina qué aviones operan cada tramo de la red y cómo se construyen sus rotaciones.
2. **Flujo de carga:** Determina cómo se distribuyen las toneladas entre los vuelos disponibles para satisfacer la demanda.

El principal desafío de modelado consiste en representar correctamente el acoplamiento entre ambos flujos, de modo que la disponibilidad de vuelos determine la capacidad de transporte y, simultáneamente, la asignación de carga influya en la utilización de la red.

Adicionalmente, se busca que la carga no deba ser transportada directamente desde su origen hasta su destino utilizando un único avión, ya que esto resulta ineficiente cuando existe baja demanda en la ruta. En su lugar, se permite que la carga sea trasladada a *hubs* de conexión y posteriormente a su destino.

#### Modelo matemático
* [Ver modelo matemático (Markdown)](https://github.com/Franconicolai/ICS2122-Grupo-9/blob/main/docs/modelo_matematico.md)
* **Pendiente:** Eliminar el archivo `modelo.tex`.