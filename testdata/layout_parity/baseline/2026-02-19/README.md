# Layout Parity Baseline (2026-02-19)

This directory stores pinned stress-parity reports generated with:

```sh
bun run scripts/compare_layout_stress.ts --local-layout-engine dagre-parity --json /tmp/layout_stress_dagre_parity.json
bun run scripts/compare_layout_stress.ts --local-layout-engine elk --official-flowchart-renderer elk --json /tmp/layout_stress_elk.json
```

Copied into:

- `dagre-parity.json`
- `elk.json`

Snapshot summary:

- `dagre-parity`: `fixtures=13`, `structuralOk=13`, `avgWeightedGapIndex=0.0672`, `avgMajorRankExactMatchRate=0.7554`, `totalMajorRankCompositionMismatches=0`, `avgLogicalCrossingMultiplier=0.8839`
- `elk`: `fixtures=13`, `structuralOk=13`, `avgWeightedGapIndex=0.2698`, `avgMajorRankExactMatchRate=0.1260`, `totalMajorRankCompositionMismatches=154`, `avgLogicalCrossingMultiplier=1.0023`

Use:

```sh
moon run scripts/check_layout_parity_gates.mbtx
moon run scripts/check_layout_parity_gates.mbtx -- --profile target
moon run scripts/check_phase_parity_gates.mbtx
```
