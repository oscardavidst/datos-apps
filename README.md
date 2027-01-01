# datos-apps

Datos públicos que usan mis apps. No tiene datos personales: solo valores oficiales que cualquiera puede consultar.

Las apps leen los archivos por jsDelivr (gratis, sin clave y sin enviar datos de quien la usa):

```
https://cdn.jsdelivr.net/gh/oscardavidst/datos-apps@main/colombia/parametros.json
```

Respaldo: `https://raw.githubusercontent.com/oscardavidst/datos-apps/main/colombia/parametros.json`.

## `colombia/parametros.json` (Wallence)

Parámetros legales de la nómina en Colombia, uno por año, y el IPC.

- `formato`: versión del formato (hoy `1`). Si cambia de forma incompatible, se sube y las versiones viejas de la app lo ignoran.
- `actualizado`: fecha de la última actualización (`AAAA-MM-DD`).
- `anios`: una entrada por año. Montos en pesos y porcentajes en **partes por millón** (4 % = `40000`).
  - `uvt`, `smmlv`, `auxilioTransporte`.
  - `porcSaludPpm`, `porcPensionPpm`, `topeIbcSmmlv`.
  - `tablaSalud` (desde 2027, Ley 2646 de 2026): `[{desdeSmmlv, porcPpm}]`. Se aplica a **todo** el IBC el porcentaje del tramo más alto cuyo `desdeSmmlv` el IBC **supera** (más de 3 salarios mínimos → 4,5 %). Vacía: `porcSaludPpm`.
  - `tablaFsp`: `[{desdeSmmlv, porcPpm}]` (desde ese número de salarios mínimos, inclusive).
  - `porcRentaExentaPpm`, `topeAnualRentaExentaUvt`, `limiteGlobalPorcPpm`, `limiteGlobalAnualUvt`.
  - `tablaRetencion` (art. 383 E.T.): `[{desdeUvt, hastaUvt, tarifaPpm, uvtAdicionales}]`; `hastaUvt` nulo = en adelante. Retención = (base − desde) × tarifa + adicionales, en UVT.
  - `redondeoRetencion`, `topeSubsidioTransporteSmmlv`, `topeGmfBajoMontoUvt`, `topeGmfAhorrosUvt`.
  - Incapacidades: `incapHasta90Ppm`, `incapHasta180Ppm`, `incapDesde181Ppm`, `incapArlPpm`, `incapDiasEmpleador`, `incapPisoSmmlv`.
  - `fuentes`: de dónde salen (solo para leer).
- `ipc`: `{ "año": ppm }`, la variación anual del IPC de diciembre a diciembre (DANE). Lo usan los aumentos de arriendos y pensiones.

La app revisa cada entrada antes de usarla (un salario mínimo en 0, una tabla desordenada o un porcentaje imposible hacen que ese año se ignore).

### Cada año

1. **Noviembre o diciembre:** la DIAN publica la UVT del año siguiente.
2. **Diciembre:** el Gobierno decreta el salario mínimo y el auxilio de transporte.
3. Copiar la entrada del año anterior en `anios`, cambiar el `anio`, la `uvt`, el `smmlv`, el `auxilioTransporte` y lo que haya cambiado por ley (tablas, topes), y las `fuentes`.
4. **Comienzos de enero:** el DANE publica el IPC del año que terminó: agregarlo en `ipc`.
5. Cambiar `actualizado` y guardar (commit en `main`).

jsDelivr guarda en caché lo de `@main` hasta 12 horas. Para que llegue antes: `https://purge.jsdelivr.net/gh/oscardavidst/datos-apps@main/colombia/parametros.json`.
