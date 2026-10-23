# Usuario

Representa **la persona que compra**. Cada usuari té el seu propi carret.

## Propietats
| Propietat | Tipus | Què guarda |
|---|---|---|
| `nombre` | `string` | Nom de l'usuari |
| `correo` | `string` | Correu electrònic |
| `carrito` | `Carrito` | Carret propi, creat buit al constructor |

## Mètodes
| Mètode | Què fa |
|---|---|
| `agregarProductoAlCarrito(producto)` | Passa el producte al seu carret (`carrito.agregarProducto`) |
| `finalizarCompra()` | Calcula el total del carret, el mostra per consola i buida el carret |

```js
const usuari = new Usuario("Juan", "juan@example.com");
usuari.agregarProductoAlCarrito(new Producto("Mouse", 20, 2));
usuari.finalizarCompra(); // Usuario Juan ha realizado una compra por un total de 40€
```
