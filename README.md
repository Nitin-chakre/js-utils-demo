# js-utils-demo

Simulated `@seclore/*` infrastructure publisher for the multi-repo Syncpack governance demo. This repo is a workspace root with one package per `@seclore/*` library under `packages/`.

This repo deliberately has **no GitHub Actions workflow**. Its pushes do not trigger the governance pipeline — that's exactly the demo requirement (validation runs when `office-addin-demo` pushes, not when this repo pushes). The daily cron in `dependency-governance-demo` still catches drift here within 24 hours.

## Sibling repos

| Repo | Role |
|------|------|
| `dependency-governance-demo` | Owns `versions.json` and runs the validation; clones this repo on every governance run |
| `office-addin-demo` | Consumer that depends on the `@seclore/*` packages published from this repo |

## Layout

```text
js-utils-demo/
├── package.json                 # workspace root
├── .gitignore
├── README.md
└── packages/
    ├── auth-core/package.json
    ├── cache/package.json
    ├── error-handler/package.json
    ├── events/package.json          # version: 4.0.0  (intentionally behind BOM 4.2.0)
    ├── http-client/package.json
    ├── logger/package.json
    ├── parsers/package.json
    ├── storage/package.json         # version: 2.3.0  (intentionally ahead of BOM 2.2.1)
    └── utils/package.json
```

## Pushing to GitHub (one-time)

This repo has no placeholders to substitute and no secrets to configure. Just push:

```powershell
git add .
git commit -am "Initial js-utils publisher manifests"
gh repo create js-utils-demo --public --source=. --remote=origin --push
```

After this is on GitHub, the governance workflow in `dependency-governance-demo` will be able to clone it (using `GOVERNANCE_READ_TOKEN`) on every run.

## Verifying the "no trigger from js-utils" requirement

After all three repos are pushed and tokens are set:

```powershell
"<!-- silent push -->" | Add-Content README.md
git add . ; git commit -m "this should NOT trigger governance" ; git push
```

Open `dependency-governance-demo`'s Actions tab. **Nothing should appear.** That confirms the cross-repo trigger is wired correctly.
