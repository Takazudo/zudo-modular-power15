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

The reserved documentation origin is `https://zudo-modular-power15.zudolab.dev`. Production deployment is disabled pending reviewed activation.

## Local documentation checks

Use Node 26.15.1 and pnpm 11.5.2.

```sh
pnpm install --frozen-lockfile --strict-peer-dependencies
pnpm check
pnpm build
pnpm check:links
node --test scripts/deployment.test.mjs
export GITHUB_SHA="$(git rev-parse HEAD)"
echo "$GITHUB_SHA" > doc/dist/revision.txt
pnpm exec cf deploy ./doc/dist --dry-run --no-provision
node scripts/verify-site.mjs
```

These checks cover local documentation only. Circuit validation and publication review remain separate.

## Documentation deployment

Pull requests and main pushes validate the public build without Cloudflare credentials. Main pushes archive the checked site. Once enabled, the production job verifies the archive checksum, compares every prebuilt asset with the archive contents, checks the current main revision and publishes to `zudo-modular-power15-docs`. Only the publish step reads `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` from `zudo-modular-power15-docs-production`. The custom domain must already be bound. CI never provisions DNS.

Before removing the production guard, confirm the protected environment, domain, Worker identity and API metadata with the operator. A placeholder without a known revision fails closed. Review its exact deployment and version IDs and handle the initial transition in the activation PR. Never override a conflict or traffic split. After publication, CI checks the homepage, project page, assets, missing-page response and `/revision.txt` against the checked files. For rollback, coordinate restoration of the previous verified Worker version with the operator and reconcile remote state before resuming.

## Template provenance

The documentation host adapts the [default template](https://github.com/Takazudo/zudo-circuit-doc/tree/1a1fa15921cb7e6af1da392a58ef82775b356af1/packages/create-zudo-circuit-doc/templates/default). Its MIT notice is preserved in [LICENSE.template](LICENSE.template). This notice covers the template materials only.
