# InfraLens

Interactive Terraform security research exhibit for the Fundamentals of Cybersecurity project at the University of Toledo.

Team: Norah Alraddadi (Checkov), Samay Das (KICS), and Abrar Hossain (Trivy).

## Website

`site-source.zip` preserves the complete prebuilt website under `site/`, its validator under `scripts/`, and editable React/TypeScript source under `frontend/`. The archive contains HTML, bundled JavaScript/CSS, recorded evidence, corrected TerraGoat results, and downloadable runner packages. GitHub Actions extracts the archive before validating and publishing the website. This archive layout supports a complete browser upload while preserving directory paths. The website requires no frontend build or external database. The included source can rebuild the interface with the pinned dependency lockfile.

The recorded SSH demonstration includes all three scanners: Checkov 3 → 2, KICS 6 → 4, and Trivy 2 → 1 findings. The SSH before/after and TerraGoat datasets support recorded replay, scanner selection, findings filters, category comparisons, and JSON/CSV export in the browser. `site/results.html` presents the corrected three-tool TerraGoat comparison. Live Checkov/KICS/Trivy scans run on the user's own computer using the downloadable Python/Docker runner; GitHub Pages serves static content only.

## Publish on GitHub Pages

1. Push these files to the `main` branch.
2. In the repository's **Settings > Pages**, choose **GitHub Actions** as the source.
3. Run **Deploy InfraLens to GitHub Pages**, or push another commit to `main`.
4. Open the website URL reported by the successful deployment.

The included workflow extracts `site-source.zip`, validates its files, and deploys `site/`. Local links are relative so assets, evidence and downloads work under a repository project URL as well as a domain root. The workflow uses GitHub's built-in token; no personal token or cloud credentials belong in this repository.

## Local preview

Clone or download the repository, then extract the website from the repository root:

```bash
python3 -m zipfile -e site-source.zip .
python3 scripts/validate_site.py
python3 -m http.server 8000 --directory site
```

Open `http://localhost:8000`. To update the website, edit the extracted files and replace `site-source.zip` with a ZIP containing the complete `site/`, `scripts/`, and `frontend/` directories. The static preview supports recorded replay and downloads; it does not provide the scanner API. To run real scans, extract `site/downloads/infralens-local-runner.zip` and follow its README.

## Rebuild the interface

After extracting the archive, copy the published assets into the frontend public directory and build:

```bash
python3 scripts/prepare_frontend.py
cd frontend
npm ci
npm run build
```

The build writes `frontend/dist/`. Replace `site/` with that output, validate it with `python3 scripts/validate_site.py` from the repository root, then recreate `site-source.zip`. The recorded evidence retains the original raw reports and input snapshots; KICS uses the documented offline reanalysis. Replay does not execute scanners.

## Corrected saved results

| Measure | Value |
|---|---:|
| Checkov findings | 215 |
| KICS findings | 145 |
| Trivy findings | 113 |
| KICS rows with resource and category | 120 |
| Pairs shared by all three scanners | 38 |

The KICS update preserved all 145 findings, recovered 21 resource labels and classified all 61 observed rule IDs. Twenty-five rows remain outside resource/category matching because they concern missing resources or variables/outputs. The analysis package contains original reports, hashes, revised comparisons and review notes.

Category overlap is exploratory control-family agreement, with mixed security and non-security controls. It does not establish scanner accuracy, identical rule predicates or a controlled speed ranking. The recorded runtimes are historical scan observations. No scanners execute when the hosted page replays evidence.

## Included third-party material

TerraGoat is an intentionally insecure training corpus. Example credentials and insecure settings are test data, not deployment instructions. Its preserved license and notice are included with the downloadable runner; a license copy is under `site/datasets/`. Bundled dependency notices are retained. No new license is assigned to third-party material by this repository.

## GitHub documentation

- [Automatic Pages deployment](https://docs.github.com/en/get-started/start-your-journey/deploying-your-website-automatically)
- [About GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
