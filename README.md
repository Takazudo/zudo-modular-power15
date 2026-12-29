# Modular Power 15 V

15 V conversion design. The input interface uses J5.

This repository includes documentation and one approved declarative power board specification, `scripts/schgen/board_b_spec.py`, from `Takazudo/zudo-pd` revision `f700caa21759c2ef99a6296e100664f996eb4b43`. Only the schematic output path (`OUT`) changed. The project name seed (`PROJECT_NAME`) remains `board-b`.

The checkout lacks the complete symbol set and schematic generator needed for a native build. The generated sheet UUID remains untested. Including this file does not imply adoption of the full source revision, PCB or hardware validation, or approval for fabrication or production.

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
