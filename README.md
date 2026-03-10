# Prueba Practica — Analista de Operaciones y Tecnologia

Puedes usar ChatGPT, Claude, Google, cualquier herramienta que quieras.

En este repositorio hay dos archivos CSV: movimientos bancarios y facturas de proveedores de enero 2026 de un restaurante.

## Entrega 1: Template de conciliacion en Google Sheets (20 min)

Construye una planilla de conciliacion que la contadora pueda reutilizar cada mes con datos nuevos. Debe tener **formulas reales** (no valores pegados):

- Importa ambos CSVs a Google Sheets
- Crea una hoja de conciliacion que cruce cada factura con su pago en el banco usando BUSCARV (pista: la descripcion del banco incluye el numero de factura, ej: `PAGO PROV CCU FACT 101`)
- Agrega formulas para detectar automaticamente: diferencias de monto, facturas sin pago, pagos duplicados (CONTAR.SI)
- Usa formato condicional para marcar visualmente las anomalias

La planilla debe funcionar sola — si el proximo mes se cambian los datos, las formulas deben seguir detectando problemas.

## Entrega 2: Prompt para la contadora (10 min)

La contadora no sabe usar IA. Escribe:

1. Un **prompt listo para copiar** en ChatGPT o Claude que analice los resultados de la conciliacion y explique las anomalias encontradas, su impacto en plata, y que hacer con cada una
2. **Instrucciones simples** de como usar el prompt: donde pegarlo, como copiar los datos desde Sheets, y como interpretar la respuesta
