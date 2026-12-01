# HOMEOS research demonstration

Website: https://aphrosa.github.io/homeos-reviewer-demo/

The complete bilingual HOMEOS interface is served by GitHub Pages. Analysis requests go directly from the browser to the independent HOMEOS service on ModelScope. Visitors stay on the GitHub Pages website.

No HOMEOS account is required. The application processes inputs and outputs in memory without an application database or report file store. DeepSeek assists extraction, field matching and unit interpretation; HOMEOS computes the scores. Report content and filenames are sent to ModelScope and DeepSeek. Application-level non-storage is not an end-to-end zero-retention guarantee. DeepSeek's current [Open Platform policy](https://cdn.deepseek.com/policies/zh-CN/deepseek-open-platform-privacy-policy.html) permits certain uses of API content for model improvement or training. Prefer fictional inputs for reviewer evaluation. This is a research demonstration, not a clinical diagnosis.

## Reviewer information (1 December 2026)

Use the site's **Using HOMEOS**, **Data & privacy**, and **Model & methods** controls for full bilingual documentation. These open in a dialog so reading the notice does not discard the form. Fictional UTF-8 CSV/TXT samples, a downloadable data notice and a version record are included. The built-in synthetic example runs the real model without calling DeepSeek; uploading the sample files uses the report parser.

The displayed whole-body score uses `whole_prediction`; the 17 physiological axes use `axis_*_Z`. Each percentage is the clipped min-max position of a raw ridge prediction within the fixed range from 1,731 held-out participants. It is not a population percentile or probability of health.

The repository contains the compiled frontend, not public model weights or the private backend source. A version record is not by itself a complete independent reproduction package.

## Publishing

`homeos-site.zip` contains the compiled static frontend, including the PDF and Word parsers. It contains no model checkpoint, API key, server configuration or user data. The matching SHA-256 file is checked before deployment.

The workflow in `.github/workflows/pages.yml` publishes the unpacked frontend using GitHub Pages. Pages must use **GitHub Actions** as its publishing source. To update the frontend, replace `homeos-site.zip` and `homeos-site.zip.sha256` in the same commit. Model inference remains on ModelScope.

Backend: https://liyueee-homeos-reviewer-probe.ms.show

The backend environment variable `HOMEOS_ALLOWED_ORIGINS` includes `https://aphrosa.github.io` and the ModelScope app origin. Credentials remain in the backend's private configuration.

Limits: one analysis at a time, at most 12 report-parsing requests per process per hour; counters reset on restart. Free shared compute availability depends on the provider.
