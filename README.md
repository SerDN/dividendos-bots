# dividendos-bots

Fechas ex-dividendo de las acciones y ETF que listan TxFlow, RiseX, QFEX y Aster, para que los bots 5 frenen las cortas
del lado que paga antes de cada pago. Solo fechas públicas de dividendos: no hay claves ni datos de cuentas.

- `dividendos_proyectados.json`: `{"proyectados": [{"moneda", "ex" (AAAA-MM-DD), "fuente", "detalle"}, ...]}`.
  Lo actualiza el chat del bot 5 (y su tarea diaria). El bot lo lee y frena las cortas desde unos días antes de cada fecha.
