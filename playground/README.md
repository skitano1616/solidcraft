# Playground

A personal sandbox for trying SolidCraft from the headless CLI. Not part of the product.

- `parts/*.json`: command scripts (see `docs/scripts.md`), one per part.
- `out/`: exported STL/STEP and snapshots.

Run one from the repository root:

```sh
target/release/solidcraft-cli run playground/parts/box.json --out playground/out/box.step
target/release/solidcraft-cli snapshot playground/parts/box.json --out playground/out/box.png
```
