# qnative-lab

Publishes https://lab.qnative.site. The sources are in https://github.com/quantag/qnative (folder `lab`); the workflow
clones that repository, runs `python3 lab/build.py` and publishes `lab/site` with GitHub Pages, on every push here,
by hand, and every hour.

Setup: Settings > Pages > Source "GitHub Actions"; custom domain lab.qnative.site; DNS `lab CNAME quantag.github.io.`
