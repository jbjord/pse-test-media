# Standards Registry

The standards registry defines evaluation profiles used by the
pse-test-media corpus.

A profile represents a set of analysis expectations used by one or
more standards. Profiles are intended to capture distinctions that
affect corpus outcomes rather than every historical revision of a
standard.

Examples:
- wcag20: WCAG legacy red-flash interpretation.
- wcag22: WCAG ISO-harmonized red-flash interpretation.
- bt1702-2: ITU-R BT.1702 SDR and HDR flashing guidance.

See [registry.json](./registry.json)

## Scope

The registry describes only provisions represented by corpus tests.

A standard may contain additional requirements that are not currently
represented by patterns in pse-test-media. These may be documented using
`notes` or `omitted_finding_types`.


## Common Fields

| Field | Description |
|---------|---------|
| id | Unique profile identifier |
| family | Standards family |
| references | Source documents |
| supported_finding_types | Findings recognized by the profile |
| supported_content_profiles | SDR, HDR, etc. |
| thresholds | Technical requirements used by the profile |

## Source Authorities

### normative

Requirement explicitly defined by the source.

### informative

Notes, informative annexes, or explanatory material.

### interpreted

Corpus-defined interpretation used when a standard does not fully
specify an implementation.

## Threshold Types

### flash_count

Maximum flashes permitted within a one-second period.

### flash_area

Maximum flashing area.

### luminance_flash_sdr

SDR luminance flashing requirements.

### luminance_flash_hdr

HDR luminance flashing requirements.

### red_flash

Red flashing requirements.

Red flash criteria may contain multiple components, such as
`saturated_red` and `state_difference`, each with independent
provenance.
