# A Literature Review of OR/MS Methods Applied to Orthopaedic Care Settings and Treatments

[![Python](https://img.shields.io/badge/Python-3.9.7-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Publication](https://img.shields.io/badge/Publication-Health_Systems-287D48)](https://doi.org/10.1080/20476965.2023.2264348)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.7995520.svg)](https://doi.org/10.5281/zenodo.7995520)

## Overview

This is a repository of all the data and analysis code to reproduce all the 
plots and analysis for the paper ['Fractured systems: a literature review of 
OR/MS methods applied to orthopaedic care settings and treatments.'](https://doi.org/10.1080/20476965.2023.2264348) [1].

Published in *Health Systems* (2024), the review provides a
structured investigation of the existing literature through
the development and application of a taxonomy for classifying
OR/MS research in orthopaedic care settings and treatments.

The accompanying analysis explores patterns and trends across
492 publications, providing insights into the clinical
applications, analytical methodologies and research priorities
within the field.

This repository is structured as follows:

```
orthopaedics-literature-review/
	|--README.md	
	|--requirements.txt
	|--LiteratureTaxonomy.csv
	|--Analysis.ipynb
	|--plots/
		|--YearPublished.pdf
		|--JCRCategory.pdf
		...
```

To reproduce all plots in the paper, we used Python 3.9.7, install all the 
requirements in `requirements.txt`,open `Analysis.ipynb` and run every cell in 
order.

The file 'LiteratureTaxonomy.csv' contains information on the 492 papers 
analysed in the paper.

## Installing Dependencies

The model is written in Python 3.9.7, with the requirements in requirements.txt.

To create a virtual environment:

    $ python -m venv env

To start using the new virtual environment:

    $ source env/bin/activate

To install the dependencies:

    $ python -m pip install -r requirements.txt

## Dataset

The dataset, [`Literature_Taxonomy.csv`](Literature_Taxonomy.csv),
contains the taxonomic classification of 492 publications
identified through a structured literature search.

The taxonomy considers three broad dimensions:

| Dimension | Description |
| --- | --- |
| General context | Publication characteristics and wider research context |
| Medical context | Clinical specialties, conditions and stages of care |
| Methodological context | OR/MS methodologies and their applications |

The dataset is provided to support transparency,
reproducibility and further research.

## Analysis and Visualisation

The analysis is implemented in Python using a Jupyter Notebook,
providing a computational workflow for analysing the literature
taxonomy and generating the figures presented in the publication.

All original figures are available in the [`plots/`](plots/)
directory.

## Reproducibility and Archiving

The original data, analytical code and supporting artefacts
accompanying the published literature review are archived
on Zenodo:

[Data and analysis for orthopaedics literature review
(Version 1)](https://doi.org/10.5281/zenodo.7995520)

## Citation

If you use the dataset or analysis provided in this repository,
please cite the accompanying research publication and archived
research materials.

### Research Publication

Howells, M., Harper, P., Palmer, G., & Gartner, D. (2024).
Fractured systems: a literature review of OR/MS methods
applied to orthopaedic care settings and treatments.
*Health Systems*, 13(3), 151–176.

### Dataset and Analysis

> Matthew Howells, Paul Harper, Geraint Palmer, & Daniel Gartner. (2023). Data 
and analysis for orthopaedics literature review. (Version 1) [Data set]. Zenodo. 
https://doi.org/10.5281/zenodo.7995520

```bibtex
@dataset{matthew_howells_2023_7995520,
  author       = {Matthew Howells and
                  Paul Harper and
                  Geraint Palmer and
                  Daniel Gartner},
  title        = {Data and analysis for orthopaedics literature
                   review.
                  },
  month        = feb,
  year         = 2023,
  publisher    = {Zenodo},
  version      = 1,
  doi          = {10.5281/zenodo.7995520},
  url          = {https://doi.org/10.5281/zenodo.7995520},
}
```

## Author ORCID

- Matthew Howells: [0000-0002-3931-7027](https://orcid.org/0000-0002-3931-7027)
- Paul Harper: [0000-0001-7894-4907](https://orcid.org/0000-0001-7894-4907)
- Geraint Palmer: [0000-0001-7865-6964](https://orcid.org/0000-0001-7865-6964)
- Daniel Gartner: [0000-0003-4361-8559](https://orcid.org/0000-0003-4361-8559)

## Funding 

This code is funded by an Engineering and Physical Sciences 
Research Council (EPSRC) Enhanced CASE PhD Studentship with 
Cardiff and Vale University Health Board as the project partner 
(Project reference: 2601327, in relation to EP/T517951/1).

## Licence

The original research materials archived on
[Zenodo](https://doi.org/10.5281/zenodo.7995520)
are available under the
[Creative Commons Attribution 4.0 International (CC BY 4.0)
licence](https://creativecommons.org/licenses/by/4.0/).

## References

<a id="1">[1]</a> 
Howells, M., Harper, P., Palmer, G., & Gartner, D. (2024).
Fractured systems: a literature review of OR/MS methods applied to orthopaedic 
care settings and treatments. 
Health Systems, 13(3), 151-176.
