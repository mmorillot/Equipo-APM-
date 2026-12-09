# Análisis Financiero: Automatización Integral de la Línea 2 de Quesos

**Proyecto:** Automatización de la Línea 2 de quesos (Equipos de proceso, Control PLC/SCADA, Inspección de Calidad y Gemelo Digital)  
**Proveedor / Integrador:** OwlTech Automation (Base: Oferta N.° OT-L2-2026-001)  
**Enfoque del Análisis:** Escenario recomendado **sin celda robotizada de encanastillado** vs. evaluación de inclusión del robot  
**Fecha:** 08 de diciembre de 2026  

---

## 1. Enfoque Estratégico: Automatización de la Línea 2 (Sin Celda Robotizada)

El modelo financiero de OwlTech Automation permite evaluar la modernización de la Línea 2 bajo dos configuraciones: con y sin la celda robotizada de encanastillado (factor de escenario $1$ o $0$). Al analizar la estructura de costos y beneficios, se evidencia que **el verdadero motor de valor del proyecto radica en la automatización del proceso productivo, el control secuencial y la metrología en línea**, y no en la robotización del encanastillado.

Al ejecutar el proyecto **sin la celda robotizada**, la empresa logra:
* **Conservar el 81.4% de los beneficios brutos anuales** (\$299.0 millones COP/año) mediante la mejora del $\text{OEE}$, el control de sobrepeso (*giveaway*) y la reasignación de mano de obra de proceso.
* **Reducir drásticamente el CAPEX inicial**, eliminando el subsistema más costoso del presupuesto (la celda robotizada representa el **34.6%** del costo directo, equivalente a \$374.9 millones COP en precio de venta, además de ahorros adicionales en licencias, importación e ingeniería).
* **Disminuir la complejidad operativa y el OPEX anual**, evitando costos recurrentes de mantenimiento especializado del robot, consumibles de vacío y consumo energético adicional en cuarto frío.

---

## 2. Parámetros Base de Operación

| Categoría | Parámetro | Valor | Unidad / Descripción |
| :--- | :--- | :---: | :--- |
| **Financieros** | Tasa de Cambio (TRM) | \$3,481.25 | COP/USD |
| | Horizonte de Evaluación | 5 | Años |
| | Tasa de Interés de Oportunidad ($\text{TIO}$ / $\text{WACC}$) | 13.50% | % E.A. (sector lácteo Colombia) |
| | Impuesto sobre la Renta Corporativa | 35.00% | Tarifa estatutaria vigente |
| **Operativos** | Régimen de Planta | 208 | días/año (1,664 h/año, 2 turnos de 8 h) |
| | Producción Diaria | 1,488 | kg/día (2,976 unidades/día) |
| | Tarifa de Energía Industrial | \$850 | COP/kWh |
| | Mejora de Eficiencia ($\text{OEE}$) | 50.8% $\rightarrow$ 58.3% | +14.8% mejora relativa de producción |

---

## 3. Alcance e Inversión (CAPEX) del Escenario Sin Robot

Prescindir de la celda robotizada permite concentrar el capital en los subsistemas de mayor retorno operativo y menor riesgo financiero:

| Cat. | Subsistema Incluido (Línea 2 sin Robot) | Costo Directo (COP) | Precio de Venta* (COP) | Aporte Clave |
| :---: | :--- | :---: | :---: | :--- |
| **B** | Equipos de proceso de la Línea 2 | \$261,957,813 | \$330,066,844 | Moldeadora, prensa, túnel, empacadora, CIP, compresor |
| **C** | Control, instrumentación y comunicaciones | \$81,688,679 | \$102,927,736 | PLC CompactLogix 5380, SCADA Node-RED, sensores |
| **D** | Inspección de calidad en línea | \$22,210,375 | \$27,985,073 | Checkweigher AISI 304L ($\pm 0.5\text{ g}$) y rechazo |
| **E** | Licencias de software (sin RobotStudio) | \$19,836,250 | \$24,993,675 | Studio 5000, NX MCD (prorrateo), Node-RED |
| **F** | Comercio exterior (proporcional sin robot) | *Reducido* | *Reducido* | Se elimina flete, seguro y arancel de equipos de la celda |
| **G** | Ingeniería, programación y servicios | *Reducido* | *Reducido* | Se eliminan 352 h de diseño/simulación de celda (\$5.57 M directo) |

*\*Precio de venta incluye imprevistos (5%) y margen AIU del integrador (20%), antes de IVA.*

**Ahorro directo en CAPEX al no comprar el robot:** Se evita un desembolso mínimo de **\$374,892,919 COP** (precio de venta de la celda), más **\$14,913,675 COP** de la licencia de *RobotStudio Premium*, más la proporción correspondiente de comercio exterior e ingeniería robótica, reduciendo la inversión total en **más de \$400 millones COP** frente a los \$1,082,872,551 COP del proyecto completo.

---

## 4. Beneficios y Eficiencia Operativa Sin Celda Robotizada

### 4.1. Fuentes de Beneficio que se Conservan
La automatización de la Línea 2 sin el robot captura las tres fuentes de valor más sólidas del proyecto:

| Ítem | Fuente de Ahorro / Beneficio | Justificación Técnica | Ahorro Anual (COP) | % del Beneficio Total |
| :---: | :--- | :--- | :---: | :---: |
| **4.7** | **Aumento de producción por mayor OEE** | Cambios de receta automáticos (ISA-88), transiciones GRAFCET y mantenimiento preventivo | **\$184,559,363** | **61.7%** |
| **4.1** | **Mitigación de sobrepeso (*giveaway*)** | Recuperación de $6.5\text{ g/unidad}$ en 2,976 unidades/día mediante *checkweigher* | **\$81,275,750** | **27.2%** |
| **4.3** | **Mano de obra del proceso automatizado** | Reasignación de 1 operario en llenado, corte, moldeo y prensado comandados por PLC | **\$33,180,000** | **11.1%** |
| | **TOTAL BENEFICIO ANUAL (SIN ROBOT)** | **Base operativa de alto impacto** | **\$299,015,113** | **100.0%** |

### 4.2. Reducción en Costos Operativos (OPEX)
En el escenario completo, el OPEX asciende a \$56,533,396 COP/año. Al operar **sin la celda robotizada**, se eliminan directamente:
* Mantenimiento preventivo certificado del robot ABB IRB 1600: **-\$2,500,000 COP/año**.
* Consumibles de vacío (ventosas EPDM Schmalz): **-\$2,400,000 COP/año**.
* Consumo eléctrico asociado al robot ($1.80\text{ kW}$), rodillos/indexadores ($0.80\text{ kW}$) y demanda neumática de ventosas/apilador: ahorro estimado superior a **\$3.6 millones COP/año**.

Esto mantiene los costos operativos concentrados únicamente en la energía de proceso ($18.0\text{ kW}$), mantenimiento de equipos de proceso (\$5.24 M), calibración metrológica (\$3.50 M), compresión (\$3.60 M) y soporte técnico (\$4.50 M).

---

## 5. Evaluación Comparativa: ¿Por qué se descarta la Celda Robotizada?

Al contrastar el escenario base de automatización de la Línea 2 contra la inclusión de la celda robotizada, los indicadores financieros del proyecto completo demuestran que el robot **deteriora la viabilidad económica**:

| Indicador Financiero (Proyecto con Robot) | Resultado | Criterio Exigido | Estado |
| :--- | :---: | :---: | :---: |
| **Inversión Inicial ($I_0$)** | \$1,082,872,551 COP | — | Alta exposición de capital |
| **Valor Presente Neto ($\text{VPN}$)** | **(\$3,362,887) COP** | $\text{VPN} > \$0$ | **NO VIABLE** |
| **Tasa Interna de Retorno ($\text{TIR}$)** | **13.38% E.A.** | $\text{TIR} > 13.50\%$ | **NO RENTABLE** |
| **Margen de Seguridad ($\text{TIR} - \text{TIO}$)** | **-0.12%** | $> 5.00\text{ pp}$ | **NEGATIVO** |
| **Payback Simple** | **3.90 años** | $< 3.5$ años | **NO CUMPLE** |
| **Payback Descontado** | **No se recupera** | $< 4.5$ años | **NO CUMPLE** |
| **ROI Acumulado (5 años)** | **48.15%** | $> 50.0\%$ | **NO CUMPLE** |

Los beneficios exclusivos que aportaría la celda robotizada suman apenas **\$68,180,000 COP/año** (1 operario de encanastillado: \$33.18 M, reducción de mermas de empaque: \$20.0 M y reducción de costos ARL: \$15.0 M), cifra insuficiente para amortizar una inversión incremental superior a los \$400 millones COP en un horizonte de 5 años.

---

## 6. Decisión Final

> **CONCLUSIÓN: NO SE COMPRA LA CELDA ROBOTIZADA.**  
> Por los motivos financieros y operativos expuestos anteriormente, **la empresa decide no adquirir la celda robotizada de encanastillado en este momento**, dado que no resulta rentable bajo el régimen actual de producción (destruye valor con un $\text{VPN}$ negativo, ofrece una $\text{TIR}$ inferior a la $\text{TIO}$ del $13.50\%$ y no logra recuperar el capital en términos reales dentro del horizonte de 5 años).  
> 
> La recomendación estratégica es **priorizar la automatización de la Línea 2 sin el robot** (equipos de proceso, PLC/SCADA y *checkweigher*), capturando más del 81% de los beneficios proyectados con una inversión sustancialmente menor, y dejar abierta la posibilidad de integrar el encanastillado robotizado en una fase futura únicamente si la planta incrementa su volumen de producción o días laborales al año.