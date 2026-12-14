# Troubleshooting

This page covers common errors you may encounter when using MaveDB, along with explanations and solutions. If you don't find your issue here, reach out on [MaveDB Zulip](https://mavedb.zulipchat.com/) for help.

## Variant validation errors

Variant validation is the most common source of upload errors. MaveDB validates all variants against the [MAVE-HGVS](https://www.mavedb.org/docs/mavehgvs/index.html) specification and the target sequence(s) defined in your score set. This section covers the most frequently encountered issues.

### Where the errors appear

MaveDB checks your files after you save the score set, so most of these errors appear on the score set page rather than in the form. Refresh the page a few minutes after saving. If processing failed, the page shows "Failed to process score and/or count data:" followed by one of the messages below. A **View errors** link lists any errors specific to individual variant strings.

Saving does not discard a score set whose files failed. To try again, edit the score set, upload the corrected file, and save.

Before uploading, check your files against the [file rules](submitting-data/data-formats.md#file-rules). Several of the errors below come from quoting, delimiters, or column name capitalization rather than from the variants themselves.

### HGVS prefix errors

Every variant in a column must use the same prefix, and the prefix must fit the variant columns your file fills. See [Variant prefixes](submitting-data/data-formats.md#variant-prefixes) for the full table.

??? failure "variant column 'hgvs_nt' has inconsistent variant prefixes"
    All variants in a single column must use the same prefix. Common causes:

    - Mixing prefixes in one column, such as `c.` and `n.` variants in the same `hgvs_nt` column. Pick one prefix and use it for all rows.
    - A space before or after a variant. Remove it.
    - The older `_wt` and `_sy` notations for wild-type and synonymous variants. Replace `_wt` with `c.=` or `n.=` in `hgvs_nt`, and `_wt` or `_sy` with `p.=` in `hgvs_pro`.

??? failure "variant column 'hgvs_nt' has invalid variant prefixes"
    The column contains a variant whose prefix is not allowed in that column. Common causes:

    - Variants in the wrong column, such as `p.` variants in `hgvs_nt` or `c.` variants in `hgvs_pro`.
    - Variants wrapped in double quotes in a file whose column names are not quoted. Remove the quotes. (If the column names are quoted too, as in a file from R's `write.csv()`, you see "duplicate column names are not allowed" instead.)
    - A target label or accession in front of the variant (such as `TP53:p.Met1Val`) when the score set has a single sequence-based target. Remove the label.

??? failure "nucleotide variants must use 'n.' prefix when only nucleotide variants are defined"
    Your file fills `hgvs_nt` but not `hgvs_pro`, and its target is sequence-based. These files must use the `n.` prefix, even for a coding sequence: write `n.38T>C`, not `c.38T>C`.

    This check runs on the score file and the count file separately. If only the count file fails, it is probably missing the `hgvs_pro` column that the score file has.

??? failure "nucleotide variants must use 'c.' prefix when protein variants are present and splicing variants are not present"
    Your file fills both `hgvs_nt` and `hgvs_pro`. The `hgvs_nt` variants must then use the `c.` prefix, not `n.`.

??? failure "nucleotide variants must use valid genomic prefix when splice variants are present"
    When your data includes an `hgvs_splice` column, the `hgvs_nt` column must use genomic (`g.`) notation rather than transcript notation. This is because splice variants already describe the transcript-level effect.

??? failure "splice variants must use 'c.' prefix when protein variants are present"
    When your data fills both `hgvs_splice` and `hgvs_pro`, splice variants must use the coding (`c.`) prefix to establish the coding frame relationship with the protein.

??? failure "splice variants must use 'n.' prefix when protein variants are not present"
    When your data fills `hgvs_splice` but not `hgvs_pro`, splice variants must use the `n.` prefix.

### File and column structure errors

??? failure "Error decoding file"
    The file is not UTF-8 encoded. Save it again as UTF-8; in Excel, choose "CSV UTF-8 (Comma delimited)".

??? failure "score dataframe must have a 'score' column"
    Every score CSV file must contain a column named `score`. This is the primary numeric column MaveDB uses for visualizations and analysis.

    You also see this error when the file is not comma-delimited. A semicolon- or tab-delimited file is read as a single column, so no `score` column is found.

??? failure "counts dataframe must not have a 'score' column"
    Count files should not contain a column named `score`. If you have a count file that includes a score column, either rename it or move it to the score file.

??? failure "failed to find valid HGVS variant column"
    The file has no `hgvs_nt` or `hgvs_pro` column with values in it. Check that the column names are spelled correctly, and that the column is not empty. An `hgvs_splice` column on its own is not enough.

??? failure "duplicate column names are not allowed (this check is case insensitive)"
    Column names must be unique regardless of case. For example, you cannot have both `Score` and `score` in the same file.

    This error also has two causes that have nothing to do with duplicates:

    - **Quoted column names.** A header written as `"hgvs_nt","score"`, which is what R's `write.csv()` produces by default, fails with this message. Write the file with `write.csv(x, "scores.csv", quote = FALSE, row.names = FALSE)`.
    - **Upper-case variant column names.** `HGVS_NT` or `HGVS_PRO` fails with this message. Use `hgvs_nt` and `hgvs_pro`.

??? failure "data column 'Unnamed: 3' contains no data"
    A column with no name and no values, almost always caused by a trailing comma at the end of the header row. The number is the column's position, counting from 0. Open the file in a text editor and remove the trailing comma.

??? failure "column names cannot be empty or whitespace"
    A column name in the header row consists only of spaces. Open the file in a text editor to inspect the header.

??? failure "dataframe does not define any data columns"
    The file has variant columns but nothing else. This usually applies to a count file: it needs at least one column of counts.

### Variant errors

??? failure "encountered N invalid variant strings"
    One or more variants could not be validated. The **View errors** list shows one line per affected variant, in one of the two forms below. Rows are numbered from 0 and the header is not counted, so "row 0" is line 2 of your file.

    **"invalid variant string '…' at row N"** means the variant is not valid MAVE-HGVS. Common causes:

    - One-letter amino acid codes (`p.M1V`). Use three-letter codes (`p.Met1Val`).
    - `*` for a stop codon (`p.Asp2*`). Use `Ter` (`p.Asp2Ter`).
    - Lower-case amino acid codes (`p.met1val`).
    - Malformed insertion, deletion, or substitution syntax.

    Consult the [MAVE-HGVS documentation](https://www.mavedb.org/docs/mavehgvs/index.html) and check the syntax of the flagged variant.

    **"target sequence mismatch for '…' at row N"** means the variant is valid but describes a change that doesn't match the target sequence. Common causes:

    - The target sequence is wrong (e.g., a protein sequence was uploaded when nucleotide was expected, or vice versa).
    - The variants are numbered against the full-length gene or protein, but the target sequence covers only part of it. Positions must count from the first base or residue of the target sequence you uploaded.
    - The reference base in the variant (e.g., the `A` in `c.123A>G`) doesn't match the base at that position in the target sequence.

    Verify that the target sequence you provided matches the sequence your variants are described relative to. For accession-based targets, confirm that the accession and version number are correct.

??? failure "'float' object has no attribute 'split'"
    A variant column is filled on some rows and empty on others. This most often happens with an `hgvs_pro` column that is left empty for some variants in a file that also has `hgvs_nt`. Fill the column on every row, or remove it from the file.

### Data quality errors

??? failure "primary variant column 'hgvs_nt' cannot contain null values"
    The [index column](submitting-data/data-formats.md#index-column) (`hgvs_nt` if your file has it, otherwise `hgvs_pro`) cannot have empty cells. Every row must have a variant in the index column.

??? failure "primary variant column 'hgvs_nt' must contain unique values"
    Each variant can only appear once in the index column. If you have duplicate rows, merge them or remove the duplicates before uploading.

??? failure "data column 'score' contains no data"
    The named column exists but is completely empty. This applies to any column, not only `score`. Populate the column or remove it.

??? failure "data column 'score' has mixed string and numeric types"
    A data column contains a mix of numbers and text. The usual cause is a spreadsheet error value such as `#DIV/0!` or `#VALUE!`, or a stray note typed into a cell. Replace these with an empty cell or `NA`.

    `NA`, `NaN`, empty cells and the other [missing-value markers](submitting-data/data-formats.md#missing-values) do not cause this error and do not need to be removed.

??? failure "data column '…' must contain only numeric data"
    The `score` column, or a column in a count file, contains text. The `score` column and every data column in a count file must be numeric.

??? failure "found N null rows in the data frame"
    Your file contains rows where every column is empty. These typically appear at the end of files exported from spreadsheet software. Open the file in a text editor and remove trailing blank lines.

### Score and count file matching

??? failure "both score and count dataframes must define matching HGVS columns"
    Your score and count CSV files must use the same set of variant identifier columns. If the score file has `hgvs_nt` and `hgvs_pro`, the count file must also have both.

??? failure "both score and count dataframes must define matching variants"
    The variants (rows) in the score and count files must be identical. If a variant appears in one file but not the other, the upload will fail. Ensure both files were generated from the same variant set.

### Multi-target errors

??? failure "variant column 'hgvs_nt' has N unqualified variants"
    When a score set defines multiple targets, each variant must be prefixed with its target label (e.g., `target_name:c.123A>G`). This error means some variants are missing the target prefix.

??? failure "variant column 'hgvs_nt' has invalid accession identifiers; N accession identifiers present in the score file were not added as targets"
    Some variants are prefixed with a label or accession that matches none of the score set's targets. Check the prefixes against the target labels (for sequence-based targets) or accessions (for accession-based targets), including the accession's version number.

??? failure "Target sequence labels cannot be empty when multiple targets are defined"
    Each target must have a unique label when defining more than one target. Add a label to each target sequence.

??? failure "Target sequence labels cannot be duplicated"
    Each target in a multi-target score set must have a different label. Rename duplicates.

## Publishing errors

??? failure "cannot publish score set without variant scores"
    The score set has no processed variants, either because no score file was uploaded or because processing failed. Upload a score file, wait for processing to succeed, and publish again.

## Metadata errors

??? failure "This field is required and cannot be empty"
    Experiments and score sets require a **title**, **short description**, **abstract**, and **methods** section. Make sure all four fields are filled in.

??? failure "Score sets should define at least one target"
    Every score set needs at least one target — either a [sequence-based target](submitting-data/targets.md#sequence-based-targets) or an [accession-based target](submitting-data/targets.md#accession-based-targets).

??? failure "experiment URN is required unless your score set is a meta-analysis"
    Non-meta-analysis score sets must be associated with an experiment. Provide the experiment URN when creating the score set.

??? failure "Multiple primary publication identifiers are not allowed"
    You can only designate one publication as the primary publication for a record. Move additional publications to the secondary publications list.

## Identifier validation errors

??? failure "is not a valid DOI or a valid PubMed, bioRxiv, or medRxiv identifier"
    Publication identifiers must be in one of these formats:

    - **DOI**: e.g., `10.1038/s41586-024-07084-x`
    - **PubMed ID**: e.g., `12345678` (numeric, typically 8 digits)
    - **bioRxiv/medRxiv DOI**: e.g., `10.1101/2024.01.01.123456`

??? failure "is not a valid UniProt accession"
    UniProt accessions follow a specific format (e.g., `P12345` or `A0A0B4J2F0`). Check that you haven't included a version number or extra characters.

??? failure "is not a valid RefSeq accession"
    RefSeq accessions follow the pattern `NM_000001.3` (with version) or `NM_000001` (without). Make sure you're using a transcript accession (`NM_` or `NR_`), not a protein accession (`NP_`) when a transcript is expected.

## Calibration errors

??? failure "Calibrations with functional classifications must provide at least one method source publication"
    When your calibration includes functional classifications, you must provide at least one [method source](reference/score-calibrations.md#calibration-metadata) publication reference.

??? failure "Calibrations with functional classifications must provide at least one threshold source publication"
    When your calibration includes functional classifications, you must provide at least one [threshold source](reference/score-calibrations.md#calibration-metadata) publication reference.

??? failure "Calibrations with ACMG classifications must provide at least one evidence source publication"
    When your calibration includes ACMG/AMP evidence strengths, you must provide at least one [evidence source](reference/score-calibrations.md#calibration-metadata) publication reference.

??? failure "A functional range must specify either a numeric range or a class"
    Each functional classification must be defined by either a numeric score range (threshold-based) or a class name (direct assignment), but not both and not neither.

??? failure "The following classes are not defined in the calibration"
    Your [classes file](reference/score-calibrations.md#functional-classifications) contains class names that don't match any functional classification defined in the calibration. Check spelling and ensure class names match exactly.

??? failure "Some defined classes in the calibration are missing from the classes file"
    Every functional classification defined in the calibration must appear at least once in the classes file. Add any missing classes.

??? failure "The following resources do not exist in the score set"
    The variant identifiers in your calibration classes file don't match variants in the score set. Verify that you're using the correct variant URNs, `hgvs_nt`, or `hgvs_pro` values from the published score set.

## Column metadata errors

??? failure "column metadata key '…' does not match any dataframe column names"
    The metadata JSON file references a column name that doesn't exist in the corresponding CSV file. Ensure the keys in your metadata file match your CSV column names exactly (case-sensitive).

??? failure "Score column metadata key does not exist in score_columns list"
    A key in the score column metadata doesn't match any column in the score CSV. Ensure the keys in your metadata file match your CSV column names exactly (case-sensitive).

??? failure "standard column cannot have metadata defined"
    You cannot add custom metadata to standard columns (`hgvs_nt`, `hgvs_splice`, `hgvs_pro`, `score`, `guide_sequence`). Remove these keys from your metadata JSON file.

??? failure "Counts column metadata provided without counts dataframe"
    You uploaded a counts metadata file but no counts CSV. Either upload the counts file or remove the counts metadata.

## Still stuck?

If your issue isn't covered here:

- **[MaveDB Zulip](https://mavedb.zulipchat.com/)** -- Ask questions and get help from the MaveDB team and community.
- **[GitHub Issues](https://github.com/VariantEffect/mavedb-api/issues)** -- Report bugs or unexpected behavior.
- **[API Documentation](https://api.mavedb.org/docs)** -- Check the interactive API docs for endpoint-specific validation requirements.
