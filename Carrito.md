# Carrito

Guarda **la llista de productes** que un usuari vol comprar.

## Propietats
| Propietat | Tipus | Què guarda |
|---|---|---|
| `productos` | `Producto[]` | Els productes afegits (comença buida) |

## Mètodes
| Mètode | Què fa | Retorna |
|---|---|---|
| `agregarProducto(producto)` | Afegeix un `Producto` al final de la llista | res |
| `calcularTotalCarrito()` | Suma el `calcularTotal()` de tots els productes (amb `reduce`, començant per 0) | `number` |
| `vaciarCarrito()` | Deixa la llista buida | res |

```js
const carret = new Carrito();
carret.agregarProducto(new Producto("Laptop", 1200, 1));
carret.agregarProducto(new Producto("Mouse", 20, 2));
carret.calcularTotalCarrito(); // 1240
```
