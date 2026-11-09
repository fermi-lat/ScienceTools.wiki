> **Status:** Two parts are still manual: the automated bump job (`publish-brew.yml`) and the init-script reference-data path fix. Until both are done, follow the manual instructions in steps 2 and 4.

## Overview

Fermitools is distributed through Homebrew from the tap [`fermi-lat/homebrew-fermitools`](https://github.com/fermi-lat/homebrew-fermitools). It has two formulas:

| Formula | Source repository | Template in source repo |
|---|---|---|
| `fermitools` | [`fermi-lat/ScienceTools`](https://github.com/fermi-lat/ScienceTools) | `recipe/brew/fermitools.rb` |
| `fermitools-data` | `fermitools-data-recipe` | `brew/fermitools-data.rb` |

Conda packaging (`recipe/meta.yaml`, Anaconda `fermi` channel) stays the same. Homebrew is released alongside it.

**Contents**

1. [One-time prerequisites](#0-one-time-prerequisites)
2. [Prepare the release in ScienceTools](#1-prepare-the-release-in-sciencetools)
3. [Tag the release](#2-tag-the-release)
4. [Update the data formula](#3-update-the-data-formula-only-if-the-data-changed)
5. [Bump the fermitools formula in the tap](#4-bump-the-fermitools-formula-in-the-tap)
6. [Tap CI and publishing](#5-tap-ci-and-publishing)
7. [Check the release](#6-check-the-release)
8. [After the release](#7-after-the-release)
9. [Release candidates](#release-candidates)
10. [Troubleshooting](#troubleshooting)

---

## 0. One-time prerequisites

Check these before the first release.

- [ ] **Tap repository** `fermi-lat/homebrew-fermitools` exists. It contains:
  - `Formula/fermitools.rb`
  - `Formula/fermitools-data.rb`
  - `.github/workflows/tests.yml` (runs `brew test-bot`)
  - `.github/workflows/publish.yml` (runs `brew pr-pull`)
- [ ] **`pr-pull` label** exists in the tap (Issues/Pull requests → **Labels** → **New label**).
- [ ] **Ruleset on `main`** in the tap:
  - It requires only the status checks that actually run, for example `test-bot (macos-26)` and `test-bot (ubuntu-latest)`.
  - Its **Bypass list** includes the actor whose token `publish.yml` pushes with, for example a `HOMEBREW_TAP_ADMIN_TOKEN` secret.
- [ ] **Tap workflow permissions:** Settings → Actions → General → **Read and write**, with **Allow GitHub Actions to create and approve pull requests** turned on.
- [ ] **`HOMEBREW_TAP_TOKEN` secret** is set in ScienceTools and in fermitools-data-recipe. It is a fine-grained token with **Contents** and **Pull requests** write access to the tap only.
- [ ] **`homebrew-packaging-support`** is merged in both source repos.
- [ ] **Known gaps** are fixed or accepted:
  - [ ] `fermitools-init.sh` sets `EXTFILESSYS`/`TIMING_DIR` to `$(brew --prefix)/share/fermitools/refdata/fermi`, not to the `fermitools` keg.
  - [ ] `ObsSim` is restored in `cmake/entry_points.txt`, or its absence is documented.
  - [ ] The Linux runner is either supported by the formula, or removed from both the `tests.yml` matrix **and** the ruleset's required checks.

---

## 1. Prepare the release in ScienceTools

1. Set the version in `recipe/meta.yaml`. CMake reads its project version from this line.
   ```jinja
   {% set version = "X.Y.Z" %}
   ```
2. Set the same version in `recipe/brew/fermitools.rb`:
   ```ruby
   version "X.Y.Z"
   ```
3. Run `main-ci.yml` on the release commit:
   ```sh
   gh workflow run main-ci.yml --ref <branch> -f logLevel=warning
   gh run watch
   ```
4. Check that all of these pass:
   - [ ] `build-conda-pkg`
   - [ ] `run-baseline-tests`
   - [ ] `build-brew-pkg`

> **Note:** `build-brew-pkg` uses `continue-on-error`, so the overall run can be green even if the brew job failed. Open the job and check it yourself.

---

## 2. Tag the release

```sh
git tag Fermitools-X.Y.Z <commit>
git push origin Fermitools-X.Y.Z
git ls-remote https://github.com/fermi-lat/ScienceTools.git 'refs/tags/Fermitools-X.Y.Z*'
```

Write down the **full 40-character commit hash**:

- **Lightweight tag:** use the `refs/tags/Fermitools-X.Y.Z` line.
- **Annotated tag:** use the `refs/tags/Fermitools-X.Y.Z^{}` line. That is the commit the tag points to.

---

## 3. Update the data formula (only if the data changed)

Do this **before** step 4 if the new fermitools release needs new data.

1. In fermitools-data-recipe, change the version in **both** `meta.yaml` and `brew/fermitools-data.rb`. CI checks that they match.
2. Update the formula's `revision:` to the new upstream `fermitools-data` commit.
3. Update the `sha256` of any resource that changed:
   ```sh
   shasum -a 256 <file>
   ```
4. Wait for `build-brew.yml` to pass in fermitools-data-recipe.
5. Open a PR in the tap that updates `Formula/fermitools-data.rb`.
6. Once `test-bot` passes, add the `pr-pull` label.

---

## 4. Bump the `fermitools` formula in the tap

### Manual

```sh
cd "$(brew --repo fermi-lat/fermitools)"
git switch main && git pull --ff-only
git switch -c fermitools-X.Y.Z
```

Edit `Formula/fermitools.rb`:

```ruby
url "https://github.com/fermi-lat/ScienceTools.git",
    tag:      "Fermitools-X.Y.Z",
    revision: "<full 40-char commit hash>"
version "X.Y.Z"
```

- Delete the existing `bottle do ... end` block, if there is one. `pr-pull` writes a new one.
- `revision:` is **required**. For git URLs, `brew audit` fails without it.

Check, commit and open the PR:

```sh
brew style fermi-lat/fermitools/fermitools
brew audit --strict --online fermi-lat/fermitools/fermitools
git commit -am "fermitools X.Y.Z"
git push -u origin HEAD
gh pr create --fill
```

### Automated (once `publish-brew.yml` exists)

The `publish-brew.yml` job in ScienceTools should run only when `baseline_label == 'main'` and the conda tests have passed. It runs:

```sh
brew bump-formula-pr --no-fork --no-browse \
  --tag=Fermitools-X.Y.Z --revision=<sha> \
  fermi-lat/fermitools/fermitools
```

It authenticates with `HOMEBREW_GITHUB_API_TOKEN: ${{ secrets.HOMEBREW_TAP_TOKEN }}`.

---

## 5. Tap CI and publishing

1. `tests.yml` runs `brew test-bot` on the PR:
   - style check and `brew audit`
   - build from source
   - the formula's `test do` block
   - building the bottles
2. When **every** required check is green, add the `pr-pull` label:
   ```sh
   gh pr edit <PR#> --repo fermi-lat/homebrew-fermitools --add-label pr-pull
   ```
3. `publish.yml` then:
   - uploads the bottles to the tap's GitHub Releases,
   - commits the `bottle do` block,
   - pushes it to `main` and closes the PR.
4. Watch the run:
   ```sh
   gh run watch --repo fermi-lat/homebrew-fermitools
   ```

---

## 6. Check the release

On a clean Mac:

```sh
brew update
brew tap fermi-lat/fermitools
brew install fermitools            # should pour a bottle, not compile
brew test fermitools
source "$(brew --prefix)/share/fermitools/fermitools-init.sh"
gtselect --help
python3.12 -c "import pyLikelihood"
```

Also check:

- [ ] `fermitools-data` was installed as a dependency.
- [ ] `brew link --dry-run fermitools-data` shows no file conflicts.
- [ ] A short likelihood or `gtselect` smoke test runs and finds the reference data.

---

## 7. After the release

- [ ] Announce the release:
  - Existing users: `brew update && brew upgrade fermitools`
  - New users: `brew tap fermi-lat/fermitools && brew install fermitools`
- [ ] Note when `HOMEBREW_TAP_TOKEN` expires, and renew it in both repos before then (`gh secret set HOMEBREW_TAP_TOKEN --repo <repo>`).
- [ ] Make sure the template formulas in the source repos (`tag`, `revision`, `version`) match the published versions in the tap.

---

## Release candidates

- Go through the same steps with an `-rc` tag, for example `Fermitools-X.Y.Z-rc1`, on a **branch** of the tap.
- Let `tests.yml` build and test it, but **don't add `pr-pull`** unless you want users to receive it.
- Homebrew has nothing like conda's `dev`/`rc`/`main` labels. Anything merged into the tap's `main` goes to every user.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Stable: Git should specify a full commit hash in revision:` | The formula has `tag:` without `revision:` | Add the 40-character commit hash (see [step 2](#2-tag-the-release)) |
| PR stays **BLOCKED** although all jobs are green | The ruleset requires a check name that no longer runs | Remove the stale check under Settings → Rules → **main protection** |
| `publish.yml` fails with "protected branch" / "repository rule violations" | `pr-pull` pushes straight to `main` and the ruleset has no bypass | Add the push token's actor to the ruleset bypass list |
| macOS job shows **cancelled** | `fail-fast` stopped it after another matrix job failed | Fix the failing job; the cancelled one has no problem of its own |
| Ubuntu build fails | The formula has only been set up for macOS (`llvm`/`libomp`) | Add Linux support, or remove `ubuntu-latest` from the matrix **and** the ruleset |
| Tools can't find reference data at runtime | The init script points `EXTFILESSYS` at the `fermitools` keg | Point it at `$(brew --prefix)/share/fermitools/refdata/fermi` |
| `bump-formula-pr` can't fork | Fine-grained tokens can't fork | Use `--no-fork` |