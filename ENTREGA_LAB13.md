# Laboratorio 13 extra: carrito revisado por pruebas

## 1. Setup, reglas y diagnóstico inicial

Se clonó el material de trabajo desde `https://github.com/Hellscythe25/dae-s13-carrito-con-ia.git` en la carpeta local del laboratorio. Se creó el entorno `.venv`, se instaló `requirements.txt`, se ejecutaron las migraciones y se cargó el catálogo fijo de ocho productos:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py seed_shop
```

En este equipo se usó `.venv\Scripts\python.exe` porque el alias global `python.exe` de Windows no se pudo abrir. Las migraciones terminaron correctamente y `seed_shop` cargó ocho productos.

Las reglas de la tabla del `README.md`, expresadas con mis palabras, son:

- **Dinero:** se representa con `Decimal`; cada importe se lleva a centavos con redondeo `ROUND_HALF_UP` (si el tercer decimal es 5, se redondea hacia arriba).
- **Precio:** el precio válido es el que publica el catálogo del servidor. El cliente solo identifica producto y cantidad.
- **Existencias:** la suma de lo que ya está en el carrito y lo que se pretende agregar no debe exceder el stock. Al pagar se vuelve a validar; el stock no puede quedar negativo.
- **Cupón:** el carrito mantiene un solo cupón. `BIENVENIDA10` descuenta el 10 % y `MENOS20` descuenta S/ 20 como máximo hasta el subtotal. Aplicar otro cupón reemplaza al anterior.

Diagnóstico inicial: `python manage.py test` produjo `Ran 67 tests ... FAILED (failures=2, errors=67)`. La mayoría de los errores sale de los `TODO` de `cart_team.py`; dos pruebas de replay fallaban porque intentaban llamar a métodos aún no implementados. Las pruebas de auditoría básica ejercitan `audit_cart` y `reference_totals`, que están implementados por separado del carrito; por eso sus validaciones declarativas ya pasan aun cuando el carrito del equipo esté incompleto. El resumen de `unittest` puede contar varios errores de subtests aparte de los 67 métodos de prueba descubiertos.

## 2. Arquitectura de dominio y modo

- El carrito recibe un diccionario de `Product` de datos simples (`sku`, nombre, precio `Decimal`, stock). Así la lógica de negocio puede probarse sin consultas ORM, conexiones ni efectos de Django; la capa de catálogo traduce entre el modelo y esos datos.
- `_qty` guarda solo el mapa `SKU → cantidad`. El precio se consulta en el catálogo al formar las líneas, para impedir que el carrito conserve un precio manipulado o desactualizado.
- `shop/impl.py` lee `SHOP_MODE` al importar. `team` es el valor predeterminado; `ai` selecciona `shop.cart_ai`; `solutions` intenta importar la solución del docente. Un modo inválido o ausente produce un error explícito.

## 3. Líneas y cantidades (`test_lines`)

Se implementaron `add`, `remove` y `lines`. Se rechazan cantidades que no sean enteros positivos (incluido `True`), SKU desconocidos y agregados que excedan el stock. `remove` limita la cantidad restante a cero y borra la línea cuando llega a cero.

Una cantidad cero no representa una línea comprable; se elimina para mantener el estado canónico. Una cantidad negativa haría que el precio por cantidad restase dinero del subtotal y podría producir un total artificialmente bajo o negativo.

Resultado final: `python manage.py test shop.tests.test_lines` — **15 tests, OK**.

## 4. Stock y checkout (`test_stock`)

`add` calcula primero `cantidad_actual + cantidad_nueva` y solo modifica el carrito después de validar el límite. `checkout` primero revisa todas las líneas contra el stock vigente; después construye la orden, descuenta todas las cantidades y vacía carrito y cupón. Si alguna línea no tiene stock, no descuenta ninguna.

La validación al agregar no reserva unidades. Entre agregar y pagar, otro comprador puede consumir existencias; por eso el checkout repite la comprobación. Si dos clientes intentan comprar las últimas unidades simultáneamente, este objeto de dominio detecta que el stock se agotó si recibe el catálogo actualizado. En una tienda concurrente real, la lectura y el descuento también deben protegerse con una transacción y bloqueo/actualización condicional en la base de datos; la comprobación secuencial en memoria por sí sola no serializa dos procesos.

Resultado final: `python manage.py test shop.tests.test_stock` — **10 tests, OK**.

## 5. Decimal y redondeo

Resultados exactos del intérprete:

```text
0.1 + 0.2                                                       -> 0.30000000000000004
Decimal("0.1") + Decimal("0.2")                               -> 0.3
round(0.845, 2)                                                 -> 0.84
Decimal("0.845").quantize(Decimal("0.01"), rounding=ROUND_HALF_UP) -> 0.85
```

`float` usa una representación binaria finita; muchos decimales, incluido `0.845`, no tienen una representación binaria exacta. `round` aplica el comportamiento propio de los valores binarios y de Python, por lo que aquí da `0.84`. La tienda evita ese camino y usa `Decimal` con `ROUND_HALF_UP`: `0.845` pasa a `0.85`.

## 6. Totales e IGV (`test_totals`)

Los métodos `subtotal`, `discount`, `igv`, `total` y `summary` emplean `Decimal`, `money` y `fmt`. El descuento porcentual y el IGV se redondean a centavos; el total suma las partes ya redondeadas.

Cálculo manual para un mousepad con `BIENVENIDA10`:

1. Subtotal: `1 × S/ 8.45 = S/ 8.45`.
2. Descuento: `S/ 8.45 × 10 / 100 = S/ 0.845`; half-up a centavos: **S/ 0.85**.
3. Base afecta: `S/ 8.45 − S/ 0.85 = S/ 7.60`.
4. IGV: `S/ 7.60 × 0.18 = S/ 1.368`; half-up: **S/ 1.37**.
5. Total: `S/ 7.60 + S/ 1.37 = S/ 8.97`.

Coincide con `test_the_discount_rounds_half_up`: descuento `0.85`, total `8.97`.

Resultado final: `python manage.py test shop.tests.test_totals` — **10 tests, OK**.

## 7. Cupones (`test_coupons`)

`apply_coupon` elimina espacios, normaliza a mayúsculas, rechaza códigos desconocidos y sustituye el cupón activo. Un doble clic vuelve a asignar el mismo cupón, no añade un segundo descuento. Acumular cupones permitiría duplicar beneficios que las reglas comerciales no autorizan y haría que los reintentos de red cambiasen el importe.

Resultado final: `python manage.py test shop.tests.test_coupons` — **9 tests, OK**.

## 8. Validación de API (`test_api`)

`add_from_payload` exige un cuerpo diccionario y un `sku` de tipo texto; delega cantidad y existencia en `add`. No lee `price` del JSON. El cliente no es una fuente confiable: aceptar su precio permitiría enviar S/ 0.01 por una laptop de S/ 2499.90, o un precio negativo, y alterar cobros, impuestos e informes.

Resultado final: `python manage.py test shop.tests.test_api` — **14 tests, OK**.

## 9. Servidor y llamadas manuales

Se ejecutó el servidor local del laboratorio en `127.0.0.1:8765` y se mantuvo una cookie de sesión entre las tres peticiones. Los comandos exactos fueron:

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8765/api/cart/items/' -Method Post -ContentType 'application/json' -Body '{"sku":"MOU-01","qty":1}' -SessionVariable cartSession
Invoke-RestMethod -Uri 'http://127.0.0.1:8765/api/cart/coupon/' -Method Post -ContentType 'application/json' -Body '{"code":"BIENVENIDA10"}' -WebSession $cartSession
Invoke-RestMethod -Uri 'http://127.0.0.1:8765/api/cart/checkout/' -Method Post -ContentType 'application/json' -Body '{}' -WebSession $cartSession
```

Respuestas relevantes:

```text
POST /api/cart/items/ — HTTP 201
{"lines":[{"sku":"MOU-01","name":"Mouse inalámbrico","unit_price":"39.90","qty":1,"line_total":"39.90"}],"coupon":null,"subtotal":"39.90","discount":"0.00","igv":"7.18","total":"47.08"}

POST /api/cart/coupon/ — HTTP 200
{"lines":[{"sku":"MOU-01","name":"Mouse inalámbrico","unit_price":"39.90","qty":1,"line_total":"39.90"}],"coupon":"BIENVENIDA10","subtotal":"39.90","discount":"3.99","igv":"6.46","total":"42.37"}

POST /api/cart/checkout/ — HTTP 201
{"lines":[{"sku":"MOU-01","name":"Mouse inalámbrico","unit_price":"39.90","qty":1,"line_total":"39.90"}],"coupon":"BIENVENIDA10","subtotal":"39.90","discount":"3.99","igv":"6.46","total":"42.37"}
```

Después se volvió a ejecutar `seed_shop` para dejar la base local con el catálogo fijo original. La suite completa terminó con **67 tests, OK, cero fallos**.

## 10. Duelo contra `cart_ai`

Antes de reparar la versión IA:

| Implementación | Pasaron | Fallaron |
|---|---:|---:|
| `cart_team` | 67 | 0 |
| `cart_ai` | 49 | 18 |

`python manage.py duelo --modo ai` agrupó los 18 casos por archivo:

- `test_api` (6): `test_a_negative_price_from_the_client_changes_nothing_either`, `test_checkout_when_the_stock_changed_is_409_and_keeps_the_cart` (error), `test_more_than_the_stock_is_409`, `test_remove_more_than_there_is_leaves_no_negative_line`, `test_the_coupon_is_applied_once_even_if_the_client_repeats_it`, `test_the_price_comes_from_the_catalog_not_from_the_client`.
- `test_audit` (1): `test_replay_of_the_rounding_cart_matches_your_cart`.
- `test_coupons` (2): `test_a_second_coupon_replaces_the_first`, `test_applying_the_same_coupon_twice_discounts_once`.
- `test_lines` (1): `test_remove_more_than_there_is_never_leaves_a_negative_quantity`.
- `test_stock` (4): `test_checkout_checks_the_stock_again`, `test_the_stock_counts_what_is_already_in_the_cart`, `test_the_stock_is_never_negative_after_any_sequence`, `test_two_adds_cannot_get_around_the_stock`.
- `test_totals` (4): `test_a_discount_of_one_and_a_half_cents`, `test_igv_rounds_half_up`, `test_the_discount_rounds_half_up`, `test_total_is_the_sum_of_its_rounded_parts`.

## 11. Clasificación de los cinco defectos originales

Las referencias de línea son del archivo original, antes de repararlo.

| Defecto y líneas en `shop/cart_ai.py` | Prueba; diferencia observada | Causa raíz | ¿Se nota a mano? |
|---|---|---|---|
| Redondeo binario: 17–18, 83–104 | `test_the_discount_rounds_half_up`: `0.84` en lugar de `0.85`; `test_igv_rounds_half_up`: `452.20` en vez de `452.21`; también falla la suma de partes. | Convierte los cálculos a `float` y usa `round` en vez de `money`/`ROUND_HALF_UP`. | Sí, cuando un descuento o impuesto cae justo a mitad de centavo; suele requerir un importe concreto. |
| Precio del cliente (**fallo de seguridad**): 45–53, 71–75, 136–139 | `test_the_price_comes_from_the_catalog_not_from_the_client`: laptop `0.01` en vez de `2499.90`; el caso negativo deja subtotal `-100.00`. | `add` acepta `price`, lo guarda en `_prices`, y `add_from_payload` lee el campo del JSON. | Sí al revisar una compra manipulada; se manifiesta especialmente a través de la API que recibe JSON no confiable. |
| Stock sin acumulación: 50–52 | `test_the_stock_counts_what_is_already_in_the_cart` y `test_more_than_the_stock_is_409`: el segundo agregado se acepta (`201`) cuando debería devolver `409`. | Compara solo la nueva cantidad contra el stock, no `cantidad_actual + cantidad_nueva`. | Solo al repetir agregados del mismo SKU; una única petición dentro del stock parece correcta. |
| Quitar deja cantidad negativa: 62–66 | `test_remove_more_than_there_is_never_leaves_a_negative_quantity`: quedan `-3`, línea y total negativos en vez de carrito vacío. | Resta sin limitar a cero y solo borra si el resultado es exactamente cero. | Sí si se quitan más unidades de las que había; en API se reproduce con `?qty=5`. |
| Descuento acumulado: 77–81, 86–95 | `test_applying_the_same_coupon_twice_discounts_once`: descuento `37.80` en vez de `18.90`. | Añade todos los cupones a una lista y suma todos los descuentos. | Sí al hacer doble clic o reintentar la petición de cupón. |

**Fallo de seguridad:** confiar en el precio del cliente. **Fallo que se manifiesta en la API:** `add_from_payload` lee el campo `price` del JSON; las pruebas reproducen esa vía enviando un payload HTTP manipulado. El método de dominio original también exponía un argumento `price`, pero el ingreso del dato no confiable desde el navegador ocurre en la frontera de la API.

## 12. Revisión de seguridad y calidad del original

1. **¿Todo el dinero es `Decimal` desde el inicio? No.** `_subtotal` y `_discount` convierten a `float` (83–95), el IGV usa `0.18` float (14, 103–104) y `_money` usa `round` (17–18).
2. **¿El servidor es la única fuente de precio? No.** `add` recibe y persiste `price` (45, 53), `lines` usa `_prices` (71–75) y `add_from_payload` lee `payload.get("price")` (136–139).
3. **¿Cantidad y stock se mantienen con cualquier secuencia? No.** El control de stock de `add` no suma cantidad previa (50–52), `remove` permite resultado negativo (62–66) y `checkout` descuenta sin validar de nuevo contra stock (124–130).
4. **¿Repetir una acción da el mismo resultado? No para el cupón.** `apply_coupon` añade cada repetición a `_coupons` (77–81), y `_discount` recorre toda la lista (86–95), duplicando el beneficio.

## 13. Corrección incremental de `cart_ai`

El commit `8c60ece` conserva el original de `cart_ai.py` antes de tocarlo. Se corrigió un defecto por iteración y se ejecutó la suite completa con `SHOP_MODE=ai` después de cada cambio:

| Iteración | Corrección aplicada | Fallos antes → después | Commit |
|---:|---|---:|---|
| 1 | Sustituir cálculos de dinero con flotantes por `Decimal`, `money` e `IGV_RATE`. | 18 → 13 | `fa431ca` |
| 2 | Usar precio del catálogo y no aceptar/leer el precio del payload. | 13 → 11 | `351aac4` |
| 3 | Validar `cantidad ya agregada + cantidad nueva` contra stock. | 11 → 7 | `483816a` |
| 4 | Limitar a cero la cantidad después de `remove`. | 7 → 5 | `3cb97a4` |
| 5 | Reemplazar el cupón en vez de acumularlo. | 5 → 2 | `23aa80f` |
| 6 | Revisar todo el stock otra vez antes de descontar en `checkout`. | 2 → 0 | `4a703d9` |

En la última iteración, `SHOP_MODE=ai python manage.py test` informó `Ran 67 tests ... OK`. No quedó arreglo pendiente.

## 14. Auditoría de carritos y replay

Comandos ejecutados con `SHOP_MODE=ai` y `--catalogo-fijo`:

```powershell
python manage.py audit_cart carts/01-correcto.json carts/02-precio-del-cliente.json carts/03-stock.json carts/04-cantidad-negativa.json carts/05-cupon-doble.json carts/06-redondeo.json --catalogo-fijo
python manage.py audit_cart carts/01-correcto.json carts/02-precio-del-cliente.json carts/03-stock.json carts/04-cantidad-negativa.json carts/05-cupon-doble.json carts/06-redondeo.json --replay --catalogo-fijo
```

Hallazgos sin replay:

| Archivo | Hallazgo(s) | Defecto relacionado |
|---|---|---|
| `01-correcto.json` | Ninguno | Ninguno. |
| `02-precio-del-cliente.json` | `PRICE_MISMATCH`; `TOTAL_MISMATCH` de subtotal, IGV y total. | Precio del cliente. |
| `03-stock.json` | `OVER_STOCK`: 4 unidades, stock 2. | Stock. |
| `04-cantidad-negativa.json` | `BAD_QTY` y discrepancias de subtotal, IGV y total. | Cantidad negativa. |
| `05-cupon-doble.json` | `MULTIPLE_COUPONS` y discrepancias de descuento, IGV y total. | Cupón acumulado. |
| `06-redondeo.json` | `TOTAL_MISMATCH` de descuento: declara `0.84`, la referencia da `0.85`. | Redondeo. |

Con replay, `03-stock.json` y `04-cantidad-negativa.json` agregan `REPLAY_REJECTED`, como corresponde. Los otros cuatro no generan discrepancia de replay con el carrito reparado. `TOTAL_MISMATCH` compara los importes declarados en el JSON con la fórmula de referencia; `REPLAY_MISMATCH` compara el resultado de la implementación activa con esa fórmula al reconstruir el carrito.

## 15. JSON, strict y prevención

`audit_cart ... --json` produce un objeto con `mode` y `carts`; cada carrito trae `file`, `ok` y `findings`, y cada hallazgo tiene `code` y `detail`. Un proceso automatizado puede iterar `findings[].code` para clasificar o bloquear casos. Sin `--strict`, la auditoría informativa devuelve código 0 aunque encuentre hallazgos; con `--strict`, el comando terminó con **código 1** y `CommandError: 5 carrito(s) con hallazgos.`

La auditoría observa carritos ya declarados, incluso después de una compra. No reemplaza las validaciones del servidor, que deben rechazar precio, cantidad o stock inválidos antes de crear la orden o cobrar.

## 16. Compuerta `gate`

| Ejecución | Pruebas | Carritos | Veredicto y código |
|---|---|---|---|
| `python manage.py gate --modo ai` antes de corregir | 49/67 pasaban; 18 fallaban | 4/6 esperados; `05` y `06` calculaban distinto | `rechazar`, 1 |
| `python manage.py gate --modo ai` después | 67/67 pasaron | 6/6 esperados | `aceptar`, 0 |
| `python manage.py gate` (modo `team`) | 67/67 pasaron | 6/6 esperados | `aceptar`, 0 |

En `--json`, un agente decide con `tests.failed`, `tests.failing`, `carts[].expected`, `carts[].result`, `verdict` y `exit_code` (también puede comprobar `tests.total` y `tests.passed`).

La compuerta debe rechazar los carritos `03` y `04`: uno excede stock y otro tiene una cantidad negativa, por lo que el carrito no debe poder reproducirlos como compras válidas. `--replay` no detecta el precio enviado por el cliente porque reconstruye cada línea con `sku` y `qty`, sin pasar `unit_price` declarado a `cart.add`. En este caso, el componente de tests de la compuerta sí detecta el defecto mediante `test_the_price_comes_from_the_catalog_not_from_the_client` y `test_a_negative_price_from_the_client_changes_nothing_either`; la auditoría normal también informa `PRICE_MISMATCH`.

## 17. Registro de agente

No se delegó el cambio a un agente o subagente independiente. La implementación se realizó en esta sesión de Codex; por tanto, no hay turno delegado ni diff rechazado que registrar. Las seis iteraciones del paso 13 se ejecutaron secuencialmente, con un defecto por commit y la suite completa después de cada cambio.

## 18. Uso de IA, conclusiones, capturas y Git

### Tabla de uso de IA

| Pedido relevante | Resumen de la respuesta/cambio | Decisión | Motivo de aceptación o rechazo | Evidencia |
|---|---|---|---|---|
| Completar carrito del equipo | Implementó métodos de líneas, stock, totales, cupones, checkout y validación API. | Aceptado | Los grupos ejecutados pasaron: 15 + 10 + 10 + 9 + 14 tests. | `python manage.py test shop.tests.test_*`; salida `OK`. |
| Corregir aritmética IA | Cambió float por `Decimal` y redondeo de dominio. | Aceptado | La suite bajó de 18 a 13 fallos; siguieron fallos de otras causas. | Iteración 1: `FAILED (failures=12, errors=1)`; commit `fa431ca`. |
| Corregir precio IA | Eliminó precio cliente y tomó precio del catálogo. | Aceptado | Suite bajó de 13 a 11. | Iteración 2: `FAILED (failures=10, errors=1)`; commit `351aac4`. |
| Corregir stock acumulado | Comprobó cantidad previa más cantidad nueva. | Aceptado | Suite bajó de 11 a 7. | Iteración 3: `FAILED (failures=6, errors=1)`; commit `483816a`. |
| Corregir cantidades al quitar | Recortó el resultado a cero y borró la línea. | Aceptado | Suite bajó de 7 a 5. | Iteración 4: `FAILED (failures=4, errors=1)`; commit `3cb97a4`. |
| Corregir doble cupón | Sustituyó el cupón activo. | Aceptado | Suite bajó de 5 a 2. | Iteración 5: `FAILED (failures=1, errors=1)`; commit `23aa80f`. |
| Revalidar stock en checkout | Validó todas las líneas antes de restar stock. | Aceptado | Suite llegó a 0 fallos. | Iteración 6: `Ran 67 tests ... OK`; commit `4a703d9`. |
| Revisar el resultado y la compuerta | Consultó auditorías, JSON y `gate`. | Aceptado | `team` y `ai` pasan los 67 tests y la compuerta da código 0. | `python manage.py gate --modo ai --json`; `python manage.py gate`. |
| Delegar a un agente bajo `AGENTS.md` | No se delegó. | No aplica | No hubo propuesta externa que aceptar o rechazar. | Registro de este punto. |

### Conclusiones (5)

1. `Decimal` y una política explícita de redondeo evitan diferencias visibles en descuentos, IGV y totales.
2. El precio y el stock deben salir del estado del servidor; el JSON del cliente no es una fuente autorizada para cobrar.
3. Las reglas de stock dependen de la secuencia completa: hay que contar lo agregado y volver a validar al pagar.
4. Las acciones repetibles, como aplicar un cupón, deben ser idempotentes para que un doble clic o reintento no multiplique el beneficio.
5. Las pruebas, la auditoría y la compuerta cubren riesgos distintos: un código que compila o que pasa una sola prueba aún necesita revisión de reglas y de escenarios declarados.

### Guía de capturas para entregar

| Captura | Paso | Debe verse |
|---|---:|---|
| 1 | 1 | Instalación, migraciones, carga de 8 productos y resumen inicial de tests rojos. |
| 2 | 3–8 | Salidas `OK` de los cinco grupos de tests (pueden ser dos capturas si no caben). |
| 3 | 5–6 | Las cuatro expresiones de `float`/`Decimal` y el cálculo del mousepad con cupón. |
| 4 | 9 | Terminal con los tres comandos HTTP, códigos 201 y respuestas JSON de agregar, cupón y checkout. |
| 5 | 10–11 | Duelo inicial `team 67/0`, `ai 49/18` y lista de tests fallidos por archivo. |
| 6 | 13 | Historial de iteraciones 18→13→11→7→5→2→0 y commits de reparación. |
| 7 | 14–15 | Auditoría JSON/strict, `PRICE_MISMATCH`, `OVER_STOCK`, `BAD_QTY` y código de salida 1. |
| 8 | 16 | `gate --modo ai` antes (rechazar/1), después (aceptar/0) y `gate` del equipo (aceptar/0). |
| 9 | 18 | `git log -n 6 --oneline` mostrando autor/commits y `git status` limpio tras publicar. |

### Cierre Git

Se configuró el autor local como `alem248 <alem248@users.noreply.github.com>`. El historial agregado contiene un commit para el carrito del equipo, seis commits para las correcciones incrementales de `cart_ai` y commits para documentar y cerrar la entrega. Los commits de este trabajo se registraron con autor `alem248`. El destino solicitado es `https://github.com/alem248/lab13-extra-desarrollo-de-aplicaciones-empresariales.git`; el push de `main` terminó correctamente y el árbol quedó limpio.
