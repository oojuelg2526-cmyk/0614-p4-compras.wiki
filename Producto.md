# Producto

Representa **un article** de la botiga i quantes unitats se'n compren.

## Propietats
| Propietat | Tipus | Què guarda |
|---|---|---|
| `nombre` | `string` | Nom de l'article (p. ex. `"Laptop"`) |
| `precio` | `number` | Preu d'una unitat, en euros |
| `cantidad` | `number` | Nombre d'unitats |

## Mètodes
### `calcularTotal()`
Retorna el preu total del producte: `precio × cantidad`.

```js
const ratoli = new Producto("Mouse", 20, 2);
ratoli.calcularTotal(); // 40
```
