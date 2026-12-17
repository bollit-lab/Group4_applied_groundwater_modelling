# Submission README — Group &lt;04&gt;

*Copy this file into your group folder, fill every `<...>` field, and include it in the
submission ZIP.*

## Group members and stewardship

Stewardship rotates — see `COLLABORATION.md`. Name the member who **actually ran** each
heavy notebook. In a two-person group one member holds two steward roles; in a
three-person group each member holds exactly one.

| Role | Member | Ran | Deputy |
|------|--------|-----|--------|
| Flow steward | `Mark Schaefer` | `case_study_flow_group_0.ipynb` | `Grant Kawamoto` |
| Transport steward | `Grant Kawamoto` | `case_study_transport_group_0.ipynb` | `Thomas Bolli` |
| Export steward | `Thomas Bolli` | `steward_export_lightweight.ipynb` + bundle QA | `Mark Schaefer` |

- [ ] Every member ran at least one master or steward-export notebook themselves.

## Card assignment & contribution statements

**Two cards per member, with extensions.** Cards **A, B, C, D and E** are required in
every group; a three-member group covers all six, two each. A two-member group has four
extension slots for five required cards, so one member carries a **third** card as a
**short card** — shipped analysis + interpretation, no extension. Mark it `(short)`.

One row per card — state what you produced **and what your extension added**.

| Member | Card | Contribution | Extension — what you computed and what you concluded |
|--------|------|--------------|------------------------------------------------------|
| `Grant Kawamoto` | `A` | `compared baseline groundwater heads with heads under full pumping at concession 120. identified a maximum drawdown of .728m and 98.51m^2 of modeled area with drawdown greater than 0.5m` | swept cutoffs from 0.1m to 2.0m to quantify how the reported drawdown and injection mound areas depend on the cutoff. showed that loweirng the cutoff from 0.5m to 0.4m increased the reported drawdown area from 98.51 to 540.55m^2 without changing the simulated heads. 
| `Grant Kawamoto` | `C` | `compared groundwater heads at full pumping with and without SC4 to quantify the effect of a 20% recharge reduction` | `mapped where pumping or reduced recharge had the larger effect. pumping or reduced recharge had the larger effect. pumping dominated near the doublet, while reduced recharge had the larger effect in 2,340 cells. explained why the zero residual does not prove the effects are independent and identified the recharge only run needed to test their interaction. ` |
| `Mark Schaefer` | `D` | `checked the net water balance for the base, scenario and wells_only case.` | `Set a closure limit that seemed acceptable, then calculated the total water balance by summing up all in- and outflows. All discrepancies undershot the 0.1% maximum acceptable error target. Individual contribution of which source contributed which water was not inside of the scope of this extension, thus it remains an open question and would require extensive particle tracking.` |
| `Mark Schaefer` | `F` | `checked for presence of all required export files, no issues were found.` | `presence of file may not indicate an error-free computation, thus various checks were run: did we have invalid (NaN) cells? Answer: No, and even between different states, all values are congruent with each other (subtracting results from different states does not result in invalid cells). Errors in the base data set (boundary locations, correctness of hydroconductivity values) were not checked and are thus a source of error.` |
| `Thomas Bolli` | `B` | `retrieved and plotted key values of PRT (forward and backward)` | `calculated the recirculation factor and compared mean PRT arrival time against transport peak arrival time, concluding on a fairly strong hydraulic recirculation and that PRT and transport times simulate two different physical processes at different locations` |
| `Thomas Bolli` | `E` | `plotted the breakthrough curve, retrieved arrival time and if the threshold was reached and wrote the interpretation. ` | `inverted the linear solute transport response to find critical source concentration with mesh sensivity, computed peak attenuation and the arrival time of the total concentration-weighted centroid and compared to the peak arrival time. Local mean conductivity and and aquifer thickness retrieved from the transport case study file was used to calculate the capture half-width of the well at full pumping rate and confirmed the spill site to line within.` |

- [ ] Every member owns **two** cards with extensions. *(Two-member group: one of you
      also carries the short card, so that member has three rows below — mark it
      `(short)`.)*
- [ ] No card is duplicated. A deliberate cross-check is **additional** work, not a
      replacement — if you did one, say what it showed: `<...>`
- [ ] Cards A, B, C, D and E are all covered. Two-member group: which card is the
      short one, and why that one? `<...>`
- [ ] Every **full** card's extension is completed: the computation **and** the written
      defensibility answer. *(The short card is the one exception — shipped analysis +
      interpretation only. Mark it `(short)` above.)*

## Report authorship

| Report section | Drafted by |
|---|---|
| Conceptual model, synthesis, limitations, conclusion | whole group |
| Method — flow | `Grant Kawamoto` |
| Method — transport | `Thomas Bolli` |
| Results — `A` + `C` | `Grant Kawamoto` |
| Results — `B` + `E` | `Thomas Bolli` |
| Results — `D` + `F` | `Mark Schaefer` |

- [ ] Every **computed** number quoted in `report.pdf` appears in a table under
      `tables/` produced from the frozen bundle. (Values you were *given* — α_L,
      porosity, your threshold — are cited from the config instead.)

## Included files checklist

Tick what is in this ZIP. The template notebooks keep their shipped filenames — **do not
rename them to your group number**. Your group is identified by **`group.number` in
`case_config.yaml`**; the `group_<N>/` folder name must match it, and the notebooks now
refuse to run if it does not.

- [ ] `case_config.yaml` (filled in) *(required)*
- [ ] `case_config_transport.yaml` (filled in) *(required)*
- [ ] `case_study_flow_group_0.ipynb` — master flow notebook, **with saved output** *(required)*
- [ ] `case_study_transport_group_0.ipynb` — master transport notebook, with saved output *(required)*
- [ ] `steward_export_lightweight.ipynb` — export notebook, with saved output *(required)*
- [ ] `scratch_<name>.ipynb` (one per member, **two cards each with their extensions run**;
      in a pair, one member also carries the short card) — with saved figures/tables
      *(required)*
- [ ] `scratch_io.py` — the FloPy-free reader (required for rerun) *(required)*
- [ ] `exports/` — the lightweight bundle (see below) *(required)*
- [ ] `figures/` and `tables/` — outputs produced by the scratch cards **and their
      extensions** *(required)*
- [ ] `report.pdf` — the group report, in the group folder root *(required)*
- [ ] `presentation.pdf` — in the group folder root *(required)*
- [ ] Presentation rehearsed and comes in **within the slot published on Moodle**

Flow **and** transport are both required for the final submission once the transport
phase has been assigned.

### `exports/` bundle contents

- [ ] `run_info.json` *(required)*
- [ ] `flow_heads_sub_base.gpkg` *(required)*
- [ ] `flow_heads_sub_wells.gpkg` *(required)*
- [ ] `flow_budget_summary.csv` *(required)*
- [ ] `transport_breakthrough.csv` *(required)*
- [ ] `transport_meta.json` *(required)*
- [ ] `flow_heads_sub_scenario.gpkg` *(required — Card C needs it)*
- [ ] `pathlines_summary.csv` *(required — PRT; Card B needs it. Absent means the flow
      master ran with `RUN_PRT = False`: set it `True`, re-run and re-export)*

All eight are required. The `exports/` bundle has **no optional parts** — `scratch_io`
tolerates a missing file so a card skips instead of crashing, but that is defensive
reading, not permission to omit it.

Optional non-export extras:

- [ ] presentation source file such as `presentation.pptx` *(optional — `presentation.pdf`
      in the group folder root is what is required)*
- [ ] report source file such as `report.md`, `report.tex` or `report.docx` *(optional —
      `report.pdf` is what is required)*

## Required exports we could not produce

This should be **empty**. If it is not, your bundle is incomplete and cards downstream
of the missing file cannot deliver. List anything absent, why, and what you did about
it — this must match `run_info.json → missing_required`:

- `<file — why it is missing, and what you tried>`

- [ ] `run_info.json → missing_required` is empty.

## Reproducibility note

- Every member's **scratch** notebook (`scratch_<name>.ipynb`) reruns from this ZIP
  **alone** — they are FloPy-free and read only the `exports/` bundle via `scratch_io.py`.
  This covers the **card extension code** each member wrote, not just the shipped cells.
- The **master** and **steward export** notebooks are **provenance records** (saved
  output). They are **not** expected to rerun from the ZIP because the heavy model
  workspaces are **excluded** (see below).

## What is excluded

The heavy MODFLOW / transport model workspaces under
`~/applied_groundwater_modelling_data/` are **not** part of this submission (hundreds of
MB, machine-specific). The lightweight `exports/` bundle stands in for them.

## Submission channel

Submit **one single ZIP** — no loose files, no split/multi-part archives.

- **Preferred: Moodle** — upload the single group ZIP.
- **Fallback: email** (if Moodle is unavailable or the ZIP is over the Moodle limit) —
  **one** email to **both lecturers** with **all group members in CC**. Attach the
  single ZIP if it is small enough; if it is too large to email, send a **SWITCHdrive
  link** to the single ZIP instead. One ZIP only — no loose files, no split archives.
- **Receipt** — a lecturer replies by email to confirm receipt. The **first lecturer
  confirmation** is the official receipt timestamp.

> **Moodle is the definitive source for the local course run.** The actual fallback
> lecturer email addresses, the Moodle assignment location, and any file-size limit are
> announced in Moodle / in class — they are **not** stored in this public repository.
> Check the current course announcement before submitting.

Record how you submitted:

- [ ] Moodle
- [ ] Email attachment (both lecturers, group in CC)
- [ ] Email with SWITCHdrive link (both lecturers, group in CC)
