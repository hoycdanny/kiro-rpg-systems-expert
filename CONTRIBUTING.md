# Contributing Guidelines

Thank you for your interest in contributing. Bug reports, corrections, new derivations and additional documentation are all valued — and in a project that is essentially a body of quantitative claims, **corrections are the most valuable contribution there is**.

Please read this document before opening an issue or pull request.

## Reporting Bugs / Requesting Content

Use the GitHub issue tracker. Check existing open and recently closed issues first.

For this project, the most useful issue is **"this number is wrong, and here is the arithmetic"**. Every `HIGH`-confidence claim in this repo is supposed to be independently recomputable, so if you can recompute one and get a different answer, that is a bug report we can act on immediately. Include:

- Which file and section (`filename.md` §x.y)
- The claimed value and your computed value
- The arithmetic you used

For content requests, describe the **numeric question you could not answer** with the existing files, not just the topic name. "Add a section on crafting" is hard to act on; "there's no way to compute expected attempts when crafting can consume the input on failure" is actionable.

## Contributing via Pull Requests

Before sending a pull request, please ensure:

1. You are working against the latest `main`.
2. You have checked existing open and recently merged PRs.
3. You have opened an issue to discuss any significant work.

### Project-Specific Guidelines

This project is a **Knowledge Base Power**: prose, tables and JSON. There is no build step and no test runner. The quality bar is therefore entirely about correctness and consistency of the content, and the following rules are how that bar is enforced.

#### Every number must be hand-verifiable

If you add a numeric claim, add the arithmetic that produces it in the same place.

```
1.12^50 ≈ 289.0
累積 = 100 × (289 − 1)/0.12 = 240,000
```

A number a reader cannot check is a number they have to take on faith, and this Power's entire value proposition is that they don't have to. If a value comes from simulation or telemetry rather than arithmetic, say so and cite the source and version.

**Before submitting, actually recompute your own numbers.** Rounding drift is the most common defect in this repo's history — see `templates/level-curves/geometric-r112.json`, where three values were wrong at the 5–10% level in the first draft.

#### Confidence levels are mandatory

Every concrete value gets `HIGH`, `MEDIUM` or `UNVERIFIED`:

| Level | Means | You must also provide |
|---|---|---|
| `HIGH` | Derivable mathematics | The derivation or a verification line |
| `MEDIUM` | Design convention with reasoning | Why, and what premise would change it |
| `UNVERIFIED` | Industry impression, not verified | **A calibration path** — how the reader measures it themselves |

Two failure modes to avoid:

- **Writing `MEDIUM` as if it were `HIGH`.** "The industry generally uses 1.15" is `UNVERIFIED`. "1.15 makes the last level cost 942x the first, which is within the completable range" is a defensible `MEDIUM`.
- **`UNVERIFIED` without a calibration path.** That just hands the problem back to the reader. If you add an `UNVERIFIED` claim, also add it to the expiring-claims table in `verification-policy.md` §6 with a checked date.

#### Cross-references must resolve

References use the form `` `filename.md` §x.y ``. **Read the target file and confirm the section number exists before you write it.** A wrong cross-reference is worse than no reference: it costs the reader their ability to verify your work, and it does so silently.

Never restate a number that lives in another file. Point at the original instead, so there is exactly one place to update.

#### Terminology must stay consistent

Follow `steering/language-zh-tw.md`:

- Traditional Chinese (Taiwan) technical vocabulary in the steering files and `POWER.md`
- The reserved English terms in §2.3 stay in English — TTK, EHP, DoT, CC, DR, pity, archetype, build, respec, trap option, mandatory node, snapshot, Little's law, coupon collector, Monte Carlo, DAG, HIGH/MEDIUM/UNVERIFIED, and the numeric type names
- No space between Chinese and Latin characters or numerals
- Formulas always in code blocks, with English short variable names (`atk`, `def`, `HP`, `k`, `p`, `T`, `λ`) matching implementation field names

Terminology drift causes spec-vs-implementation mismatches, and that class of bug is silent.

#### No vague acceptance criteria

These may not appear as a criterion anywhere: 合理, 差不多, 應該沒問題, 比較平衡, 適當, 酌情調整, 視情況 — or their English equivalents (reasonable, about right, fairly balanced, adjust as appropriate). They are not mechanically decidable, so they are equivalent to no criterion. See `language-zh-tw.md` §6 for the rewrite table.

Correct: `N ∈ [6.4, 10.0] and N(L) has no monotonic trend`.

#### Steering files (`steering/`)

- Keep files single-purpose. Kiro loads steering on demand, so a large combined file defeats the mechanism.
- Every file needs the `<!-- File Purpose / 本檔案用途: ... -->` comment and an `## English Summary` section at the top. The summary must carry the key results *with their confidence levels*, so a non-Chinese reader gets the substance and not just a topic list.
- Every file needs a closing "這份指引做不到什麼" section. Stating the boundary is part of the content, because the upstream agent reports these limits verbatim to users.
- Front matter is `inclusion: auto`.

#### Templates (`templates/`)

- Valid JSON. Verify before submitting:

  ```bash
  for f in $(find templates -name '*.json'); do python3 -c "import json;json.load(open('$f'))" || echo "FAIL $f"; done
  ```

- Every template needs the standard `_meta` block: `template_id`, `template_version`, `steering_ref`, `used_by_workflow`, `confidence`, `calibration_required`, `checked_date`.
- Design templates (`damage-formulas/`, `level-curves/`, `loot-tables/`, `skill-trees/`, `status-effects/`) need `red_flags_to_check` and `handoff_simulation`. Simulation specs deliberately do not — they carry `known_bias` and a scenario-specific `trap` instead. See `templates/README.md` for the per-category field list.
- `calibration_required` must list every field a user has to replace with their own measured data. Templates are starting points, never shippable numbers.
- Simulation specs must keep field names aligned one-to-one with the YAML format in `verification-policy.md` §3, so they convert directly.

#### `POWER.md`

If you add a workflow or a template directory, update **all** of: the workflow list, the templates table, `templates/README.md`, and the project-structure tree in every README. Counts drift fast — the templates count has already been wrong once.

#### Multilingual READMEs

`README.md` (English) is the source of truth. If you change it, reflect the change in `README_ZH.md`, `README_CN.md`, `README_JP.md` and `README_KR.md`. All five must keep:

- The identical language nav bar on line 3
- The same headings in the same order
- Identical numbers, formulas, file paths, URLs and link targets
- The reserved English terms in Latin script

#### Do not add knowledge that belongs elsewhere

This Power has deliberate boundaries (see `POWER.md` "能力邊界"). Contributions that add engine implementation details, monetisation design, netcode, narrative content, general simulation methodology, or experiential judgement will be redirected — not because they are wrong, but because a second copy in the wrong place is the failure mode this whole architecture exists to prevent.

### Submitting

1. Fork the repository.
2. Make your change. Please focus on the specific change you are contributing — wholesale reformatting makes the substance hard to review.
3. Verify your numbers and your JSON.
4. Commit with clear messages.
5. Open a pull request and answer the default questions.
6. Watch for CI failures and stay in the conversation.

GitHub has docs on [forking a repository](https://help.github.com/articles/fork-a-repo/) and [creating a pull request](https://help.github.com/articles/creating-a-pull-request/).

## Finding something to work on

Look at existing issues, particularly anything labelled `help wanted`.

Standing needs that are always welcome:

- **Recompute existing claims** and report discrepancies
- **Refresh the expiring-claims table** in `verification-policy.md` §6 — every entry there has a checked date and will eventually go stale
- **Translate README changes** into the four non-English versions
- **Add worked examples** to `workshop/` for game types not yet covered

## Code of Conduct

See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Security

If you find a potential security issue, please do **not** open a public GitHub issue. Note that this project ships no executable code — no MCP server, no scripts, no dependencies — so the realistic surface is limited to the hook file and any command shown in documentation. Report concerns privately to the repository owner.

## Licensing

See [LICENSE](LICENSE) (MIT). We will ask you to confirm the licensing of your contribution.
