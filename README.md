<div align="center">

# ¡Hola! Soy Wipuchi 👋

### Desarrollador de backend · Java · PostgreSQL · Python

Diseño API y sistemas de datos con foco en trazabilidad, consistencia transaccional y rendimiento. Aquí encontrarás proyectos de portafolio sobre logística, bases de datos y tecnología financiera.

[![GitHub](https://img.shields.io/badge/GitHub-wipuchi--coder-181717?style=for-the-badge&logo=github)](https://github.com/wipuchi-coder)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

</div>

---

## 🚀 Proyectos destacados

### LogiTrack Core — WMS con RFID y analítica de inventario

**2026 · Java 17 · Spring Boot 3 · PostgreSQL · Python/FastAPI · Docker Compose**

Sistema WMS de portafolio para registrar movimientos de inventario, conservar trazabilidad y estimar demanda y reorden por almacén. Incluye una API transaccional en Java 17 y Spring Boot 3 con autenticación JWT, idempotencia RFID por UUID y PostgreSQL con disparadores atómicos. Un servicio analítico en Python/FastAPI calcula clasificación ABC y punto de reorden; los componentes se orquestan con Docker Compose.

**Aptitudes:** Java · Spring Boot · PostgreSQL · Python · FastAPI · Docker · SQL · API REST · JWT

[![Ver repositorio](https://img.shields.io/badge/Ver_repositorio-181717?style=flat&logo=github)](https://github.com/wipuchi-coder/logitrack-core)

### SQL Performance Lab — modelado y optimización en PostgreSQL

**2026 · PostgreSQL · SQL · PL/pgSQL · Docker**

Laboratorio reproducible de modelado relacional en 3FN, carga masiva de 200.000 órdenes y líneas, auditoría JSONB en PL/pgSQL y 12 planes reales de `EXPLAIN ANALYZE` en JSON. Documenta optimizaciones de consultas, incluida una mejora de 1.988 ms a 5,6 ms en consultas con ventanas, y una reducción masiva de espacio mediante índices parciales.

**Aptitudes:** PostgreSQL · SQL · PL/pgSQL · Optimización de Bases de Datos · Docker

[![Ver repositorio](https://img.shields.io/badge/Ver_repositorio-181717?style=flat&logo=github)](https://github.com/wipuchi-coder/sql-performance-lab)

### PayReconcile & DocFlow — pagos, conciliación bancaria y OCR

**2026 · Java · Spring Boot · PostgreSQL · Python/FastAPI · OpenCV · Tesseract · Docker Compose**

Demostración de tecnología financiera para emitir facturas, aplicar pagos idempotentes con control de bloqueos transaccionales y automatizar la conciliación bancaria. Incluye un servicio Python/FastAPI con OpenCV y Tesseract para extraer información mediante OCR de comprobantes. El entorno se orquesta con Docker Compose.

**Aptitudes:** Java · Spring Boot · PostgreSQL · Python · FastAPI · OpenCV · Tesseract OCR · Docker

[![Ver repositorio](https://img.shields.io/badge/Ver_repositorio-181717?style=flat&logo=github)](https://github.com/wipuchi-coder/payreconcile-fintech-api)

---

## Casos de estudio integrales de SQL y analítica de datos (PostgreSQL 16)

| Caso de estudio | Enfoque técnico | Mayor reducción medida con `EXPLAIN (ANALYZE, BUFFERS)` |
|---|---|---:|
| [Operaciones de reparto de comida](https://github.com/wipuchi-coder/food-delivery-operations-sql) | 120.000 pedidos · Modelo 3NF, normalización 1NF de tipos de cocina, Star Schema, crecimiento interanual y análisis de Pareto | 77,3 % de latencia de consulta |
| [Analítica de comercio electrónico de Olist](https://github.com/wipuchi-coder/olist-ecommerce-analytics) | 60.000 pedidos y 72.000 artículos · Conciliación del Star Schema, retención mensual por cohortes y `DENSE_RANK` | 42,8 % de latencia de consulta |
| [Análisis de abandono de clientes de telecomunicaciones](https://github.com/wipuchi-coder/telco-churn-sql-analysis) | 80.000 clientes · Pérdida de ingresos mensuales recurrentes (MRR), `GROUPING SETS`, curvas de supervivencia y recorridos de índices parciales sin acceso a tabla | 87,1 % de tiempo de ejecución |
| [Reglas de detección de fraude financiero](https://github.com/wipuchi-coder/financial-fraud-sql-rules) | 150.000 transacciones · Detección de pruebas masivas de tarjetas, ventanas móviles de Z-score, viajes imposibles y evaluación de precisión y exhaustividad | 60,3 % de latencia de consulta |
| [Analítica de rotación de personal](https://github.com/wipuchi-coder/hr-attrition-people-analytics) | 60.000 empleados · Percentiles de brecha salarial interna, estimación del costo de reemplazo y puntuación de riesgo de rotación | 75,1 % de latencia de consulta |

---

## 📌 Proyectos fijados

| Proyecto | Descripción | Repositorio |
|---|---|---|
| **WMS RFID con Spring Boot y analítica** | Movimientos RFID idempotentes, saldo transaccional en PostgreSQL y analítica ABC/reorden con FastAPI. | [Ver repositorio](https://github.com/wipuchi-coder/logitrack-core) |
| **PostgreSQL: pruebas de rendimiento y EXPLAIN ANALYZE** | 200.000 órdenes, 12 planes JSON y comparaciones reproducibles de consultas, búferes e índices en PostgreSQL. | [Ver repositorio](https://github.com/wipuchi-coder/sql-performance-lab) |
| **API de pagos, conciliación y OCR** | Pagos idempotentes, conciliación bancaria con PostgreSQL y extracción OCR revisable con FastAPI, OpenCV y Tesseract. | [Ver repositorio](https://github.com/wipuchi-coder/payreconcile-fintech-api) |

---

## 📊 Estadísticas de GitHub

<div align="center">

[![Estadísticas de GitHub](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=wipuchi-coder&theme=tokyonight)](https://github.com/wipuchi-coder)
[![Lenguajes más usados](https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=wipuchi-coder&theme=tokyonight)](https://github.com/wipuchi-coder)

</div>

---

<div align="center">

*Construyendo soluciones de backend con datos confiables, procesos trazables y resultados medibles.*

</div>
