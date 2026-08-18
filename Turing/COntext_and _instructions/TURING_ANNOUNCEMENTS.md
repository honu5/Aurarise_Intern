# Turing platform announcements

Rules announced by the Turing project leads (Slack and Telegram) that are not, or not yet, in the trainer guidelines. Newest first. When an announcement and `trainer_guidelines_v2.2.txt` disagree, the announcement wins.

---

## 2026-10-16: domain, category and subcategory mapping (blocks auto review)

> "The AR is blocked on metadata mapping and here is the correct mapping that will be used. You must change it to this if AR blocks it. Task will not go through if not changed."

**Use exactly these values.** A task with any other domain or category value does not get through auto review.

| `domain` (fixed, 5) | `field`: Turing calls it "category" (fixed list per domain) |
|---|---|
| `life-sciences` | `biology`, `ecology`, `medicine`, `neuroscience` |
| `physical-sciences` | `astronomy`, `chemistry`, `materials-science`, `physics` |
| `earth-sciences` | `atmospheric-sciences`, `environmental-sciences`, `geosciences`, `ocean-sciences` |
| `mathematical-sciences` | `applied-mathematics`, `formal-mathematics`, `operations-research`, `statistics` |
| `engineering-sciences` | `chemical-engineering`, `civil-engineering`, `electrical-engineering`, `mechanical-engineering` |

`subfield` (Turing: "subcategory") is free-form and names the specific focus area, for example `genetics`, `exoplanets` or `seismology`.

**Key names in `task.toml`.** The announcement says *category* and *subcategory*, but the `[metadata]` keys are `domain`, `field` and `subfield` (guidelines v2.2, lines 57–80). Do **not** add `category =` or `subcategory =` keys; v2.2 says a made-up field fails review.

```toml
[metadata]
domain = "mathematical-sciences"
field = "applied-mathematics"
subfield = "spectral theory of singular Sturm-Liouville operators"
```

**How to choose:**
- File the task by its core computational work, not by your department (v2.2).
- Fields are broad: `statistics` covers machine learning, `mechanical-engineering` covers aerospace and thermofluids, and `biology` covers genomics.
- `physics` and `chemistry` take no qualifier.
- Nearly all our tasks are numerical computation of a mathematical quantity, so they are `mathematical-sciences / applied-mathematics`.
- Use a physical domain only when the physics is the point: `dirac-billiard-spectra` is `physical-sciences / physics`, and `surface-wave-modes` is `earth-sciences / geosciences`.

**Check as of 2026-10-16:** all nine tasks in `tasks/` use valid domain and field values.
