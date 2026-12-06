# Executive summary: a reviewed, open data publishing pipeline for WASH data
Lars Schöbitz, Prof. Dr. Elizabeth Tilley
2026-12-06

## The request

We ask the Swiss Data Science Center (SDSC) for one six month cycle of
engineering time, a Proof of Concept in the infrastructure format of the
[3rd National Call
2026](https://www.datascience.ch/call-for-projects-2026), written as the
on-ramp to a Full Development project of up to two years. The proposal
went in between 18 September and 7 October 2026. Status: decision
pending. The work would start in early 2027.

## The problem

Research data in the water, sanitation and hygiene (WASH) sector rarely
become reusable. Our audit instrument
[washopenresearch](https://openwashdata.github.io/washopenresearch/)
screened 8,403 articles in four sector journals. In the three without an
enforced data policy, one article in 54 reaches an open repository, and
88 percent of the supplementary files are Word or PDF only. Data
journals charge per article and review the description, not the data.
The gap is an open route without a fee that reviews the data itself and
discloses every AI contribution.

## What exists today

[openwashdata](https://openwashdata.org), built through five ETH Board
Open Research Data projects, won the National Prize for Open Research
Data 2024. [washr](https://openwashdata.github.io/washr/), an R package
on CRAN, turns a dataset cleaned with code into a documented data
package with dictionary, licence, citation metadata, website and DOI. We
published 64 packages with it.
[pkgreview](https://github.com/openwashdata/pkgreview) is our public
review standard: a deterministic check script sets the floor, Claude
Code skills run the review in public GitHub issues, and a named human
reviewer decides. A [public
prototype](https://github.com/openwashdata-dev/owdpublish) ran the whole
pipeline end to end on synthetic data.

## What the Proof of Concept builds

Authors send the files they have through one intake form on ETH
infrastructure, with questions on rights, consent and sensitivity, so
only cleared data move on. The pipeline builds the package with agents
in the loop, keeps every check as a versioned artifact, validates its
metadata exports against Frictionless, Croissant and schema.org, and
hands the result to two named reviewers. Out comes a reviewed data
package with a website, a data paper with figures from code and a DOI,
with every AI contribution disclosed. By month 6, at least five datasets
from authors outside our team are published this way.

## What we ask the SDSC for

The people who built the software are not software engineers. We ask for
engineers to design with us what a prototype cannot supply: a service
that runs unattended for people outside the team, with identity,
permissions, retention and a threat model for sensitive data, validated
metadata exports, and an honest evaluation of the agent layer that shows
what the model catches, what it invents and where it must never decide.
Global Health Engineering commits 0.5 FTE and pays for the ETH
infrastructure.

## Pilot partners and reach

Pilot submissions come from a sector journal, a cohort of ETH
researchers and the five doctoral students at Global Health Engineering.
The practice is not sector specific. The PI carries it as data steward
at ETH Zurich, Swiss Reproducibility Network member and ETH Library RDM
Summer School instructor. All software is public at
[github.com/openwashdata](https://github.com/openwashdata).

## Links

- openwashdata: <https://openwashdata.org>
- washr, the R package that builds a data package:
  <https://openwashdata.github.io/washr/>
- pkgreview, the review standard:
  <https://github.com/openwashdata/pkgreview>
- FAIR Data Publishing, the guide:
  <https://openwashdata.github.io/fair-publishing/>
- washopenresearch, the audit instrument:
  <https://openwashdata.github.io/washopenresearch/>
- The public prototype of the pipeline:
  <https://github.com/openwashdata-dev/owdpublish>
- SDSC 3rd National Call 2026:
  <https://www.datascience.ch/call-for-projects-2026>
