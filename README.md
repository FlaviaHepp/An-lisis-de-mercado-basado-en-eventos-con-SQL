# 📊Análisis de mercado basado en eventos con SQL

## 📌Descripción

Este repositorio presenta una colección de análisis cuantitativos orientados a eventos de mercado, desarrollados íntegramente en SQL, con foco en tendencia, volatilidad, impacto de noticias y comportamiento sectorial.

El proyecto convierte datos técnicos y eventos exógenos (noticias) en insights estructurados y accionables, útiles para market research, risk analysis y estrategias event-driven.

## 🎯Objetivos del Proyecto

- Analizar la robustez de las tendencias de mercado
- Medir el impacto de eventos y noticias sobre la volatilidad
- Evaluar la respuesta sectorial ante shocks informativos
- Detectar distribuciones extremas (kurtosis) en contextos de alta incertidumbre
- Demostrar uso avanzado de SQL aplicado a finanzas

## 🧠Enfoque Analítico

El proyecto se apoya en:
- Indicadores técnicos (ADX, volatilidad histórica)
- Volatilidad implícita como proxy de expectativa del mercado
- Análisis pre vs. post evento
- Métricas de distribución (kurtosis)
- Agregaciones a nivel activo y sector
- Clasificaciones interpretables para toma de decisiones

Las preguntas clave que aborda el repositorio incluyen:
- ¿Qué activos presentan tendencias confiables?
- ¿Cómo reaccionan la volatilidad histórica e implícita ante noticias?
- ¿Qué sectores amortiguan o amplifican shocks informativos?
- ¿Cuándo aparecen colas extremas en la distribución de retornos?

## 🗂️Contenido del Repositorio

📁 Insights Principales

- Clasificación de Tickers por Robustez de la Tendencia (ADX)
- Segmentación de activos según fuerza de tendencia.
- Clasificación de Eventos por Volatilidad Post-Evento
- Evaluación del impacto de eventos sobre la volatilidad futura.
- Cobertura de la Volatilidad Sectorial por Eventos
- Análisis del efecto de eventos a nivel sector.
- Cobertura de Noticias y Volatilidad Implícita (Kurtosis)
- Estudio del impacto informativo en la volatilidad implícita y la aparición de colas extremas.

Cada insight está implementado como un query SQL independiente, orientado a una hipótesis concreta.

## 🧮Tecnologías Utilizadas

- SQL
- Bases de datos relacionales
- Diseño compatible con PostgreSQL / MySQL / BigQuery

## 🗃️Modelo de Datos (conceptual)

- tickers
- ticker_id
- nombre_empresa
- sector
- indicadores_tecnicos
- ticker_id
- fecha
- ADX, volatilidad, métricas estadísticas
- eventos / noticias
- ticker_id
- fecha_evento
- tipo_evento / tipo_noticia
- volatilidad_implicita
- ticker_id
- fecha
- métricas implícitas

## 📈Casos de Uso

- Screening de activos para trend following
- Análisis event-driven de riesgo
- Evaluación de impacto de noticias
- Análisis sectorial de shocks
- Research cuantitativo exploratorio

## ⚠️Consideraciones

- Los indicadores técnicos no predicen dirección
- Los efectos de eventos pueden ser no lineales

Se recomienda complementar con:
- gestión de riesgo
- análisis macro
- validación histórica (backtesting)

## 🚀Posibles Extensiones

- Backtesting de estrategias event-driven
- Integración con Python / BI
- Alertas automáticas ante cambios de régimen
- Modelos predictivos basados en eventos

## 👤Autor

Flavia Hepp
Market Analytics · SQL · Event-Driven Research
