# Comprobador de décimos con cámara

Página web estática que lee el número de un décimo de la Lotería de Navidad con la cámara (o desde una foto) y lo enmarca en verde si tiene premio, en rojo si no, y en ámbar mientras falten datos del sorteo. Todo ocurre en el navegador: la imagen no se envía a ningún servidor.

## Publicar en GitHub Pages

No hay paso de compilación, así que no hace falta ningún Action:

1. Settings → Pages.
2. Source: **Deploy from a branch**.
3. Branch: **main**, carpeta **/ (root)**.

La cámara en directo necesita HTTPS, que Pages ya da.

## De dónde salen los premios

1. **En directo.** Cada minuto la página descarga `https://api-loteria.pabloclementeperez.com/output/LoteriaNavidad.json` (campo `fuente` de los datos). Es el JSON público del proyecto [pclemente/NumerosLoteriaNavidad](https://github.com/pclemente/NumerosLoteriaNavidad): no es oficial, toma los premios de RTVE y se regenera cada cinco minutos el día del sorteo. Tiene la forma `{número: euros por billete de diez décimos}`.
2. **Guardados.** Si esa descarga falla, se usan los premios escritos en `index.html`, en el bloque `<script type="application/json" id="datos">`. La cabecera de la página dice cuál de los dos se está usando.

Loterías y Apuestas del Estado no tiene API abierta. Su servicio interno (`/servicios/premioDecimoWeb?idsorteo=…`) devolvía un código de error (`E020`) durante el sorteo de 2026.

De la descarga se sacan los premios mayores (por importe) y la pedrea (lo que sobra al aplicar las reglas). Aproximaciones, centenas, terminaciones y reintegro se calculan en la página, con los premios acumulados. Si algún número de la fuente no cuadra con esas reglas, la descarga se descarta entera. A las 12:49 del 22 de diciembre de 2026 las reglas reproducían los 100.000 números de la fuente sin ninguna diferencia.

Mientras falte algún dato, un número sin premio se marca en ámbar y no en rojo.

## Cómo lee el número

Los décimos preimpresos llevan abajo, junto al código de barras, una línea pensada para lectura automática:

```
5102604130>0690863284
5 · sorteo 102 · año 6 · fracción 04 · serie 130  >  0 · número 69086 · 4 cifras de control
```

La página lee esa línea, que va en letra limpia sobre blanco, en vez del número grande, que va en letra hueca sobre un fondo de líneas y se lee mal. El formato está deducido de un único décimo real de 2026.

1. Una pasada de OCR sobre la imagen entera localiza los rótulos con cifras (fecha, sorteo, número).
2. Se amplía esa zona y se vuelve a pasar para delimitar la línea de código.
3. La línea se lee dos veces a distinto tamaño. Solo vale si las dos lecturas dan el mismo número.
4. El recuadro del décimo se dibuja a partir de la posición de esa línea.
5. Si el código no es del sorteo configurado (`codigoSorteo` en los datos, `1026` = sorteo 102 de 2026), no se comprueba el premio.
6. Si no hay línea de código (por ejemplo, un resguardo de terminal), se intenta con el número grande: cinco cifras leídas igual en tres lecturas.

Con la cámara, un número nuevo necesita dos lecturas iguales. Después el veredicto se queda en el cartel de abajo aunque el décimo se pierda un momento, y la página lo sigue releyendo solo la zona donde estaba.

`ocr/` contiene [tesseract.js](https://github.com/naptha/tesseract.js) 7.0.0 (Apache-2.0), su núcleo WebAssembly y el modelo `eng` (`ocr/modelo.js`, en base64). `ocr/worker.min.js` lleva un parche de una línea respecto al original: al inicializar usaba `t.data` en vez de `t.code` para los idiomas pasados como datos.

La lectura automática puede fallar: comprueba siempre que el número leído es el de tu décimo. Lo que vale para cobrar es la lista oficial de Loterías y Apuestas del Estado.
