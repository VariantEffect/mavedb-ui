# Metadata Guide

MaveDB [experiment and score set](../getting-started/key-concepts.md) records include required and optional metadata fields to describe the data being deposited. This page describes these metadata fields in detail, along with formatting guidelines. For which fields are required, see [What to have ready](submitting-a-dataset.md#what-to-have-ready).

## Shared metadata fields

The following metadata fields are shared between experiments and score sets.

### Free text metadata

Experiments and score sets both have descriptive free text fields: **title**, **short description**, **abstract**, and **methods**.

!!! note
    These four fields are required when uploading an experiment or score set.

While the title and short description are plain text, the abstract and methods support [Markdown](https://daringfireball.net/projects/markdown/) formatting with embedded equations using [MathML](https://www.w3.org/Math/).

**Title**
:   The title of the experiment or score set, to be displayed at the top of the record page.

**Short description**
:   The short description is displayed in the search results table. It should summarize the entry at a high level in one or two sentences.

**Abstract**
:   The abstract should describe the motivation and approach for the dataset. The entry describes the MAVE data rather than a full study, so the abstract should not be copied from the related publication. Instead, focus on what the MAVE data covers — the target, the assay, and the scope of variants — and use your judgement when deciding what additional details are most relevant.

    !!! note
        It is common that experiments and score sets share the same abstract text if they are from the same study.

**Methods**
:   The methods section should describe the approach in a condensed form, suitable for a specialist audience of MAVE researchers. The recommended content for the methods section differs between experiments and score sets, as described below.

    For an **experiment**, the methods section should include:

    - Variant library construction methods
    - Description of the functional assay, including model system and selection type
    - Sequencing strategy and sequencing technology
    - Structure of biological or technical replicates (if applicable)

    For a **score set**, the methods section should include:

    - Sequence read filtering approach
    - Description of the statistical model for converting counts to scores, including normalization
    - Description of additional data columns included in the score or count tables, including column naming conventions
    - Details of how replicates were combined (if applicable)

    For a **meta-analysis score set**, the methods section should include:

    - Description of the statistical model for converting the linked scores or counts into the scores presented
    - Description of additional data columns included in the score or count tables, including column naming conventions

### Digital Object Identifiers (DOIs)

You may include a list of [DOIs](https://www.doi.org/) for any digital resources associated with the experiment or score set. You might use this field to link to datasets stored in other repositories, code repositories containing analysis pipelines, etc.

!!! warning
    DOIs for publications should not be provided here; instead, they should be included in the [publication details](#publication-details) section.

### Publication details

Publications can be included by entering their [PubMed ID](https://pubmed.ncbi.nlm.nih.gov/), [bioRxiv ID](https://www.biorxiv.org/), [medRxiv ID](https://www.medrxiv.org/), or [DOI](https://www.doi.org/) and they will appear as formatted references.

You will also have the option to indicate a primary publication for the experiment or score set. This publication will be more prominently displayed and should describe the research contribution to which this experiment or score set is most closely related.

!!! note
    When creating a score set through the web interface, the abstract, contributors, DOIs, and publications from the parent experiment are automatically populated in the score set form. Change or remove any that are not relevant to the specific score set. Later changes to the experiment are not copied to the score set, and the API does not auto-populate anything from the experiment.

### Contributors

When a record in MaveDB is created and assigned a [temporary accession number](../reference/accession-numbers.md#temporary-accession-numbers), it is only accessible to the **owner** (the user who created the record).

The owner can add additional users to the record by editing the record and specifying that user's [ORCID iD](https://orcid.org/) in the Contributors field. The contributor does not need a MaveDB account yet: any valid ORCID iD can be added, and the contributor gains access the first time they sign in to MaveDB with it.

!!! warning
    Contributors added to a record that already exists are not added to its associated records. You will need to add them separately in each record form.

    For instance, contributors added to an experiment will not be added to the score sets it already has, nor will contributors added to a score set be added to the associated experiment. The one exception is the new score set form, which starts with the experiment's contributors filled in.

Contributors can view, edit, and upload data to a record, but only the owner can publish or delete it. See [Permissions](../reference/permissions.md) for the full rules.

### Optional structured metadata

Datasets also support the inclusion of optional [JSON](https://www.json.org/)-formatted metadata. This field is intended for machine-readable information that doesn't fit into other metadata fields — for example, experimental parameters like drug concentrations or selection timepoints, mappings between data column names and experimental conditions, or quality control thresholds used during analysis.

If optional metadata is included, the uploader should describe it in the record's methods.

## Experiment-specific metadata

In addition to the shared metadata fields described above, experiments also support the following specific metadata fields.

### Raw data accessions

Experimenters are encouraged to deposit their raw sequence data in a public repository and link it to the relevant experiment record(s).

MaveDB currently supports accession numbers for:

- [ArrayExpress](https://www.ebi.ac.uk/arrayexpress/)
- [BioProject](https://www.ncbi.nlm.nih.gov/bioproject/)
- [Gene Expression Omnibus](https://www.ncbi.nlm.nih.gov/geo/)
- [Sequence Read Archive](https://www.ncbi.nlm.nih.gov/sra)

Raw data that is stored elsewhere may be included via the DOI field.

### Keywords

Experiments may be tagged with optional, controlled keywords from the [controlled vocabulary](../reference/controlled-vocabulary.md).

These keywords improve searchability of the records within MaveDB and facilitate the generation of [assay facts](../reference/assay-facts.md) summaries.

!!! note
    While keywords are optional, we strongly encourage you to include them when uploading an experiment.

    In a future release, providing a minimal set of controlled keywords may become a requirement for uploading new records.

## Score set-specific metadata

In addition to the shared metadata fields described above, score sets also support the following specific metadata fields.

### Licenses

When uploading score set information to the database, the user can choose one of three licenses:

- [CC0 (Public domain)](https://creativecommons.org/publicdomain/zero/1.0/)
- [CC BY 4.0 (Attribution)](https://creativecommons.org/licenses/by/4.0/)
- [CC BY-SA 4.0 (Attribution-ShareAlike)](https://creativecommons.org/licenses/by-sa/4.0/)

!!! note
    Only datasets licensed under CC0 will be included as part of the [bulk download archive](../finding-data/downloading.md#bulk-downloads-via-zenodo).

By default, new score sets will have the CC0 license. The license can be changed after publication, but previously downloaded copies of the dataset will retain the license they were downloaded under. The license is shown on the score set page and returned by the [API](../programmatic-access/api-quickstart.md). It is not written into [downloaded CSV files](../finding-data/downloading.md).

Users also have the option of adding a free-text data usage policy to a score set, such as terms that dictate use of pre-publication data. For example, data producers may wish to assert their right to publish the results of certain analyses first. The data usage policy is shown on the score set page and returned by the API. It is not written into downloaded data files, so people who receive a file from someone else will not see it.

## See also

- [Submitting a Dataset](submitting-a-dataset.md) -- What to have ready and how to fill in each form.
- [Targets](targets.md) -- Choosing and describing score set targets.
- [Data Formats](data-formats.md) -- Formatting requirements for score and count CSV files.
- [Score Calibrations](../reference/score-calibrations.md) -- Adding calibrations to a score set.
- [Publishing](publishing.md) -- How to make your records publicly accessible and manage licensing.
