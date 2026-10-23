# Funcionament de compras.js

Què passa, línia a línia, a la part final del fitxer:

1. Es creen dos productes:
   - `producto1`: Laptop, 1200 €, 1 unitat → total 1200 €.
   - `producto2`: Mouse, 20 €, 2 unitats → total 40 €.
2. Es crea l'usuari Juan (`juan@example.com`). El constructor li crea un `Carrito` buit.
3. Juan afegeix els dos productes al carret amb `agregarProductoAlCarrito()`.
4. `finalizarCompra()`:
   1. Demana al carret el total: `calcularTotalCarrito()` suma 1200 + 40 = **1240**.
   2. Mostra per consola: `Usuario Juan ha realizado una compra por un total de 1240€`.
   3. Buida el carret amb `vaciarCarrito()`, per si torna a comprar.

## Sortida
```
Usuario Juan ha realizado una compra por un total de 1240€
```
