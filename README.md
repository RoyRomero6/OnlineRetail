# 📊 Análisis de Ventas Online Retail (Power BI)

---

## 📊 Estructura del Dashboard

---

## 📄 Página 1: Análisis Temporal
![Time](Images/Page1.png)

### 🎯 Objetivo
Evaluar el comportamiento del negocio en el tiempo, identificando tendencias, crecimiento y anomalías.

---

### 📌 KPIs

- **Ventas Totales:** 9.75M  
- **Facturas:** 25.90K  
- **Ticket Promedio:** 376.36  
- **Devoluciones:** -896.81K  
- **Tasa de Devolución:** 9.20%  
- **Promedio mensual:** ~749K  

---

### 🔍 Hallazgos Clave

#### 📈 1. Distribución de ventas con sesgo a la derecha

Las ventas no son uniformes:

- La mayoría de los meses se sitúan cerca del promedio (~749K)  
- Septiembre, octubre y noviembre superan significativamente este valor  

👉 **Indica concentración temporal del revenue**

---

#### 🚀 2. Crecimiento acelerado en periodo corto

Agosto → Noviembre muestra incrementos relevantes:

- +20%  
- +49%  
- +5%  
- +36%  

👉 **El crecimiento no es estable, sino acumulado en pocos meses**

---

#### ❌ 3. No se puede afirmar estacionalidad

Aunque noviembre es el pico:

- No existe histórico comparable (solo 1 ciclo anual)

👉 **Conclusión:** no hay evidencia suficiente de estacionalidad  

---

#### 🔥 4. Días outliers de ventas

- Máximo: **14 Nov 2011 (~112K)** *(no es Black Friday)*  
- Segundo: **20 Sep (~109K)**  

👉 **Insight:**  
Los picos de ventas no están asociados a eventos comerciales evidentes  

---

#### 🚨 5. Enero: pico crítico de devoluciones

- **Return Rate:** 23.46%  
- **Devoluciones:** 131K  

👉 **Insight:**  
Fuerte comportamiento post-fiestas (devoluciones posteriores a compras de diciembre)  

---

## 📄 Página 2: Análisis de Tops
![Time](Images/Page2.png)
### 🎯 Objetivo
Analizar la concentración del negocio y detectar riesgos operativos  

---

### 📌 KPIs

- **% Top Clientes:** 23.63%  
- **% Top Productos:** 9.96%  
- **% Devoluciones Top Productos:** 75.96%  

---

### 🔍 Hallazgos Clave

#### 🌍 1. Alta dependencia del Reino Unido

- Ventas: **8.22M (~84%)**  
- Devoluciones: **~92% del total**  

👉 **Insight:**  
Riesgo alto por concentración geográfica  

---

#### 💎 2. Países Bajos: clientes de alto valor

- Ticket promedio: **2818 (el más alto)**  
- Segundo en ventas totales  

👉 **Insight:**  
Segmento premium con alto potencial de retención  

---

#### 📦 3. Devoluciones altamente concentradas

- Top 10 productos → **~76% de devoluciones**  

👉 **Insight:**  
Problemas focalizados, no sistémicos  

---

#### 🚚 4. Producto “POSTAGE” como anomalía

- Top ventas ✅  
- Top devoluciones ❌  

👉 **Insight:**  
Posible problema operativo (logística/precio)  

---

#### 💸 5. Desalineación entre ventas y ticket promedio

- Productos con mayor ticket **no aparecen en top ventas**  

Producto con mayor ticket:

- ~6K en ventas  
- Solo 4 órdenes  
- Únicamente en UK  

👉 **Insight:**  
Productos de alto valor no están escalando  

---

#### 🧠 6. Concentración de clientes

- Top clientes generan **23.63% de ingresos**  

👉 **Insight:**  
Dependencia moderada en clientes clave  

---

## 🧠 Interpretación de Negocio

El análisis revela que el negocio:

- Tiene buen volumen de ventas, pero con **ineficiencias importantes por devoluciones**  
- Presenta **alta concentración** en:
  - tiempo  
  - geografía  
  - productos  
- Posee oportunidades claras en:
  - clientes de alto valor  
  - optimización de productos problemáticos  

---

## 🚀 Herramientas

- Power BI  
- Power Query  
- DAX  
- Modelado estrella  

---

## 🏆 Conclusión

Este dashboard permite:

- Entender **qué está pasando (tiempo)**  
- Identificar **por qué está pasando (tops)**  

Y expone claramente:

- Riesgos operativos (returns)  
- Dependencias estratégicas (UK)  
- Oportunidades de crecimiento (high-value customers)  

---

## 👤 Autor

**Roy Romero**
