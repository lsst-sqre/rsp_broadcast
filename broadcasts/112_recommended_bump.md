---
summary: Notebooks - New recommended image (v30.0.15) fixes the visit image background bug
env:
  - idfprod
  - idfint
enabled: true
category: info
---

The recommended build of the science pipelines available in the RSP Notebook service has been upgraded to v30.0.15.
This fixes the DP2 bug where the visit image metadata marked the `skyCorr` background as "subtracted" instead of the `subtracted` background.
You can read the [pipelines release notes](https://pipelines.lsst.io/v/v30_0_15/releases/v30_0_0.html#release-latest).

*We recommend that you exit your notebook session and start a new one to take advantage of the latest release.*
