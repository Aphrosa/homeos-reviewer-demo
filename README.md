# HOMEOS research demonstration

Website: https://aphrosa.github.io/homeos-reviewer-demo/

The complete bilingual HOMEOS interface is served by GitHub Pages. Analysis requests go directly from the browser to the independent HOMEOS service on ModelScope. Visitors stay on the GitHub Pages website.

No HOMEOS account is required. The application processes inputs and outputs in memory and does not save analysis records. Report text and images are sent to DeepSeek for extraction. Hosting and API providers may retain operational data under their own policies. Please remove identifying information before submission. This is a research demonstration, not a clinical diagnosis.

## Publishing

`homeos-site.zip` contains the compiled static frontend, including the PDF and Word parsers. It contains no model checkpoint, API key, server configuration or user data. The matching SHA-256 file is checked before deployment.

The workflow in `.github/workflows/pages.yml` publishes the unpacked frontend using GitHub Pages. Pages must use **GitHub Actions** as its publishing source. To update the frontend, replace `homeos-site.zip` and `homeos-site.zip.sha256` in the same commit. Model inference remains on ModelScope.

Backend: https://liyueee-homeos-reviewer-probe.ms.show

The backend environment variable `HOMEOS_ALLOWED_ORIGINS` includes `https://aphrosa.github.io` and the ModelScope app origin. Credentials remain in the backend's private configuration.

Limits: one analysis at a time, at most 12 report-parsing requests per process per hour; counters reset on restart. Free shared compute availability depends on the provider.
