# Where was this AI tested?

Look up a radiology AI tool on the FDA list and see which countries its test patients came from, with the sentence from its public FDA summary and the page it is on.

**Open it: [djouadi-research.github.io/where-was-this-ai-tested](https://djouadi-research.github.io/where-was-this-ai-tested/)**

![Where was this AI tested?](docs/share.jpg)

## What we found

Of the 1,293 summaries read (FDA list saved on 22 December 2026):

| The summary names, for the test patients | Tools |
| --- | --- |
| no country | 786 |
| the US and no other country | 344 |
| a country outside the US and Africa | 157 |
| an African country | 6 |

## What it can't tell you

- A tool that names no country may well have been tested abroad. Its summary doesn't say so.
- The 786 also hold tools that give only a region, a public dataset or a hospital's name, and tools whose summary describes no test on patient data.
- An AI (Claude, by Anthropic) read the summaries. A person checked 20 of the 1,293, and 3 of those were corrected. They then went through a random sample of 100 more, with the place names highlighted, and differed from the table on 38. The AI read those 38 again in the PDFs: the table was wrong on 3, now corrected, right on 29, and 6 name only a region, which we don't count as a country. No person has checked the other 1,173. 31 tools are marked "less sure".

Found a mistake? [Open an issue](https://github.com/djouadi-research/where-was-this-ai-tested/issues) with the FDA number and the page.

## The table

[`data/where-was-this-ai-tested.csv`](data/where-was-this-ai-tested.csv), one line per tool.

| Column | What it holds |
| --- | --- |
| `fda_number`, `cleared`, `device`, `company` | the tool, as the FDA lists it |
| `group` | `none`, `us`, `other`, `africa`, or `nofile` when no public summary was found |
| `test_countries_named` | how many countries are named for the test patients |
| `us_named` | `yes` when the US is one of them |
| `test_places`, `training_places` | two-letter country codes; three letters for a region (`EUR` Europe, `ASI` Asia, `NAM` North America, `SAM` South America, `AFR` Africa, `OUS` outside the US) |
| `unsure`, `note` | the readings to treat with care, and why |
| `quote_and_pdf_page` | the sentence, with its page in the PDF |
| `fda_pdf` | the summary itself |

## Who made it, and how to cite it

Abdelmouaiz Djouadi, medical student, Batna, Algeria. [ORCID 0009-0006-8966-6336](https://orcid.org/0009-0006-8966-6336)

> Djouadi A. Where was this AI tested? Countries named in the FDA summaries of 1,293 radiology AI devices. 2026. https://doi.org/10.5281/zenodo.25581958

The table is free to reuse under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with a credit. The code of the page is under the [MIT licence](LICENSE). Source: [FDA list of AI-enabled medical devices](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-enabled-medical-devices). The X-ray is from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:X-ray_of_normal_hand_by_dorsoplantar_projection.jpg), CC0. This project has no link with the FDA or any maker.
