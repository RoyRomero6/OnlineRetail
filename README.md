# 📊 Análisis de Ventas Online Retail (Power BI)

## 📌 Descripción General

Este proyecto analiza un dataset de comercio electrónico con el objetivo
de entender el **rendimiento de ventas, comportamiento de clientes,
contribución de productos y patrones de devoluciones**.

El dashboard está diseñado en **dos páginas principales**:

-   **Análisis Temporal (Time)** → Entender el desempeño del negocio en
    el tiempo\
-   **Análisis de Tops (Tops)** → Identificar los principales
    generadores de ingresos y riesgos (devoluciones)

------------------------------------------------------------------------

## 📂 Dataset

-   Fuente: Dataset Online Retail (archivo Excel)
-   Estructura original: **una sola tabla plana**
-   Periodo: **Diciembre 2010 -- Diciembre 2011 (13 meses)**
-   Geografía: Principalmente **Reino Unido**, con presencia en otros
    países

⚠️ El dataset **no contiene información sobre promociones o campañas**,
por lo que los picos de ventas se analizan únicamente desde el
comportamiento transaccional.

------------------------------------------------------------------------

## 🛠️ Modelado de Datos

El dataset fue transformado a un **modelo estrella (Star Schema)**
utilizando **Power Query**.

### ⭐ Estructura del Modelo

**Tabla de hechos:** - Sales (transacciones)

**Tablas de dimensiones:** - Customer - Product - Date - Country

### 🔧 Limpieza de Datos

-   Los valores nulos en CustomerID fueron reemplazados por **-1** para
    mantener la integridad del modelo
-   Estandarización de tipos de datos
-   Creación de tabla calendario para análisis temporal

------------------------------------------------------------------------

## 📊 Estructura del Dashboard

## 📄 Página 1: Análisis Temporal

### 🎯 Objetivo

Entender **cómo se comporta el negocio a lo largo del tiempo**

### 📌 KPIs

-   Ventas Totales: **9.75M**
-   Facturas Distintas: **25.90K**
-   Ticket Promedio: **376.36**
-   Devoluciones Totales: **-896.81K**
-   Tasa de Devolución: **9.20%**
-   Promedio mensual de ventas: **\~749K**

### 📈 Visualizaciones

-   Tendencia de ventas vs promedio
-   Ventas acumuladas
-   \% de crecimiento en el tiempo
-   Tabla mensual de ventas

------------------------------------------------------------------------

## 📄 Página 2: Análisis de Tops

### 🎯 Objetivo

Identificar **concentración de ingresos y focos de riesgo**

### 📌 KPIs

-   \% Ventas Top Clientes: **23.63%**
-   \% Ventas Top Productos: **9.96%**
-   \% Devoluciones Top Productos: **75.96%**
-   Tasa de Devolución: **9.20%**

------------------------------------------------------------------------

## 🔍 Insights Clave

-   Alta tasa de devoluciones (9.2%)
-   Ventas concentradas en pocos meses
-   Dependencia del Reino Unido
-   Devoluciones concentradas en pocos productos
-   Oportunidad en clientes de alto valor

------------------------------------------------------------------------

## 🚀 Herramientas Utilizadas

-   Power BI\
-   Power Query\
-   DAX\
-   Modelado en estrella

------------------------------------------------------------------------

## 👤 Autor

\[Tu Nombre\]
