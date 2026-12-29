# De-identification checklist (practice)

A learning checklist inspired by common de-identification practice (for example the DPDP Act 2023 in India and the HIPAA Safe Harbor list). It is not legal advice.

## Direct identifiers

- [ ] No names, phone numbers, e-mail addresses, ID numbers or addresses anywhere, including free text.
- [ ] patient_key cannot be reversed by the analytics team.

## Quasi-identifiers

- [ ] Home pincode removed or generalised to district.
- [ ] Ages 90 and over grouped as "90+".
- [ ] Rare combinations (for example one patient of a given sex and age in a district) checked.

## Clinical values

- [ ] Unit conversions are documented and reversible.
- [ ] No missing clinical value was filled with a guess.
- [ ] Impossible values are blank and logged.

## Sharing

- [ ] Only the columns needed for the question are shared.
- [ ] The justification explains who could still re-link records.
