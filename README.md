# Cristina Tally — Agrupador de Mercancía para Aduana

Herramienta web para registrar mercancía en aduana. Sube el reporte semanal en Excel,
agrupa automáticamente los items y genera un PDF dividido por grupos con sus totales.

## Uso

Abre la app (en Vercel o abriendo `index.html` en el navegador) y:

1. **Sube el Excel** semanal (`.xlsx`/`.xls`). Se procesa 100% en el navegador; nada se sube a internet.
2. **Revisa los grupos.** Se agrupan automáticamente:
   - Por **familia**: dentro del mismo Bill of Lading, une los items que comparten
     ≥2 palabras clave en la descripción **o** la misma raíz de número de item (SKU).
   - Puedes **renombrar**, **mover** items entre grupos, o **unir** grupos.
   - Selector **Amplia / Detallada** para cambiar el nivel de agrupación.
   - Barra de **validación** que compara la suma en vivo contra la fila TOTAL del Excel.
3. **Descarga el PDF**: cada grupo con su tabla de items y subtotal (unidades *Transferir* +
   *Costo Total*), más el gran total al final.

## Columnas que detecta

`Item Number`, `Item Description`, `Bill of Lading`, `Transferir` (unidades), `Costo`
(unitario, no se suma) y `Total`. La detección es por nombre de encabezado, tolerante al orden.

## Detalles técnicos

- Un solo archivo `index.html` **autónomo**: HTML + CSS + JS con las librerías
  (SheetJS, jsPDF, jspdf-autotable) incrustadas. Funciona **offline**, sin servidor.
- Deploy estático en Vercel (sirve `index.html` en la raíz).

> Los archivos `.xlsx` están en `.gitignore`: los datos de mercancía/costos **no** se suben al repo.
