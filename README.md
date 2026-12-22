# Comprobador de décimos con cámara

Página web estática que lee el número de un décimo de la Lotería de Navidad con la cámara (o desde una foto) y lo enmarca en verde si tiene premio, en rojo si no, y en ámbar mientras falten datos del sorteo. Todo ocurre en el navegador: la imagen no se envía a ningún servidor.

## Publicar en GitHub Pages

No hay paso de compilación, así que no hace falta ningún Action:

1. Settings → Pages.
2. Source: **Deploy from a branch**.
3. Branch: **main**, carpeta **/ (root)**.

La cámara en directo necesita HTTPS, que Pages ya da.

## Actualizar los resultados

Los premios están en `index.html`, en el bloque `<script type="application/json" id="datos">`:

```json
{"actualizado":"12:00 del 22 de diciembre de 2026","sorteoTerminado":false,"pedreaCompleta":false,
 "gordo":"11076","segundo":"41078","tercero":null,
 "cuartos":["83256"],
 "quintos":["46081","80438","94529","91256","09445","54028","68127","42599"],
 "pedrea":[]}
```

- Los números van como texto de cinco cifras, con los ceros a la izquierda.
- `pedrea` es la lista de los 1.794 números de 100 € por décimo. Cuando esté entera, pon `pedreaCompleta` a `true`.
- Aproximaciones, centenas, terminaciones y reintegro se calculan solos a partir de esos datos, y los premios se acumulan.
- Mientras falte algún dato, un número sin premio se marca en ámbar y no en rojo.

## Cómo lee el número

- `ocr/` contiene [tesseract.js](https://github.com/naptha/tesseract.js) 7.0.0 (Apache-2.0), su núcleo WebAssembly y el modelo `eng` (`ocr/modelo.js`, en base64).
- `ocr/worker.min.js` lleva un parche de una línea respecto al original: al inicializar usaba `t.data` en vez de `t.code` para los idiomas pasados como datos.
- Cada número se lee dos veces (imagen completa y recorte solo con cifras). Si las dos lecturas no coinciden, se rechaza.

La lectura automática puede fallar: comprueba siempre que el número leído es el de tu décimo. Lo que vale para cobrar es la lista oficial de Loterías y Apuestas del Estado.
