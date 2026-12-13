---
license: cc-by-4.0
pretty_name: Data Room Security Register
language:
- en
tags:
- virtual data room
- security
- SOC 2
- ISO 27001
- encryption
- vendor due diligence
configs:
- config_name: register
  data_files: data/register.csv
- config_name: certifications
  data_files: data/certifications.csv
- config_name: endpoints
  data_files: data/endpoints.csv
- config_name: file-sharing
  data_files: data/file-sharing.csv
- config_name: situations
  data_files: data/situations.csv
---

# Data Room Security Register dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25144025.svg)](https://doi.org/10.5281/zenodo.25144025)

Archived on Zenodo: https://doi.org/10.5281/zenodo.25144025 (all versions: https://doi.org/10.5281/zenodo.25144024).

What data room vendors say on their own websites about certifications, encryption, key control, hosting, access controls, AI and vulnerability reporting, quoted word for word with the page and the read date, plus the TLS and HSTS settings their public endpoints accept.

Source site: https://dataroomsecurityregister.com/ (the method, the reading rules and the update log are published there). Version 2026.12.1.

## Files

- `data/register.csv`: One row per vendor and field: status, verbatim quote, source URL and read date. 1,769 rows. Columns: vendor, field, status, quote, source_url, plan_note, read_on.
- `data/certifications.csv`: One row per vendor and named certification or attestation, with the exact wording and subject. 511 rows. Columns: vendor, standard, standard_group, wording, subject, quote, source_url, read_on.
- `data/endpoints.csv`: One row per public host: TLS versions accepted, HSTS, HTTP to HTTPS redirect and security.txt, with check date. 141 rows. Columns: vendor, host, role, tls_1_0, tls_1_1, tls_1_2, tls_1_3, hsts, http_redirects_to_https, security_txt, checked_on.
- `data/file-sharing.csv`: The same fields for general file sharing platforms, kept as a separate group. 158 rows. Columns: platform, field, standard, wording, subject, status, quote, source_url, plan_note, read_on.
- `data/situations.csv`: One row per buying situation, condition and vendor: whether the vendor's own pages meet the condition, with the quote, the URL and the read date. 1,938 rows. Columns: situation, situation_heading, condition, vendor, meets, quote, source_url, read_on.
- `data/register.json`: The same records as JSON, one object per vendor with its statements, standards named and endpoint checks.

## How it was collected

Every vendor statement is a verbatim quote from a page the vendor published, stored with the address and the date it was read, and checked against the saved page text by a script before release. A blank or "not stated" entry means the pages read did not say it; it is not a finding that the product lacks it. Vendors are in alphabetical order. Nothing in the data is a score, a ranking or a recommendation. The endpoint table records what each public host accepted when it was checked; it is a configuration reading, not a security assessment.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). Please credit Data Room Security Register and link to https://dataroomsecurityregister.com/.

## Citation

Data Room Security Register (2026). Data Room Security Register dataset, version 2026.12.1. https://dataroomsecurityregister.com/
