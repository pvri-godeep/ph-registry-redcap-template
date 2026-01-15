# ph-registry-redcap-template
Template for a Pulmonary Hypertension Patient Registry in REDCap 


# License

The material in this repository are provided under the terms
of the Creative Commons Attribution (CC-BY) license. This 
means you are free to to use the materials for any purpose
as long as you credit the original authors/work.
For more information see https://creativecommons.org/licenses/by/4.0/


# Changelog

## Changes v2.0.1


- Fixed a typo in <CodeListItem>: "modetare" → "moderate" in the relevant code list.

## Changes v2.0.0


- Non-PH specific medication extended and moved to separate form "Other medication"
- New form for invasive therapies
- Additional parameters/fields in RHC, echo
- Medication substances, genetica analysis gene list sorted alphabetically
- Abbreviate code values for medication route of administration. subcutaneous -> sc, inhalation -> inh.


## Changes v1.1.0 to v1.1.2

- New field for V/Q scan performed (y/n) in section imaging
- PH diagnosis now allows "No PH" to be selected for patients without pulmonary hypertension.

## Changes v1.0.0 to v1.1.0

- Calculated fields added for diagnosis decade and birth decade
- Calculated fields added for relative number of months since diagnosis for all date fields (except comorbidity onset)
- Anticoagulation date fields renamed to oth_drug_.. for future compatibililty for other drugs.  oth_drug_stop instead of oth_drug_end.
- Imaging date field renamed from `imag_date` to `img_date`
- 6MWT distance internal unit codes simplified

## Changes v0.11 to v1.0.0

- Medication: Fixed spelling in medication code
- Improvements in layout and label descriptions

## Changes v0.10 v0.11
- Vasoractivity test added to diagnosis form
- Some PH specific medication names corrected ..dipin -> ..dipine
- Visit reason field renamed to 'fu_reason'. 'not available' option removed (leave empty if not available)
- Field ID changed for RHC CO measurement method to rhc_comethod

## Changes v0.9 to v0.10

- Fixed branching logic error preventing date of death and cause of death to be documented
- Fixed branching logic error preventing family tree availability to be documented
- Fixed indication of family history switched codelist for PH history/no history
- Diagnosis form now contains schistosomiasis form/questions
- Added option "lost to follow up" for survival status
- QoL emPHasis10 now calculates total score, also displayed in record home page
- Biomaterial types of specimen now displayed on record home page next to date 

## Changes v0.8 to v0.9

- Fixed spelling errors
- Cause of deaths labels and itemids fixed
- Medication: now able to explicitely document "no medication".
- CPET: improved ordering, labels and itemids.
- Fixed links in descriptions between schisto form and diagnosis form

