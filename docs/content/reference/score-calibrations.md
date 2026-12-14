# Score calibrations

Score calibrations in MaveDB provide a way to give additional context to variant effect scores by mapping them to known reference points. A score calibration is associated with a [score set](../getting-started/key-concepts.md) and consists of four parts: a baseline score, a set of classifications, a set of evidence strengths, and calibration metadata.

You can add a calibration to a score set from multiple places in the MaveDB interface: from the score set page, from the dedicated calibrations page, or during score set creation in the upload form. Calibrations can also be created and managed via the [API](../programmatic-access/api-quickstart.md).

<figure markdown="span">
  ![Score calibration section on a MaveDB score set page](../images/score_calibration.png)
  <figcaption>The calibration section on a score set page, showing the baseline score, functional classifications, evidence strengths, and calibration metadata.</figcaption>
</figure>

## Baseline score

The baseline score represents the expected score for a variant that has no effect on the phenotype being measured. This score serves as a reference point for interpreting other variant effect scores in the dataset. The baseline score is typically derived from known neutral variants or from the distribution of scores in the dataset, and may also be described as the **wild-type** or **reference** score.

The baseline score should be provided as a numeric value along with a description of how it was determined. For example, if the baseline score is derived from the average score of known synonymous variants, this should be noted in the description. MaveDB uses the baseline score in the [heatmap](../finding-data/visualizations.md#heatmap) to set the color scale, and it is displayed along with the calibration information in the score set details.

!!! tip "Relationship between baseline score and functional classifications"
    The baseline score may not fall inside a score range classified as `Abnormal` or `Not specified`. It may fall inside a `Normal` range or outside every range. A baseline score inside a non-normal range would mislead users about the expected score for neutral variants, so MaveDB rejects it.

## Functional classifications

Functional classifications provide a way to categorize variants based on their effect scores. MaveDB supports a controlled vocabulary for functional classifications, which includes the following terms:

- **Normal**: Indicates that the variant has no significant effect on the phenotype.
- **Abnormal**: Indicates that the variant has a significant effect on the phenotype.
- **Not specified**: Indicates that the effect of the variant is unknown or has not been determined.

There are two ways to assign functional classifications to variants in MaveDB:

1. **Threshold-based classification**: Users can define score thresholds that determine the functional classification of variants. For example, variants with scores above a certain threshold may be classified as `Normal`, while those below the threshold are classified as `Abnormal`.
2. **Direct assignment**: Users can directly assign functional classifications to individual variants by uploading a CSV file. The file must contain a `class_name` column with classification labels matching those defined in the calibration, and at least one variant identifier column to link each classification to a variant in the score set. The supported identifier columns are:

    - `variant_urn` — the MaveDB variant URN (preferred when available)
    - `hgvs_nt` — the nucleotide-level HGVS notation
    - `hgvs_pro` — the protein-level HGVS notation

    If multiple identifier columns are present, `variant_urn` takes priority, followed by `hgvs_nt`, then `hgvs_pro`. Every variant identifier in the file must correspond to an existing variant in the score set, and every class defined in the calibration must appear at least once in the file.

## Evidence strengths

Evidence strengths indicate the level of evidence that may be used for variant interpretation. MaveDB supports a controlled vocabulary for evidence strengths, which includes the following terms based on ACMG/AMP guidelines:

- **Very Strong**
- **Strong**
- **Moderate+**
- **Moderate**
- **Supporting**

You may assign a particular evidence strength to each functional classification. Note that for `Abnormal` classifications, you must provide a pathogenic evidence strength, while for `Normal` classifications, you must provide a benign evidence strength. For `Not specified` classifications, evidence strengths may not be submitted.

You may also include odds of pathogenicity (`OddsPath`) values for each classification. These values provide a quantitative measure of the strength of evidence associated with each classification and may be used in variant interpretation. For more information on how OddsPath values relate to evidence strengths and recommendations for their application, see the guidelines provided by [Brnich et al., 2019](https://doi.org/10.1186/s13073-019-0690-2).

If you give a classification both an OddsPath value and an evidence strength, the two must agree, or the calibration is not saved. MaveDB uses these thresholds:

| OddsPath | Evidence strength it must be paired with |
|---|---|
| Greater than 350 | Pathogenic, Very Strong |
| Greater than 18.6, up to 350 | Pathogenic, Strong |
| Greater than 4.3, up to 18.6 | Pathogenic, Moderate |
| Greater than 2.1, up to 4.3 | Pathogenic, Supporting |
| 0.48 to 2.1 | None (leave the evidence strength empty) |
| 0.23 to less than 0.48 | Benign, Supporting |
| 0.053 to less than 0.23 | Benign, Moderate |
| Less than 0.053 | Benign, Strong |

No OddsPath value corresponds to Moderate+, so leave the OddsPath empty for a classification with that strength.

## Calibration metadata

Calibration metadata provides additional context about the score calibration, including information about how the calibration was performed and any relevant references or notes. This metadata may include:

- A title for the calibration
- A description of the methods used to determine the baseline score and functional classifications.
- Any additional notes or comments that may be useful for users interpreting the calibration, especially with regard to the baseline score and functional classifications.
- Whether the calibration should be marked as **research use only**, indicating that it is not intended for clinical or diagnostic purposes.
- The **disease or disorder** the calibration's evidence applies to, as a [MONDO](https://www.ebi.ac.uk/ols4/ontologies/mondo) term. Every calibration starts with the generic "disease or disorder" term; choose a more specific one if the calibration applies to a particular condition.

In addition, users may provide three types of publication references (e.g., a DOI, PubMed ID, or bioRxiv/medRxiv ID) to support the calibration:

- **Method sources**: The publication describing the calibration method — i.e., the overall approach used to derive functional classifications and evidence strengths from raw scores. Required when functional classifications are provided; a calibration with only a baseline score does not need one.
- **Threshold sources**: The publication describing how score thresholds or classification boundaries were determined. Required when functional classifications are provided.
- **Evidence sources**: The publication describing how ACMG/AMP evidence strengths were assigned to the functional classifications. Required when evidence strengths are provided.

## Calibration controls

Calibration controls are the variants of known clinical significance used to derive a calibration. Each control is a variant in the calibration's score set, labeled `pathogenic` or `benign`. Controls show how well a calibration's ranges separate variants whose clinical significance is already known.

### Adding controls

To add controls, edit an existing calibration and upload a controls CSV file with two columns:

- One of `variant_urn`, `hgvs_nt`, or `hgvs_pro`: the URN or HGVS notation of a variant in the score set. Use `variant_urn` when an HGVS string matches more than one variant.
- `clinical_status`: `pathogenic` or `benign` (case-insensitive).

Uploading a new file replaces all of a calibration's existing controls. Controls can only be added when editing an existing calibration, not while creating a score set, because they refer to the score set's variants and those don't exist until its scores have been processed.

Controls are visible to everyone who can see the calibration. Once the calibration is [published](#calibration-privacy), its controls are public.

### Reading controls

Wherever a calibration's table appears (on the score set page, the calibrations page, and the variant page), a calibration with controls adds two rows under its ranges, **Pathogenic controls** and **Benign controls**. Each cell counts the controls the calibration places in that range, by score or, for a class-based calibration, by class:

- **Green** counts agree with the range: pathogenic controls in an abnormal range, or benign controls in a normal range.
- **Orange** counts contradict it: pathogenic controls in a normal range, or benign controls in an abnormal range.
- **Gray** counts fall in a range that is neither abnormal nor normal, such as an indeterminate one.

A summary line below the table totals the controls and how many are **concordant** (green) or **discordant** (orange), plus any that fall in an unclassified range or in no range at all.

### Protected health information

Control data must not contain protected health information (PHI). When you add controls, you must confirm that they contain no PHI, and MaveDB only stores controls while that confirmation is in place:

- A calibration with controls can't be saved without the confirmation.
- Uploading a replacement controls file requires you to confirm again, for the new set.
- **Unchecking the confirmation removes the calibration's controls.** The editor asks before doing this, and the controls are deleted when you save the calibration. Until then, you can undo the removal.

!!! warning
    Removed controls can't be recovered. To restore them after saving, upload the controls file again.

A published calibration can't be edited, so its controls can't be removed this way. If you find PHI in a published calibration's controls, contact the MaveDB team. A maintainer can remove the controls without changing anything else about the calibration, including a calibration that a [newer version](#calibration-versions) has replaced.

If you upload new scores for a score set, MaveDB carries each calibration's controls over to the matching new variants. A control whose variant is missing from the new upload is dropped. You don't need to confirm again: the remaining controls are ones you already confirmed, and removing controls can't add PHI.

!!! info "Calibration controls are not clinical controls"
    Calibration controls are supplied by the calibration's author. They are separate from the ClinVar [clinical controls](../finding-data/visualizations.md) that MaveDB shows in the score set histogram.

## Calibration privacy

New score calibrations are private. A private calibration is visible to the user who uploaded it and, for an [investigator calibration](#investigator-and-community-calibrations), to the score set's contributors (see [Permission differences](#permission-differences)). Once published, a calibration is visible to all MaveDB users and may be used in visualizations and interpretations of the associated score set.

!!! note
    Unlike experiments and experiment sets, calibrations are **not** automatically published when their associated score set is published. Each calibration must be published separately.

!!! warning
    Once a calibration has been published, it cannot be made private again, deleted, nor edited. Please ensure that you are comfortable with making the calibration public before publishing it. To correct a published calibration, create a [new version](#calibration-versions) of it.

## Calibration versions

A published calibration can't be edited. To correct or update one, create a new version of it. The new version replaces the published calibration, and MaveDB keeps both, linked to each other, so the calibration's history stays visible.

To create a new version, open the score set's **Calibrations** page, open the calibration's actions menu, and choose **Create new version**. The editor opens with the calibration's details copied in, including the variants assigned to each class of a class-based calibration. If the calibration has [controls](#calibration-controls), they're copied too, and you must confirm again that they contain no [protected health information](#protected-health-information) before you can save.

The new version starts as a private draft in the same score set. Until you publish it, nothing changes: the published calibration remains the current one. When you publish the new version:

- It becomes the current version. The calibration it replaces is labelled **Superseded** and links to it.
- The superseded version stays visible, but MaveDB no longer uses it by default in [visualizations](../finding-data/visualizations.md), variant interpretations or annotations, and it can't be made the [primary calibration](#primary-calibrations).
- CSV downloads still offer the superseded version, labelled **Superseded** and unchecked by default. Its columns include `superseded`, which is `True`, so you can tell it from the current version when both have the same title.
- If the superseded version was the primary calibration, the new version becomes primary in its place. A research use only version can't replace a primary calibration.

A calibration can have only one new version at a time. While a draft new version exists, **Create new version** is unavailable: continue that draft, or ask its creator or a MaveDB admin to delete it. If you can't see the draft that's blocking you, MaveDB tells you so when you try to save the new version, and a MaveDB admin can remove it.

A superseded version can't be edited or deleted, even by MaveDB maintainers, because annotations and other records refer to calibrations by URN. The one exception is removing its controls if they turn out to contain PHI (see [Protected health information](#protected-health-information)).

## Research use only calibrations

Calibrations may be marked as **research use only** (RUO), indicating that they are not intended for clinical or diagnostic purposes. This designation is appropriate for calibrations that use experimental or exploratory methods, have not been independently validated, or are based on limited clinical control data.

Research use only calibrations:

- Are displayed with a prominent RUO label to distinguish them from calibrations intended for clinical interpretation.
- May not be designated as [primary calibrations](#primary-calibrations).
- Are still visible to all users when published, but the RUO label signals that they should not be used as the sole basis for clinical variant classification.

## Primary calibrations

A primary calibration is the main score calibration associated with a score set. Each score set in MaveDB may have at most one primary calibration. The primary calibration is used by default when displaying the score set in [visualizations](../finding-data/visualizations.md) and when interpreting variant effect scores.

After uploading a score calibration to MaveDB, you may choose to designate it as the primary calibration for the associated score set. If a score set already has a primary calibration, you must demote the existing primary calibration before designating a new one. A calibration must be publicly visible to be marked as the primary calibration, and research use only calibrations may not be designated as primary calibrations. Publishing a [new version](#calibration-versions) of the primary calibration makes the new version primary.

!!! note
    MaveDB maintainers may review primary calibrations to ensure that they meet quality standards and are appropriate for use in visualizations and interpretations, and retain the right to remove primary calibration status from any calibration that does not meet these standards.

## Investigator and community calibrations

Any authenticated MaveDB user may upload a score calibration to any published score set. MaveDB distinguishes between two types of calibration providers:

- **Investigator calibrations** are uploaded by the score set owner or a user marked as a [contributor](../submitting-data/metadata-guide.md#contributors) on the score set. When there is no primary calibration, investigator calibrations are given priority in the default display order.
- **Community calibrations** are uploaded by any other authenticated user. Community calibrations provide a way for external researchers to contribute independent interpretations of a dataset.

### Permission differences

Investigator and community calibrations share most behaviors — both can be published, and published calibrations of either type are visible to all users and cannot be edited or deleted. The key differences apply while a calibration is still private:

| Action | Investigator calibration | Community calibration |
| --- | --- | --- |
| **View** (private) | Visible to all score set contributors | Visible only to the calibration owner |
| **Edit** (private) | Editable by all score set contributors | Editable only by the calibration owner |
| **Delete** (private) | Only the calibration owner | Only the calibration owner |
| **Publish** | Only the calibration owner | Only the calibration owner |
| **Create new version** (published) | Score set contributors and calibration owner | Only the calibration owner |
| **Change rank** (promote/demote primary) | Score set contributors and calibration owner | Score set contributors only — the community calibration owner cannot change rank |

The rank restriction means that community calibration providers cannot promote their own calibration to primary status. Instead, the score set team decides whether to elevate a community calibration. For the same reason, if the score set team has made a community calibration primary, its owner can create a new version but can't publish it: publishing would move primary status to it. The owner can ask the score set team to demote the current version first.

## See also

- [Visualizations](../finding-data/visualizations.md) -- How calibrations influence the histogram and heatmap displays.
- [Downloading Data](../finding-data/downloading.md#annotated-variants-va-spec) -- How calibration data is included in VA-Spec annotated variant downloads.
- [Submitting a Dataset](../submitting-data/submitting-a-dataset.md) -- Step-by-step instructions for creating score sets, including adding calibrations.
- [External Integrations](../finding-data/external-integrations.md) -- How MaveDB connects with ClinVar, ClinGen, and other resources that use calibration-informed classifications.
- [Accession Numbers](accession-numbers.md#urns-for-other-resources) -- How calibration URNs are structured in MaveDB.
