# Update log

A short record of each evidence review: what changed, and what was checked and left alone. Newest first.

## v1.31.0, December 17, 2026

Literature checked through mid-December 2026 (PubMed, journal and society sites). Built on top of v1.30.0 and does not change any 2026 class label.

### Added

| Section | Change | Source |
|---|---|---|
| ICA/M1 thrombectomy | Note on mild deficits (NIHSS <6) and the 24–72 h window, marked post-guideline, no class | MILD-MT, NEJM 2026;395:2015; LATE-MT, NEJM 2026;395:2004 |
| Intra-arterial adjuncts | Two negative tenecteplase trials; summary now says the posterior-circulation evidence leans against IA lysis after basilar EVT | INSIST-IT and BRETIS-TNK2, Nat Commun 2026 |
| ICH hemostatic drugs | Note on the tranexamic acid IPD meta-analysis under the 2b row | JNNP 2026;97:797, doi:10.1136/jnnp-2025-338291 |
| ICH, after the acute phase | Note with PRESTIGE-AF and ENRICH-AF figures under the AF table | Lancet 2025;405:927; ESC Congress August 2026 (not yet in a journal) |
| Anticoagulation reversal | Source line now cites the NCS/SCCM focused update, which also favors 4F-PCC over andexanet | Neurocrit Care 2026;45:887–911 |
| Anticoagulation reversal | Andexanet wording corrected in the picker and the reversal note: the manufacturer withdrew it for commercial reasons, and the FDA separately judged its risks to outweigh its benefits. ANNEXA-I's thrombotic signal is now stated as a separate fact, not as the cause | FDA safety communication, Update on the Safety of Andexxa, December 22, 2025 |
| Trial library | Rows for MILD-MT, LATE-MT, INSIST-IT, BRETIS-TNK2, PRESTIGE-AF, ENRICH-AF | as above |
| About | Version line now says trials through November 2026; NCS/SCCM update added to sources | |

### Reviewed, not changed

- LIBREXIA-STROKE (asundexian): topline only, missed its primary endpoint, no numbers released. Revisit when published.
- HOPE blood-pressure trial (PMID 42258192) is already in the guide.
- ESO 2025 blood-pressure guideline update (PMID 42095756) is consistent with current content.
- RESCUE-TNK (PMID 42995180) and ReCCLAIM II (PMID 42852505): not practice-changing.
- SATURN and REVISION: no published results yet.
- Colchicine after stroke: no change.

## v1.30.0, December 17, 2026

Intracerebral hemorrhage and anticoagulation reversal rebuilt on the 2026 AHA/ASA spontaneous ICH guideline (doi:10.1161/STR.0000000000000541), with class and level labels transcribed from its recommendation tables. Code ICH metrics and bundle; SBP 130–140 target; factor Xa reversal moved to 4F-PCC or activated PCC (2b) with andexanet carrying no recommendation after its December 2025 US withdrawal; new imaging, inpatient care and secondary prevention tables. See commit 9fc3b41 for the full list.
