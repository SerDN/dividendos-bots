# dividendos-bots

Fechas ex-dividendo de las acciones y ETF que listan TxFlow, RiseX, QFEX y Aster, para que los bots 5 frenen las cortas
del lado que paga antes de cada pago. Solo fechas públicas de dividendos: no hay claves ni datos de cuentas.

- `dividendos_proyectados.json`: `{"proyectados": [{"moneda", "ex" (AAAA-MM-DD), "fuente", "detalle"}, ...]}`.
  Lo actualiza el chat del bot 5 (y su tarea diaria). El bot lo lee y frena las cortas desde unos días antes de cada fecha.
- Desde el 15/12/2026 también trae `no_pagan` (sin ningún dividendo en 3 años según Yahoo), `dejaron_de_pagar` (el último fue hace
  más de un año) y `sin_dato_yahoo` (no cotizan o Yahoo no las tiene). Las fechas con fuente "Yahoo (historial)" son el ex
  de hace un año + 364 días; las demás vienen de anuncios o del calendario del emisor.
