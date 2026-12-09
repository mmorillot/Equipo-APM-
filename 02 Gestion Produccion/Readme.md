<div align="center">
  <h1>Gestión y Evaluación de la Producción</h1>
  <h3><i>Línea de Quesos — OwlTech Automation</i></h3>
</div>

---

## Objetivo del Módulo
Este documento consolida el análisis operativo de la línea de quesos frescos. A través de la simulación de eventos discretos (Siemens Tecnomatix Plant Simulation), evaluamos el desempeño actual del sistema productivo, identificamos restricciones (cuellos de botella) y cuantificamos el impacto técnico-económico de nuestra propuesta de Transformación Digital Industrial.

---

## 1. Parámetros Operativos y de Producción

El modelo se basa en un esquema de producción por lotes ("días de campaña") con una asignación específica de materia prima.

### 1.1 Capacidad y Demanda Diaria
* **Materia prima diaria:** 16000 L/día.
* **Cantidad de queso diario:** 1488 kg/día.
* **Tiempo Disponible de Turno ($T_D$):** 480 minutos - 30 minutos (inactividad planeada) = **450 minutos/día**.

Con la masa base de 1488 kg, la demanda diaria ($D$) varía según la referencia a producir en la campaña:
* **Doble crema (500 g):** 1076 unidades/día.
* **Campesino (500 g):** 1264 unidades/día.
* **Costeño (500 g):** 636 unidades/día.


## 2. Simulación en Siemens Tecnomatix Plant Simulation

Para desarrollar la simulación se tomó como referencia la información disponible sobre la planta, con el propósito de representar las operaciones involucradas en la elaboración de los tres tipos de queso. Para cada equipo se definieron los tiempos de procesamiento y las condiciones de funcionamiento, incluyendo fallas, pausas y tiempos de preparación. También se establecieron las rutas y características particulares de cada producto, así como otros parámetros que pudieran afectar el comportamiento del proceso y el desempeño general de la planta.

El objetivo fue construir un modelo que se aproximara lo mejor posible a las condiciones reales de operación y que permitiera analizar el flujo de producción e identificar posibles restricciones del sistema.

La línea de producción inicia con la recepción de la leche en un tanque, seguida de una evaluación de calidad para verificar sus condiciones de ingreso. Posteriormente, se realizan los ajustes de acidez y, en el caso del queso doble crema, la estandarización del contenido de grasa.

A continuación, la leche pasa por el proceso de pasteurización, cuyas condiciones de tiempo y temperatura varían según el tipo de queso que se va a elaborar. Después se realiza el enfriamiento de la leche y la adición de los componentes necesarios para su coagulación.

Una vez obtenido el cuajo, el proceso continúa de acuerdo con las características de cada producto. Dependiendo del tipo de queso, se realizan operaciones de lavado, salado o maduración del cuajo. Para el queso doble crema se incluye adicionalmente la etapa de hilado, mientras que los otros dos productos no requieren esta operación. Posteriormente, el queso pasa por el pesaje y moldeo.

Después del moldeo, los productos ingresan a una etapa de almacenamiento en condiciones de temperatura controlada, durante el tiempo necesario para que adquieran la consistencia y forma deseadas. Una vez finalizado este periodo, se retiran de los moldes y pasan a las etapas de empaque y encanastillado para su despacho al proveedor final. Finalmente, se realiza una verificación de la calidad del producto terminado.

<div align="center">
  
| Proceso                   | Tiempo de procesamiento [min] | Disponibilidad [%] |
|---------------------------|------------------------------:|-------------------:|
| Recepción                 | 30                            | 98,54              |
| Inspección inicial        | 10                            | 98,54              |
| Estandarización de acidez | 15                            | 95,00              |
| Estandarización de grasa  | 20                            | 75,10              |
| Pasteurización            | 25-36                         | 73,23              |
| Enfriamiento              | 20-25                         | 90,00              |
| Cuajado                   | 60-90                         | 90,00              |
| Lavado                    | 10                            | 99,00              |
| Madurado                  | 15                            | 99,00              |
| Salado                    | 10                            | 99,00              |
| Hilado                    | 20                            | 90,00              |
| Pesaje y moldeo           | 80                            | 85,00              |
| Refrigeración             | 180                           | 95,00              |
| Empaquetado               | 20                            | 74,38              |
| Inspección final          | 10                            | 98,54              |
| Encanastillado            | 20                            | 99,00              |

</div>

### Modelo de la línea de producción




Una vez construido el modelo de la línea de producción, se ejecutó la simulación durante un periodo equivalente a una semana laboral, considerando cinco días productivos y un turno de trabajo por día. A partir de esta ejecución se obtuvieron los registros de funcionamiento de cada máquina y proceso, incluyendo sus tiempos de operación, espera, bloqueo, fallas y demás estados.

<div align="center">

<img width="800" alt="Modelo de la línea de producción" src="https://github.com/user-attachments/assets/39e22824-5be4-4744-806d-9bfd3863cadb" />

<img width="800" alt="Resultados de la simulación" src="https://github.com/user-attachments/assets/27e46652-d2ff-45d5-807f-b3edced57d6b" />

</div>

En los resultados se identifican dos puntos de restricción importantes en el flujo de producción. El primero se encuentra en las etapas iniciales del proceso, donde se presentan bloqueos asociados a la disponibilidad del pasteurizador y de la caldera que suministra la energía térmica necesaria para su funcionamiento. Esta situación afecta el flujo de materiales hacia las operaciones posteriores.

El segundo punto se encuentra en la etapa de pesaje y moldeo. La elevada ocupación de esta estación, junto con los bloqueos registrados en la hiladora, evidencia una restricción en esta parte de la línea. Esto sugiere que la capacidad de procesamiento de pesaje y moldeo puede resultar insuficiente frente al flujo de unidades que recibe de las operaciones anteriores, generando acumulaciones y afectando la continuidad del proceso.


Además de los resultados obtenidos mediante la simulación, se consolidaron los principales indicadores de desempeño (KPI) del proceso actual, tomando como referencia el escenario sin automatización. Estos indicadores permiten evaluar el comportamiento general de la línea de producción y sirven como punto de partida para comparar los resultados de las mejoras propuestas.

<div align="center">

| Indicador                     | No automatizado |
|-------------------------------|----------------:|
| Disponibilidad                | 55,7%           |
| Rendimiento                   | 95,0%           |
| Calidad                       | 96,0%           |
| OEE                           | 50,8%           |
| Tiempo de ciclo equivalente   | 9,24            |
| Ciclo ideal                   | 7,83            |
| Throughput                    | 2805            |

</div>


### Modelo de la línea de producción post-automatización

<div align="center">

<img width="800"  alt="image" src="https://github.com/user-attachments/assets/99b770b4-5f06-4275-aab6-b659f9445f06" />

</div>

Luego de implementar las mejoras propuestas en el proceso, se logró aumentar la disponibilidad de la línea mediante la reducción de las esperas asociadas a las restricciones de capacidad identificadas. Asimismo, se buscó mejorar el rendimiento mediante la incorporación de maquinaria que permita reducir la dependencia de tareas manuales, las cuales pueden generar pérdidas de rendimiento y variaciones en el proceso.



Una de las principales modificaciones se realizó en la etapa de pesaje y moldeo, mediante la incorporación de maquinaria que favorece la continuidad de la producción. Adicionalmente, se contempla el uso de una chequeadora para verificar el peso de los productos y reducir las pérdidas ocasionadas por sobrepesos, contribuyendo también a mantener una mayor uniformidad en el producto terminado.

A continuación, se presenta el nuevo esquema del proceso productivo y los resultados obtenidos después de implementar las mejoras en el modelo de simulación de Tecnomatix Plant Simulation.


<div align="center">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/232de3a2-bdb0-43dc-83b6-cb59ea6c757d" />
</div>

Con las modificaciones incorporadas al modelo de simulación, se realizó una nueva evaluación del desempeño de la línea de producción. Los resultados muestran mejoras en los principales indicadores, especialmente en la disponibilidad, el rendimiento y la calidad. A continuación, se presentan los KPI obtenidos para el escenario automatizado, que permiten comparar su comportamiento frente al proceso inicial.

<div align="center">
  
| Indicador                     | Proceso automatizado |
|-------------------------------|---------------------:|
| Disponibilidad                | 60,7%                |
| Rendimiento                   | 98,0%                |
| Calidad                       | 98,0%                |
| OEE                           | 58,3%                |
| Tiempo de ciclo equivalente   | 8,82                 |
| Ciclo ideal                   | 6,92                 |
| Throughput                    | 3000                 |

</div>



## Análisis del flujo de valor (VSM)

Con el propósito de analizar el comportamiento de la línea de producción de quesos e identificar oportunidades de mejora, se elaboró un mapa de flujo de valor (VSM) para representar las operaciones, los tiempos asociados a cada etapa y el flujo de materiales a lo largo del proceso. Se plantearon dos escenarios: el primero corresponde al estado actual de la planta, sin automatización, y el segundo representa el estado posterior a la incorporación de las mejoras propuestas en el modelo de simulación.

### VSM del estado actual

<div align="center">

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2c6d0598-4b3f-4468-872d-1519a3a0ea40" />

</div>

El primer mapa permite visualizar la secuencia de operaciones de la línea de producción en sus condiciones iniciales, desde la recepción de la leche hasta la inspección y despacho del producto terminado. En este escenario se identifican las etapas que presentan mayores tiempos de procesamiento, así como las restricciones de capacidad, las pérdidas de disponibilidad y las acumulaciones de producto entre operaciones.

El análisis de este estado permite identificar las principales restricciones de la línea de producción. Entre ellas, se destaca la etapa de pesaje y moldeo, que presenta una elevada ocupación y limitaciones en su capacidad de procesamiento, generando acumulaciones de producto y afectando la continuidad del flujo. Este hallazgo permite establecer los puntos críticos del proceso y sirven como base para plantear las mejoras orientadas a incrementar la capacidad y el desempeño general de la línea.

### VSM del escenario automatizado

<div align="center">
  
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/e83bdc10-36df-4d36-9c43-ba6f71590ccc" />

</div>

El segundo mapa representa el flujo de valor después de incorporar las mejoras propuestas en el proceso productivo. En este escenario se consideran las modificaciones realizadas en el modelo de simulación, orientadas a reducir las restricciones identificadas, mejorar la continuidad del flujo de materiales y disminuir las pérdidas asociadas a las operaciones.

Al comparar ambos escenarios se observa una mejora en los indicadores de desempeño de la línea. La disponibilidad aumenta del 55,7 % al 60,7 %, el rendimiento pasa del 95 % al 98 % y la calidad mejora del 96 % al 98 %. Como resultado, el OEE aumenta del 50,8 % al 58,3 %. Asimismo, la producción obtenida pasa de 2.805 a 3.000 unidades y el tiempo de ciclo equivalente disminuye de 9,24 a 8,82.

