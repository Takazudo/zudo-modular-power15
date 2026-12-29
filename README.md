# Modular Power 15 V

15 V conversion design. The input interface uses J5.

This checkout includes eight project files from `Takazudo/zudo-pd` revision `f700caa21759c2ef99a6296e100664f996eb4b43`.

- **KiCad project settings** — `boards/zudo-modular-power15/zudo-modular-power15.kicad_pro` uses the new project filename, top-level sheet filename and sheet display name. The all-zero top-level sheet UUID and empty `sheets` list are unchanged.
- **Board B specification** — Only the output path (`OUT`) changed in `scripts/schgen/board_b_spec.py`. The project name seed (`PROJECT_NAME`) remains `board-b`.
- **Shared schematic generator** — `gen_schematic.py`, `schgen_core.py` and `sexp.py` in `scripts/schgen/` match the original files byte for byte.
- **Library tables** — In `boards/zudo-modular-power15/`, `sym-lib-table` and `fp-lib-table` use the `zudo-pd` alias and paths relative to the KiCad project directory.
- **Placement helper** — `scripts/pcb/board_b_layout.py` records Board B dimensions and component positions in millimetres.

Both referenced libraries are missing from this checkout. The symbol table points to `symbols/zudo-pd.kicad_sym`, which the generator needs to create the schematic. The footprint table points to `footprints/kicad/zudo-power.pretty`.

Static file comparisons confirmed the changes above. A native rebuild and the generated sheet UUID remain unverified.

The checkout contains no generated schematic or PCB layout. The static checks do not validate hardware or establish readiness for fabrication, assembly or production.

[Historical source revision](https://github.com/Takazudo/zudo-pd/tree/f700caa21759c2ef99a6296e100664f996eb4b43) · [Repository](https://github.com/Takazudo/zudo-modular-power15)

The reserved documentation origin is `https://zudo-modular-power15.zudolab.dev`. This tree has no deployment workflow.

## Local documentation checks

Use Node 26.15.1 and pnpm 11.5.2.

```sh
pnpm install --frozen-lockfile --strict-peer-dependencies
pnpm check
pnpm build
pnpm check:links
```

These checks cover local documentation only. Circuit validation and publication review remain separate.

## Template provenance

The documentation host adapts the [default template](https://github.com/Takazudo/zudo-circuit-doc/tree/1a1fa15921cb7e6af1da392a58ef82775b356af1/packages/create-zudo-circuit-doc/templates/default). Its MIT notice is preserved in [LICENSE.template](LICENSE.template). This notice covers the template materials only.
