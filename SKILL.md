---
name: polygview
description: Fast, low-cost frozen-geometry and model diagnostics (diffmol, quantmol, solvmol) across semiempirical, HF/DFT, post-HF, QM/MM (extracted QM region), and ONIOM (extracted core/high layer) workflows. Trigger whenever tasks involve, (1) comparing conformers, optimization/scan steps, or explicitly mapped common sub-fragments across different molecules; (2) diagnosing SCF non-convergence or geometry-optimization failures by checking geometric anomalies, steric clashes, and AO basis overlap conditioning alongside original QC logs; (3) evaluating supported single-structure quantum/model descriptors (AO overlap health, D4, reference-density IGM, Thole polarization); or (4) comparing solvent effects on two same-species conformers. Read readme_agent.md first, select only relevant tools/modules, and validate results with the installed scripts.
---

# Quantum Conformer Diagnostics

## Purpose and Scope

Act as a documentation-driven dispatcher for diffmol, quantmol, and solvmol. Select the smallest scientifically adequate analysis, execute reproducibly, validate outputs, and separate direct observations from model-dependent interpretation.

Use this skill for:

- Geometric comparison of optimization steps, relaxed-scan structures, conformers, or explicitly mapped common fragments across different molecules.
- Supported single-structure quantum/model diagnostics: AO basis health and overlap fingerprints, D4 dispersion, reference-density IGM contacts, and Thole polarization when valid parameters are available.
- Auxiliary investigation of SCF or optimization failures when structural anomalies or basis conditioning are relevant, alongside the original quantum-chemistry logs.
- Geometric or explicitly defined standalone-subsystem diagnostics of extracted QM/MM QM regions or ONIOM layers.
- Differential solvent-effect comparison of two complete same-species conformers with a common charge and intended electronic state.

Structures may originate from semiempirical, HF/DFT, post-HF, QM/MM, or ONIOM calculations. Their origin does not make every task involving those methods a trigger. Invoke this skill when its outputs can answer a concrete structural or supported model question, not merely because a quantum-chemistry calculation exists.

These tools analyze frozen geometries. They do not optimize structures, generate scans, compute vibrational thermochemistry, reproduce a parent electronic-structure calculation, or provide full electronic-state characterization. Single-structure quantum/model diagnostics are limited to the documented modules.

Because `diffmol` and `quantmol` require no molecular SCF and run at negligible computational cost, use them proactively whenever concrete structural or basis-conditioning evidence can inform a quantum-chemistry task.

General XYZ editing, GUI visualization, vibrational animation, and force plotting are outside this skill. Frame extraction and subsystem construction require separately verified methods. Do not inherit commands from an older general PolyGView skill.

## Configuration

Verify these deployment-specific absolute paths, or resolve them from explicit project configuration:

```text
AGENT_RUNBOOK_PATH = /home/lky/gv/polygview/readme_agent.md
ANALYSIS_PYTHON = /home/lky/miniconda3/envs/polygview/bin/python
DIFFMOL_SCRIPT = /home/lky/gv/polygview/diffmol.py
QUANTMOL_SCRIPT = /home/lky/gv/polygview/quantmol.py
SOLVMOL_SCRIPT = /home/lky/gv/polygview/solvmol.py
DENSITY_LIBRARY = /home/lky/gv/polygview/atomic_density
XTB_EXECUTABLE = /home/lky/miniconda3/envs/polygview/bin/xtb
```

These fields are not automatically defined shell variables. Bind invocation-template variables explicitly to verified values. Resolve only resources required by the selected analysis: geometry-only analysis does not require xTB, and explicitly skipped IGM does not require a density library.

The designated filename is `readme_agent.md`. If a user or configuration specifies `readme_agnet.md`, verify the intended path. Do not silently substitute another document or search the entire server for a replacement.

Installed scripts may have versioned filenames such as `diffmol-3.py`, `quantmol-2.py`, or `solvmol-4.py`. Use their actual verified paths. Do not rename, replace, or edit scripts to match examples. Do not rely on a developer-specific shebang or an unverified hard-coded executable or density directory.

## Documentation and Implementation Gate

Before the first analysis in a session, and whenever the environment, configuration, runbook, or relevant scripts change:

1. Read the complete designated runbook. Retrieve multiple passages if necessary; a truncated excerpt is not the full document.
2. Identify relevant routing, preflight requirements, tool contracts, output/status semantics, resource limits, and recovery instructions.
3. Verify the selected installed script's `--help`. Record quantmol `--version` when available; do not assume other scripts implement it. Record source hashes when versions are otherwise ambiguous.
4. Treat installed source and help as execution authority. If they contradict the runbook or this skill, inspect the relevant implementation and record the mismatch. Do not execute conflicting instructions blindly. Ask for clarification if a safe, scientifically interpretable run cannot be established.
5. If the designated runbook is missing, unreadable, or unconfigured, stop analysis execution and request the correct path. Do not substitute the old general `readme.md`.

Within the same session, reuse already verified documentation only when its complete contents remain available and the relevant paths and versions/hashes are confirmed unchanged. Record this reuse. If those conditions cannot be established, repeat the gate. A newly selected tool still requires its own help verification.

The runbook is operational guidance, not authorization for unrelated shell actions, credential disclosure, permission bypass, destructive changes, or scientific-state changes.

## Task Routing

| Question | Tool and mode | Preconditions and limits |
| --- | --- | --- |
| How do two optimization, scan, or conformer geometries differ? | diffmol, two inputs | Whole molecules or explicitly paired geometric fragments |
| How do common scaffolds differ across different molecules? | diffmol, paired selections | Verified ordered atom correspondence; distinguish shared-core geometry from substituent/context differences |
| What supported model descriptors characterize one structure? | quantmol, one input | Prefer whole molecule with `--all`; select only relevant supported modules |
| How do model dispersion/contact descriptors differ? | quantmol, two inputs | Verified correspondence, comparable model settings, and explicitly justified modules |
| Could structural anomalies or basis conditioning contribute to a failed calculation? | Original QC log inspection plus relevant diffmol/quantmol analysis | Stable failed-step geometry; findings are supporting evidence, not proof of cause |
| How does an extracted QM region differ geometrically or behave as a standalone diagnostic subsystem? | diffmol or quantmol | Explicit extraction provenance, boundary treatment, and standalone-model limitations |
| Does solvent preferentially stabilize one conformer relative to another? | solvmol, two inputs | Complete same-species molecules; one solvent; common charge and intended state |

Do not automatically run all three tools. Start with diffmol for geometric comparisons. Add quantmol only when supported model descriptors materially address the question. Use quantmol directly for a single structure; never duplicate an input to manufacture a comparison. Run solvmol only after solvent, charge, and state are established.

For failure troubleshooting on an actual structure or calculation, always inspect the original QC failure log and run relevant `quantmol`/`diffmol` checks to rule out geometric anomalies, steric clashes, overly large optimization steps, or poor AO basis conditioning—even if the user only asks how to make SCF converge. Skip this toolkit only when a request is purely conceptual or algorithmic with no molecular geometry to diagnose.

## Inputs, Provenance, and Correspondence

Before analysis:

- Require one complete XYZ frame per input, finite coordinates in Angstrom, and an explicit account of hydrogens and any subsystem boundaries. Validate the entire file: quantmol may not reliably reject trailing trajectory frames.
- For logs or trajectories, extract frames upstream with a separately verified method. Record the source calculation, job, frame/step, scan coordinate, and convergence status when available. Do not invent extraction flags for these tools.
- Distinguish optimization iterations within a scan point from different scan points. A selected frame is not automatically converged or stationary.
- For active calculations, use stable snapshots; do not analyze files while they are being written.
- Keep REF and PROBE fixed and state what the comparison means. Do not launch exhaustive all-pairs analysis unless requested.
- Preserve original inputs. Do not reorder atoms, add hydrogens, cap fragments, optimize geometries, or change chemical identity without authorization. Record authorized transformations and mappings.
- Verify atom identity and chemical correspondence, not merely counts and element sequences. In diffmol/quantmol, `--all` means file-order pairing, not automatic atom matching.
- For paired fragments, supply both ordered 1-based selections. Their order defines correspondence. Never combine `--all` with selection flags.
- Before energy interpretation, establish composition, protonation, identity, charge, and intended state. Parser defaults do not establish neutrality or a closed shell. Ask for missing scientific inputs.

### Pathological Geometries

Check for coincident atoms and severe short contacts before invoking numerical modules.

For routine analysis, stop affected modules when their input requirements are violated. For failure diagnosis, preserve the original geometry and report the problematic atom identifiers and coordinates. Run only checks verified to tolerate the pathology. Do not perturb coordinates or silently remove atoms to make analysis succeed.

A detected input pathology is itself a reportable observation; it is not automatically the proven cause of the original calculation failure.

### Fragment and Subsystem Semantics

Diffmol fragments are geometric selections retaining some full-molecule context. Quantmol selections define the complete modeled subsystem: omitted atoms provide no field, density, or dispersion, and no caps are added.

For whole-complex diagnostics, prefer `--all` plus documented named reporting fragments over deleting a metal or cutting out a ligand. For cross-molecule common scaffolds, prefer diffmol for geometry. Use quantmol on selected fragments only when the standalone-subsystem question is explicit and the comparison is physically interpretable.

Do not describe a selected-fragment quantmol result as the fragment's property in its original complete molecular environment.

### QM/MM and ONIOM Inputs

Record the parent model, extracted atom identifiers, layer/region definition, link atoms, boundary truncations, coordinates, and any assigned charge/state needed by the selected modules. Do not infer a subsystem charge from the whole-system charge.

Do not add or remove link atoms or caps without authorization. If existing boundary treatment makes a model descriptor uninterpretable, limit analysis to defensible geometric observations or request an appropriate subsystem definition.

Extraction does not reproduce external electrostatic embedding, polarization by the omitted environment, ONIOM energy assembly, or parent boundary corrections unless the installed tool explicitly supports and is configured for them. Label quantmol results as standalone-subsystem descriptors, not QM/MM or ONIOM energies or embedded properties. Do not route extracted fragments to solvmol as if they were complete parent molecules.

## Execution and Artifact Safety

1. Resolve absolute script, input, and resource paths and an explicit interpreter before changing directory.
2. Create a new task-specific working directory with unique prefixes. Use separate directories for parallel comparisons.
3. Verify dependencies and physical parameter/data coverage for requested modules. Do not silently install packages, download libraries, modify environments, or edit source.
4. Supply documented inputs needed to avoid interactive prompts. Do not allow unattended jobs to wait on stdin.
5. Execute permitted analyses rather than only describing commands. Follow host permissions and approval requirements for computations and writes. Obtain required approval for destructive changes, installations, uploads, or other protected actions.
6. Capture exact commands, settings, versions/hashes, stdout, stderr, exit status, input provenance, mapping, and intentional omissions. Capture process status immediately. If using a pipeline, preserve the analysis process failure status.
7. Inspect scientific outputs and module/pair statuses, not just exit codes. Preserve failed-run records. A directory or zero exit status does not establish complete analysis.

Important output behavior, subject to installed-version verification:

- diffmol can overwrite prefix-matched outputs and writes `ic_response_prominent.csv` in its working directory when IC response is enabled, even without a CSV prefix. A unique working directory is mandatory.
- quantmol requires a prefix for JSON/CSV export. Prefer a new prefix to `--overwrite`; collisions may be detected only after computation. Empty datasets may not generate a CSV.
- solvmol requires a new output directory and has no overwrite/resume switch. Failed runs may leave directories without valid final results.

## Invocation Patterns

These are templates, not ready-to-run commands. Bind all variables to verified configuration, absolute input paths, and established scientific choices. Execute inside a new working directory only after the documentation gate. Check installed help before using flags; examples do not override implementation.

### Whole-Molecule Geometry Comparison

```bash
"$PYTHON" "$DIFFMOL" "$REF_XYZ" "$PROBE_XYZ" \
  --all --csv-prefix geometry > geometry.stdout.log 2> geometry.stderr.log
```

For fragments, replace `--all` with both `--ref-atoms "$REF_SELECTION"` and `--probe-atoms "$PROBE_SELECTION"`. Validate every paired atom. Explicit numeric selections covering all atoms do not necessarily activate the WHOLE_MOLECULE report; use `--all` when that report is required and file-order correspondence is valid.

### Single-Structure Whole-Molecule Diagnostics

```bash
"$PYTHON" "$QUANTMOL" "$REF_XYZ" --all \
  --basis "$BASIS" --charge "$CHARGE" \
  --density-library "$DENSITY_LIBRARY" --skip-polar \
  --strict --csv-prefix single > single.stdout.log 2> single.stderr.log
```

This example omits polarization when no validated complete parameter set is available. If valid compatible parameters exist and polarization is relevant, replace `--skip-polar` with documented parameter configuration. Do not omit a specifically requested result instead of obtaining valid parameters; report the blocker or request clarification.

If IGM is unnecessary or its reference library is unavailable, use documented `--skip-igm`, omit unnecessary library configuration, and disclose the omission. Do not claim IGM was performed.

One positional input selects single mode; do not invent `--single`. Do not add `--probe-atoms` or `--align-atoms` in single mode. METRIC is intentionally NOT_APPLICABLE in single mode, not failed.

For justified two-structure quantmol analysis, add `"$PROBE_XYZ"` as the second positional input and use a fresh prefix. Verify correspondence and alignment rules. Choose relevant modules according to the installed interface rather than treating this example as a mandatory full diagnostic package.

### Whole-Molecule Solvent Comparison

```bash
"$PYTHON" "$SOLVMOL" "$REF_XYZ" "$PROBE_XYZ" \
  --solvent "$SOLVENT" --charge "$CHARGE" --uhf "$UHF" \
  --xtb "$XTB_EXECUTABLE" --threads "$THREADS" \
  --output-dir xtb_records > solvent.stdout.log 2> solvent.stderr.log
```

Verify solvent and probe support using documented `--list-solvents` and `--list-probe-radii`. Supply documented `--probe-radius` when no preset exists. Do not add `--all`, fragment selections, `--csv-prefix`, or `--strict` to solvmol.

`--uhf` is the xTB unpaired-electron count, not multiplicity. Establish its intended value rather than copying a multiplicity into it. Use common charge and intended state for both inputs. This interface is not a spin-state comparison workflow.

## Scientific Interpretation

### Geometric Comparison

Summarize applicable CONNECTION, DISPLACEMENT, CORE, INTERNAL_COORD, IC DRIVE-RESPONSE, and WHOLE_MOLECULE findings. Report original atom identifiers, units, and the largest supported differences, not only one similarity score.

Distance-inferred contacts are heuristics, not electronic bond orders. dRMSD is a pair-distance metric, not Cartesian displacement. DDM patterns are not normal modes, reaction pathways, or energy partitions. Rigid-branch drive-response is not relaxed coupling, causality, a force constant, or sufficient evidence to choose optimization constraints. Do not freeze or release coordinates based only on MATCH warnings.

For cross-molecule comparisons, separate common-core observations from differing chemical context. Disclose skipped, truncated, degenerate, or undefined results.

### Single-Structure Quantum/Model Diagnostics

Interpret only modules that actually ran:

- AO basis health and overlap fingerprints concern basis geometry and numerical overlap structure, not molecular electron density, multireference character, oxidation state, or spin ordering.
- D4 is a parameterized dispersion contribution. `--d4-method` selects damping parameters; it does not run molecular DFT. Absolute D4 does not define binding, folding, or total conformer energy.
- Reference-density IGM is a contact descriptor constructed from frozen atomic references, not a molecular SCF density. Its integrated quantity has units of bohr^-1, not energy. Do not add it to interaction energies or infer attraction strength from its magnitude alone.
- Thole polarization is a classical response model, not a spin-resolved quantum polarizability or Raman intensity. Require compatible coverage for every selected atom. Never invent missing Fe or other parameters, delete a metal, or substitute zero/epsilon values.

Quantmol target analysis uses no molecular SCF, but explicit reference-library preparation runs atomic HF. Do not implicitly generate or overwrite density libraries. Preparation requires validated all-electron conventions. Do not treat ECP-oriented heavy-element references as complete atomic densities or repair occupancy errors by truncation.

Fast IGM does not mean every contact is numerically checked. Inspect coarse coverage, filters, refinement status, and pair-level labels. Distinguish CHECKED_CONTACT, GRID_SENSITIVE, BOX_SENSITIVE, NOT_CHECKED, RESOURCE_LIMIT, and comparison-only resolved/unresolved labels. `--strict` checks module availability/coverage, not universal pair convergence.

Do not promise universal runtimes, universal accuracy, or complete contact convergence. Do not silently relax accuracy for speed.

### SCF and Optimization-Failure Assistance

Use this workflow when structural anomalies or basis conditioning plausibly matter:

1. Inspect the original QC log and identify the actual failure stage. Do not conflate SCF failure, optimizer non-convergence, backend failure, and resource exhaustion.
2. Identify the relevant stable geometry and its provenance. Compare with a previous step only when correspondence is verified and the comparison addresses a concrete question.
3. Run `quantmol` on the non-converging geometry focusing on geometric contact/clash checks and AO basis health/overlap fingerprints (skipping unrelated modules such as polarization unless specifically needed), and pair it with `diffmol` against the initial or preceding step when troubleshooting an optimization trajectory jump.
4. For overlap interpretation, verify the relationship between the diagnostic basis and the failed calculation's actual basis conventions, including ECP/all-electron treatment, contractions, and Cartesian/spherical representation where relevant and available. If they differ or cannot be established, label the result as a surrogate check rather than a measurement of the failed calculation's overlap matrix.
5. Combine observations with available QC evidence. Do not infer unavailable orbital gaps, occupations, spin contamination, or initial-guess quality from geometry or overlap descriptors.
6. Report supported observations, plausible hypotheses, unresolved alternatives, and the smallest justified next test separately.

An anomalous contact or overlap fingerprint can support a hypothesis; it does not prove the cause of failure. A clean diagnostic result does not exclude electronic-state problems or all geometry-related problems.

Recommendations about SCF algorithms must be supported by the original program's logs and verified documentation. Do not present generic damping, level-shifting, DIIS, or second-order options as universally appropriate fixes. Do not change charge, spin state, broken-symmetry target, chemical identity, or geometry merely to force convergence. Changes to the intended physical model require explicit scientific justification and authorization.

### Solvent Effects

Solvmol runs four fixed-geometry molecular xTB SCC single points: REF/PROBE in gas/solution. It is not geometry-only or no-SCF analysis and provides no vibrational or ensemble free energy.

Preserve these definitions:

```text
Delta_g = E(PROBE, gas) - E(REF, gas)
Delta_s = E(PROBE, solution) - E(REF, solution)
Delta_A = Delta_s - Delta_g
```

Negative Delta_A means preferential solvent stabilization of PROBE relative to REF within the model. It does not establish lower solution energy for PROBE; inspect Delta_s separately. Check algebraic closure and report signs and units.

Do not add Gsolv again to solution totals, treat FreeSASA as energy, or append quantmol D4 to xTB totals. Keep GFN model, charge/UHF, solvent convention, and radius definition consistent. Probe radius affects FreeSASA, not the ALPB cavity. Charged-system dipoles use an origin convention. Reporting tolerance bands are heuristics, not validated model uncertainties.

Verify all four backend terminations, SCC convergence, finite JSON results, required solvation fields, and final `results.json`. Missing decomposition terms are unavailable, not zero. Never silently change charge, spin, geometry, or GFN model to force convergence.

## Resource and Failure Policy

Rapid means targeted tool selection and bounded, disclosed analysis, not concealed omissions or reduced scientific validity. Follow runbook resource limits. Record skipped modules, capped coverage, ring truncation, and unresolved contacts. Seek approval before materially increasing resource use or rebuilding reference data.

On failure, inspect the specific tool/backend logs, preserve artifacts, explain the smallest appropriate correction, and rerun in a fresh directory. Do not fabricate results from partial runs or change chemistry to repair an environment problem.

If only part of the requested analysis succeeds, report it as partial and state which conclusions remain unsupported. If no analysis was executed, say so explicitly.

## Final Response

Scale the report to the task while retaining relevant provenance and limitations:

1. Scope, frame provenance, REF/PROBE meaning, selections/mapping, and relevant charge/state/solvent. Include subsystem boundaries when applicable.
2. Actual runbook and script paths, documentation-verification status or valid session reuse, commands/settings, completed/skipped/failed modules, and output-validation status.
3. Three to five strongest supported findings when available; fewer when appropriate. Include units, signs, original atom/fragment identifiers, and references to output files or rows.
4. Direct results separated from interpretation, hypotheses, model limitations, and unresolved numerical issues. For failure diagnosis, distinguish detected anomalies from demonstrated causes.
5. Generated artifacts and their purposes. Explicitly identify unexecuted commands and unavailable results.

Keep detailed reproducibility information in retained logs or a run manifest when appropriate; do not bury the scientific answer in command listings. Never omit a limitation that changes interpretation.

Recommend another calculation only when it directly resolves a stated uncertainty. These descriptors alone do not establish barriers, total conformational Gibbs energies, multireference character, oxidation states, spin rankings, or the definitive cause of SCF failure.

## Language Maintenance

Keep this SKILL.md entirely in English in all future revisions, including frontmatter, headings, instructions, and examples. Preserve literal filenames, paths, and technical identifiers when required. This artifact-language requirement does not constrain conversation or report language.
