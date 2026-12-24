# Packaging for Palomar

Palomar (https://palomar-registry.org) is a registry of machine-checked Lean proofs. A submission
is an exact commit of a public GitHub repository, with a Challenge/Solution pair. The Challenge
states the result. Comparator checks that the Solution proves exactly the Challenge's statements,
using only the permitted axioms, under Lean's kernel and under independent kernels (NanoDa,
con-ron). Then an AI editorial review compares the formal statements with their informal
descriptions.

The rules change. Before you package, read the current versions:

- the policy: https://github.com/PalomarRegistry/PalomarPolicy (`CONTRIBUTING.md`);
- the verifier: https://github.com/PalomarRegistry/PalomarSubmission (`README.md`; templates
  in `tests/fixtures/`; taxonomies in `taxonomies/`);
- the agent instructions: https://submit.palomar-registry.org/llms.txt.

Clone the policy and verifier repositories to a scratch directory. Their scripts check the metadata
and sources locally.

Package every project for Palomar unless the user declined (SKILL.md, Phase 0). The files and the
local checks need no permission, and they make the project ready to submit whenever the user
decides to.

## Contents

1. Repository requirements
2. Challenge and Solution
3. `comparator.json`
4. `formalization.yaml`
5. Local checks
6. CI
7. Publishing
8. The preflight
9. Submitting and registering

## 1. Repository requirements

- `lean-toolchain` names a Lean release or release candidate, no older than the minimum in
  PalomarSubmission's `toolchains.json`, and identical to the pinned Mathlib commit's
  `lean-toolchain`.
- `lakefile.toml` (or `lakefile.lean`) and `lake-manifest.json` are committed. Dependencies are
  public GitHub repositories pinned to full commit hashes; the manifest provides the pins.
  Mathlib must be pinned to a commit on its `master` branch or to an exact release tag. Use the
  release tag for the toolchain, because of the next point.
- Everything that the Challenge imports, directly or indirectly, must come from Lean core, Mathlib,
  Tau Ceti or CSLib, at pins on Palomar's allowlist, and from nothing else. Importing Tau Ceti or
  CSLib is allowed, but it marks the entry as having qualified statement dependencies. No other
  statement dependency is accepted, not even a project that Palomar has already registered.
- Only the Challenge's imports are restricted. Dependencies used only by the Solution may be any
  public GitHub repository pinned to a commit, including a project that Palomar has registered
  (PalomarSubmission's README: "arbitrary pinned dependencies remain available to the proof in
  `Solution.lean`"). A general library split out of a formalization (SKILL.md, Phase 2) can
  therefore be registered on its own and still be imported by the formalization's proofs. Package
  it as an entry of its own, or several (`separate-packages.md`, Section 5).
- A library that tracks Mathlib's `master`, as Tau Ceti does, requires a specific Mathlib commit:
  use the commit its manifest pins, and compare the resulting manifest with Verso's, as below.
- The Challenge must render. After verification, Palomar renders it with the release of Verso
  (Lean's documentation tool) for the project's toolchain, and merges Verso's Lake manifest into
  the project's. If both pin a package at different revisions, the render stops, and the
  submission stalls at the Challenge renderability check. The preflight does not render, so
  compare the pins yourself: every package that appears both in `lake-manifest.json` and in
  Verso's manifest for the toolchain's tag must have the same `rev`.

  ```sh
  gh api 'repos/leanprover/verso/contents/lake-manifest.json?ref=<toolchain tag>' --jq .content | base64 -d
  ```

  Mathlib's release tag for the toolchain usually pins the same revisions as Verso; a later
  `master` commit soon does not. Moving Mathlib to the tag means rebuilding and rechecking
  everything. When a dependency forces a `master` commit, compare anyway: on the same toolchain,
  the shared packages often still match.
- Every `.lean` file, including scripts and unused files, uses the module system and has at most
  10,000 lines. The Challenge has at most 1,000 lines and 100 KiB, and gets a warning above 300
  lines or 32 KiB. Template fragments that generators assemble are not modules: name them
  `*.lean.in`.
- Exactly one license file at the root, with the standard SPDX text, matching `project.license`.
  Apache-2.0 is the common choice; copy the text unchanged.
- Code adapted from another project keeps that project's notice: every file that contains adapted
  code says so in its header (the source, its commit and its license), and the license text stays
  in the repository. Check this by comparing the files with the source, not from memory: a file
  that copied part of one proof is adapted code too.
- No build outputs, no Git submodules, no Git LFS.
- The submission's files are in `palomar/PaperName/` (`lean-project.md`, Section 2). A submission
  names its Comparator configuration and its metadata file (`comparator_config_path`,
  `formalization_metadata_path`, repository-relative), and the configuration names the Challenge
  and Solution modules. Palomar takes a Challenge's source root from its path, so the source
  directory `palomar/` is accepted. Only the licence must be the single root file. Several papers
  in one repository are several submissions (`multi-paper.md`, Section 7).

## 2. Challenge and Solution

- The Challenge, `palomar/PaperName/Challenge.lean` (module `PaperName.Challenge`), contains only
  the statements of record, with `sorry` proofs, in Mathlib's vocabulary: the paper's main results,
  and the compared theorems that tie unfamiliar definitions to known facts (end of this section). It
  imports nothing from the project. Use Tau Ceti's or CSLib's vocabulary only when restating its
  definitions would cost more than the qualified mark (Section 1). Restate project definitions
  inline with Mathlib constructions. For example, a probability over a finite set becomes a count
  divided by a cardinality. Write the module docstring as a plain-language account of each theorem,
  with every convention it uses. State the results exactly as the paper does, including quantifiers
  and constants, except for obvious misprints, which are corrected and documented (SKILL.md, Rules).
- A conditional result states each assumed result as a hypothesis, never as an axiom. Several may
  be bundled in a class of hypotheses, named for what it is. Write the class in the signature of
  each theorem that needs it. Do not declare it with `variable`, which hides which theorems use it.
  Keep data and assumptions apart: the class takes the data as parameters. The module docstring
  lists the assumed results, with their sources. Since the Challenge imports nothing from the
  project, the hypotheses' definitions, and the objects they mention, belong to the block of
  shared definitions below, and the library's statements use the same names.
- When the statements need definitions too large to restate inline, keep them in one module of the
  paper's library, `PaperName/Defs.lean`, between two marker comments. Copy that block word for
  word into the Challenge with `scripts/sync_challenge_defs.py`; CI runs it with `--check`.
  Comparator requires the constants that the statements use to be the same in the Challenge and in
  the Solution's environment, and the exact copy makes them the same without bridge lemmas. Keep the
  block in a module that imports exactly what the Challenge imports, and put in it every definition
  that the Challenge defines, in the same order. Lean stores some proofs that elaborating a
  definition needs as auxiliary lemmas, named after the first declaration of the module that needs
  them and reused by later ones: a numeral such as `(2 : ℝ)` needs a proof of `Nat.AtLeastTwo 2`. A
  definition elaborated in another module, or after other declarations, can then refer to an
  auxiliary lemma of another name, and Comparator rejects it with "Const does not match between
  challenge and target". Put the Challenge's theorems in a namespace of their own,
  `PaperNameChallenge`. Then the Solution, which imports the library, can restate them without
  clashing with the library's names.
- The Solution, `palomar/PaperName/Solution.lean` (module `PaperName.Solution`), repeats each
  Challenge theorem word for word, with the same names and types, and proves it from the rest of
  the project. Bridge lemmas translate between the project's definitions and the Challenge's
  vocabulary. The Solution imports the paper's library and serves as its entry point.
- Both belong to the lakefile's library `Palomar`, whose source directory is `palomar/`, a default
  target declared after the library of the code (`lean-project.md`, Section 3).
- The editorial review checks that every definition of the Challenge has its ordinary meaning.
  The compared theorem that ties an unfamiliar definition to something known (SKILL.md, Phase 3)
  is the evidence.

## 3. `comparator.json`

The configuration is `palomar/PaperName/comparator.json`, and it names the modules, not the files:

```json
{
  "challenge_module": "PaperName.Challenge",
  "solution_module": "PaperName.Solution",
  "theorem_names": ["PaperNameChallenge.theorem1_1", "PaperNameChallenge.theorem1_2"],
  "definition_names": [],
  "permitted_axioms": ["propext", "Quot.sound", "Classical.choice"],
  "enable_nanoda": true
}
```

## 4. `formalization.yaml`

The metadata is `palomar/PaperName/formalization.yaml`. Start from the current template,
`tests/fixtures/palomar-template-formalization.yaml` in PalomarSubmission, and replace every
`TEMPLATE` value. The rules that matter most:

- `project.authors` and `project.responsible_maintainers` are people only: the user, or whoever
  they name. Credit AI systems in `automation.methods`, one entry per system, with `method:
  agent` (or `manual`, `copilot`, `autonomous`, `other`), `models`, `framework`, `tool_setup`,
  and costs, or "not tracked".
- `project.description` is the public abstract: the subject and the main results, for a reader
  who knows mathematics. Keep it short, and state what is proved. Palomar shows it as plain text
  that keeps line breaks. Separate paragraphs with an empty line, which a folded block (`>-`)
  writes as two empty lines.
- `classification.arxiv` takes 1–8 codes and `classification.msc2020` up to 8. Each must exist in
  PalomarSubmission's `taxonomies/arxiv-categories.json` or `taxonomies/msc2020-codes.json`.
  Check them. Codes classify the mathematics of the result. Do not use 68V15 or 68V20 (theorem
  proving, formalization of mathematics): Palomar's editorial review rejects them, since
  formalizing a result in Lean does not make theorem proving its subject.
- `sources`: the paper, with `author_endorsement: not-contacted` unless the authors were contacted,
  and the works it cites that matter to the formalization. The `relationship` of each, the paper's
  included, says what the formalization does with the source's result:
  - `formalizes`: it proves the source's result by the source's argument. This is the paper's usual
    label, also when some of its claims are corrected;
  - `independently-proves`: it proves the same result by another argument, also when the source was
    not read;
  - `adapts`: it proves a changed, specialized or extended form of the result, by any argument;
  - `background`: it proves no result of the source. The work gives context, only its argument is
    used, or its result is assumed, and the note says which.

  When two labels fit, use `adapts` if the statement differs from the source's in substance, not
  only in notation. The note names the argument used (the source's, another work's, a library
  theorem, or the formalization's own) and the differences in scope. A result that
  the formalization presents first is declared by a source of `type: original-proof` with
  `relationship: other`, and every other source is then `background` or `other`
  (`original-results.md`). Results of the project's own beyond the paper are a submission of their
  own, with the paper as `background` (`original-results.md`, Section 4).
- `related_formalizations`: earlier, independent formalizations, as found in Phase 0, each with
  `relationship: independent` (or another honest value) and a note that says whether this work
  consulted it. An old draft of this same project does not belong here. Palomar does not index
  "duplicated or lightly repackaged work without useful provenance": if the result is already
  formalized, say so plainly, and tell the user before submission.
- `automation`: fill it from the run log (SKILL.md): the model(s), the framework and harness with
  their versions, `tool_setup` naming the procedure (this skill, with its repository and commit) and
  the number of agents, `cost.wall_time` with the elapsed time and the total agent time, and
  `spend_usd` if known, otherwise "not tracked". The figures must agree with `CREDITS.md`. Give
  every AI system with a material role its own entry. The coordinating main session counts (one
  that gave the tasks, relayed the user's decisions or wrote documents), and so does a model that
  took over a session part-way, for example after a usage limit. Take the model of each step from
  the transcripts, not from memory: in Claude Code, the `message.model` of each assistant line,
  with the sub-agents' transcripts under `<session>/subagents/`. `CREDITS.md` and `automation`
  name the same systems. End `automation.notes` with a pointer to `docs/PaperName/CREDITS.md` in
  the repository at the submitted commit.
- `status`: `sorry_count: 0`, `sorry_in_definitions: 0`, `axioms: []`. `scope` says exactly what
  is and is not formalized. Claim cited results only for the citations that the paper's proofs use
  (Phase 1 marks each citation as used in a proof or only for context). Never write "every result
  the paper cites" or "everything is proved" while the report lists citations that only give
  context. `scope` and `project.description` say that those are not formalized, and name their
  kinds (earlier bounds, earlier results). A conditional formalization says so at the start of
  `scope` and of `project.description`, and names the assumed results; `fidelity.divergences` lists
  them.
- `fidelity.divergences`: every reading of the paper and every deviation from it, in the
  statements and in the proofs: the corrections of statements, the readings, and every departure
  from the paper's proofs with its reason (or a sentence saying that every proof follows the
  paper's). They must agree with the report.
- `review.status`: honest. `agent-reviewed` if only AI systems reviewed it; never imply a human
  review that did not happen. `review.reviewers` names the reviewers. For agent reviews, give one
  entry for each reviewing agent (or group of agents), with its model, its round and what it
  checked, as in `CREDITS.md`. Never write `none` beside notes that describe reviews.
- `alignment.statements`: one entry for each Comparator theorem, giving its source, Lean name,
  module and status.

The editorial review also reads the README, which sums up the report's account of the literature:
the history of the problem, the sources, the earlier, concurrent and later work, and the other
formalizations. For a well-known problem, Palomar also expects a careful comparison of the
Challenge with the standard formulation of the problem.

## 5. Local checks

Run Palomar's metadata and source checks from a clone of PalomarSubmission. Point `R` at a fresh
clone of the project (`git clone <project> <scratch dir>/check`), so that untracked files in your
working directory, such as notes, do not count:

```sh
python3 -c "
import sys; sys.path.insert(0, '.')
from pathlib import Path
from scripts import submission_contract as sc, source_requirements as sr
R = Path('<scratch dir>/check')
sc.load_formalization_metadata(R / 'palomar/PaperName/formalization.yaml'); print('metadata OK')
summary, issues = sr.inspect_lean_sources(R); print(summary['files_checked'], 'files', issues)"
```

Run Comparator from the project root, in a bubblewrap sandbox (Lake's built-in command). `lake env`
puts the toolchain's `bin/` directory, which holds the NanoDa kernel (`nanoda_bin`), on the path:

```sh
lake env lake comparator --config=palomar/PaperName/comparator.json    # expect "Your solution is okay!"
```

If the toolchain has no `nanoda_bin`, run a copy of the configuration with
`"enable_nanoda": false`. Palomar runs its independent kernels (NanoDa and con-ron) whatever the
file says.

## 6. CI

`assets/lean_action_ci.yml` builds the project on every push, runs the axiom audit, and checks
that the Challenge's copy of the shared definitions (if any) and the documentation's links and
tables are up to date. The CI workflow of the Lake `math` template also generates API documentation
for every imported module, including Mathlib, which can take hours. Use the asset instead, unless
the user wants that documentation.

## 7. Publishing

Creating the GitHub repository, pushing, making it public, running the preflight, submitting and
registering each need the user's explicit permission (SKILL.md, Rules).

- After the repository is created, add the CI badge to the top of the README, before the commit
  that will go through the preflight and be submitted.
- The verifier fetches the repository anonymously, so the repository must be public before the
  preflight.
- Palomar and GitHub detect the license with the `licensee` gem, which recognizes only the
  standard text. After the first push, `gh api repos/<owner>/<name>/license --jq .license.spdx_id`
  shows what GitHub detects.

## 8. The preflight

Palomar asks you to run its full verification workflow on the exact commit before you submit, and
to submit only when the report says `status: pass`. The preflight does not render the Challenge or
run the editorial review (Section 1).

1. Copy `assets/palomar_preflight.yml` to `.github/workflows/palomar_preflight_papername.yml`,
   one workflow per paper. Pin both the `uses:` reference and `pipeline_commit` to the same full
   PalomarSubmission commit
   (`git ls-remote https://github.com/PalomarRegistry/PalomarSubmission.git HEAD`). `request_id`
   must be exactly 12 lowercase letters or digits. Its `options` always name both files of the
   paper, since neither is at the root:
   `"comparator_config_path":"palomar/PaperName/comparator.json","formalization_metadata_path":"palomar/PaperName/formalization.yaml"`.
2. The workflow's `options` also declare the authorization relationship, which the public report
   records. Check with the user that it is accurate, and ask before running the workflow.
3. Run it on the commit to submit (`gh workflow run palomar_preflight_papername.yml --ref main`).
   If you push again, run it again: the submitted commit must be the one that passed.
4. Download the report, whose artifact is named after the `request_id`, and read it:

   ```sh
   gh run download <run-id> -n mechanical-report-<request_id> -D <scratch dir>/preflight
   python3 -c "import json, sys; d = json.load(open(sys.argv[1])); print(d['status'], d['errors'], d['warnings'])" <scratch dir>/preflight/mechanical-report.json
   ```

   Only `status: pass` counts. If it is anything else, read `errors`, `build_log_tail` and
   `comparator_log_tail`, and fix the problem. Then, with the user's permission, push and run
   the preflight again.
5. An error that the report attributes to Palomar itself, such as a toolchain that its verifier
   does not recognize yet, is not the repository's to fix: change nothing in the repository, and
   tell the user. Look for the fix in PalomarSubmission's recent commits and issues. Once it is
   merged, pin the workflow's `uses:` reference and `pipeline_commit` to a commit that contains it,
   and, with the user's permission, run the preflight again. If no fix or issue exists, offer to
   report the problem there; opening the issue needs the user's permission too.

## 9. Submitting and registering

Submissions go to https://submit.palomar-registry.org only. Before submitting, show the user:

- the repository (`owner/name`);
- the full 40-character commit (the one that passed the preflight);
- the paths of the Comparator configuration (`palomar/PaperName/comparator.json`) and of the
  metadata (`palomar/PaperName/formalization.yaml`);
- the authorization relationship. This is a claim about the user ("I am a responsible author or
  maintainer"), and Palomar records it permanently.

Then offer the ways to submit:

- The browser (the user signs in with GitHub). This gives the stronger proof of who submitted.
- The `gh` route described in `llms.txt` (intake, a temporary tag, a secret gist, verify,
  then delete both). Palomar records that this route proves less than the browser sign-in: tell
  the user that the two are not equivalent. Never drive the browser sign-in yourself.

After submission, Palomar verifies again, renders the Challenge, and runs its editorial review.
Follow it on the status page, or with `GET /api/submission` and the access token, as described in
`llms.txt`. When a submission stays at the Challenge renderability check, check the pins of
Section 1: a conflict there does not go away if you retry. Fix it, and, with the user's
permission, submit the corrected commit as a new submission. Treat the access token as a secret,
and do not post the review publicly. Registering publishes the review and is permanent. Show the
user the review and what registering would publish, and register only when they decide to.
Read the review with `GET /api/review` and the same token. The editorial review reads the README,
the report, `CREDITS.md` and `formalization.yaml` together. It asks for changes when they disagree:
a coverage claim that the report contradicts, a model in `CREDITS.md` missing from `automation`,
or a reviewer list that contradicts the notes. Fix what it asks in the repository. With the user's
permission, submit the corrected commit as a new submission. Registering or withdrawing the old one
is the user's decision.
