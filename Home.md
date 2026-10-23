# Wiki · Compres (0614 P4)

Aquesta wiki explica el codi de `compras.js`: una botiga en línia molt senzilla on un usuari afegeix productes al seu carret i finalitza la compra.

## Pàgines
- [[Producto]] — un article amb nom, preu i quantitat.
- [[Carrito]] — la llista de productes d'un usuari.
- [[Usuario]] — la persona que compra.
- [[Funcionament]] — què passa, pas a pas, quan s'executa el fitxer.

## Com es relacionen les classes
```
Usuario ──té un──▶ Carrito ──conté molts──▶ Producto
```
Cada `Usuario` crea el seu propi `Carrito` en néixer. El `Carrito` guarda una llista de `Producto`, i cada `Producto` sap calcular el seu preu total.

## Com s'executa
```bash
node compras.js
```
