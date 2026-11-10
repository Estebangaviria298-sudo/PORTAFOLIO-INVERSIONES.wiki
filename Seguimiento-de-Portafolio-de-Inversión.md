# Seguimiento de Portafolio de Inversión

## Descripción
Este proyecto consiste en una aplicación desarrollada en Python para administrar y visualizar un portafolio de inversiones.

## Objetivo
Facilitar el seguimiento de acciones e inversiones de renta fija, permitiendo consultar precios, registrar operaciones, calcular rentabilidad y realizar proyecciones.

## Tecnologías
- Python
- Streamlit
- SQLite
- Pandas
- Plotly
- yfinance

## Módulos del sistema

### Modelos
Contiene las clases que representan las acciones, operaciones, inversiones de renta fija y el portafolio.

### Servicios
Gestiona las consultas de mercado, la base de datos, las operaciones, los dividendos, los cálculos financieros y las proyecciones.

### Interfaz
Contiene el dashboard interactivo desarrollado con Streamlit.

## Funcionalidades
- Consulta de acciones KO y NKE.
- Registro de compras y ventas.
- Gestión de dividendos.
- Registro de CDT, bonos y TES.
- Registro de pagos de intereses y capital.
- Cálculo de rentabilidad.
- Proyección anual.
- Visualización mediante gráficos e indicadores.

## Ejecución
Para iniciar el sistema se utiliza:

`python -m streamlit run main.py`

## Consideraciones
Los precios de las acciones se consultan mediante Yahoo Finance. Las inversiones de renta fija se registran manualmente. Las proyecciones son estimaciones y no garantizan resultados futuros.
