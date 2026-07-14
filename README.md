# bi-consulting-ecommerce-datawise
Proyecto Integrador de Business Intelligence (Talento Tech). Auditoría de Data Quality, procesos ETL en Google Sheets y diseño de Dashboard interactivo en Looker Studio para un caso real de e-commerce con +3000 registros.
# 📊 Proyecto Integrador Business Intelligence - Caso E-Commerce (DataWise Consulting)

Este repositorio contiene el desarrollo, documentación y resultados del **Proyecto Final Integrador** realizado durante el programa de formación intensiva en **BI Consulting** dictado por **Talento Tech** (Ministerio de Educación de la Ciudad de Buenos Aires). 

El objetivo principal consistió en asumir el rol de consultores analíticos independientes para la firma ficticia **DataWise Consulting**, con el fin de auditar, transformar y modelar la base transaccional de un e-commerce que superaba los **3.000 registros operativos**, convirtiendo datos fragmentados en insights estratégicos de negocio.

---

## 🛠️ Herramientas y Tecnologías Utilizadas

* **Google Sheets:** Utilizado como repositorio de datos analíticos, motor para la limpieza de datos (Data Cleansing), normalización y modelado relacional (procesos ETL).
* **Looker Studio (antes Google Data Studio):** Utilizado para el diseño, maquetación y arquitectura de visualización del dashboard interactivo.
* **Markdown:** Para la documentación técnica del repositorio.

---

## 📐 Estructura y Fases del Proyecto

### 1. Aseguramiento y Calidad de Datos (Data Quality)
Antes de manipular la información, se diseñó e implementó un checklist riguroso de gobernanza de datos para auditar las dimensiones de **Completitud, Consistencia, Unicidad y Precisión**. 
* **Hallazgos corregidos:** Se identificaron y solucionaron anomalías de origen críticas, tales como dobles nomenclaturas geográficas (ej: redundancias regionales), registros huérfanos y formatos de moneda numéricos bloqueados sintácticamente como texto (impidiendo cálculos agregados).

### 2. Ingeniería de Datos y Procesos de ETL
A partir de múltiples datasets crudos y aislados provistos (*Ventas, Clientes, Productos y Métodos de Pago*), se procedió a realizar las fases de:
* **Extracción e Ingesta:** Consolidación de tablas en una única hoja de cálculo.
* **Transformación:** Limpieza, conversión de tipos de datos, unificación de criterios de negocio y creación de variables derivadas.
* **Carga y Modelado Relacional:** Vinculación lógica de las entidades mediante llaves primarias/foráneas (`IDs`), asegurando un repositorio transaccional único, normalizado y coherente.

### 3. Visualización Dinámica y Storytelling
Conexión de la base integrada a **Looker Studio** para el desarrollo de un panel de control interactivo orientado a la toma de decisiones gerenciales.
* **Componentes del Dashboard:** Incorporación de KPIs principales (Ingresos Totales, Volumen de Operaciones, Ticket Promedio), gráficos de líneas para la estacionalidad temporal de ingresos, gráficos de barras para el rendimiento regional y tablas dinámicas de rotación de stock.
* **Interactividad:** Inclusión de controles avanzados de filtrado por período de tiempo, categoría de producto, estado de compra y región del cliente.

---

## 💡 Hallazgos Críticos de Negocio (Insights)

* **Polarización Geográfica:** Buenos Aires domina de forma absoluta el aparato transaccional concentrando **$32.217** (más de 3.000 operaciones), en contraste extremo con el NOA, que se posiciona como un mercado marginal con apenas **$2.226**.
* **Riesgo en Capital de Trabajo:** Se descubrió que un **14.5% de la facturación anual ($15.080,47) se encuentra retenida en estado "Pendiente"**. Este cuello de botella financiero está fuertemente localizado en Buenos Aires y ligado a transacciones en efectivo, lo que motivó la propuesta estratégica de automatizar alertas de cobro y auditar la rendición de los transportistas.
* **Dualidad de Cartera:** Equilibrio óptimo entre el producto estrella de alto margen (Asado, liderando los ingresos con **$7.596**) y el dinamizador de volumen y alta rotación (Agua Mineral, liderando con **331 unidades**).

---

## 🔗 Entregables y Acceso al Proyecto

* **Dashboard Interactivo:** https://datastudio.google.com/reporting/039ac05d-6240-4215-8af9-57d5a60bc0dd
* **Trabajo final:**(google drive): https://drive.google.com/drive/folders/12Lst3VpHmyA7MQagEzbQS3eGwtkbqYdb?usp=drive_link

---

## 🎓 Certificación y Formación Continua
Este proyecto complementa mi especialización continua en tecnología y análisis de datos, integrándose con mis conocimientos en lógica de programación orientada a datos con **Python** y control de versiones distribuido con **Git/GitHub**.
