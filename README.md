# NIST CSF maturity assessment and ISO/IEC 27001 ISMS

A simulated governance, risk and compliance (GRC) project for Wattlebyte Health, a fictional 60-person Sydney health software company.

## The problem

A hospital group will only sign a contract if the company becomes ISO/IEC 27001 certified. This project measures the company's current security, then drafts the management system it needs to prepare.

## Results

- **Maturity:** 1.1 out of 5, against a target of 3.1
- **Risks:** 12 assessed, 6 rated High
- **Controls:** all 93 Annex A controls reviewed, 89 applicable and 4 excluded with reasons
- **First priority:** require MFA on the AWS console
- **Hands-on lab finding:** a removed AWS user could still view IAM roles 31 minutes later through an open session

## Files

| File | What it contains |
| --- | --- |
| [Maturity assessment report](01_Maturity_Assessment_Report.pdf) | Scores, priority findings and a 180-day roadmap |
| [ISMS documents](02_ISO27001_ISMS_Documents.pdf) | Scope, policies, procedures, objectives, internal audit and management review |
| [Workbook](03_Assessment_Risk_and_SoA_Workbook.xlsx) | NIST CSF 2.0 assessment, risk register and Statement of Applicability |
| [AWS access control lab](AWS_LAB.md) | Hands-on tests of MFA, leaver access and logging, with evidence |

## Method

1. Scored all 22 NIST CSF 2.0 categories from 0 to 5 using a written company brief.
2. Rated each risk by likelihood and impact, then planned its treatment.
3. Decided which Annex A controls apply and recorded the reason.
4. Drafted the policies, procedures and review records.
5. Tested three controls in a personal AWS account and used the result to improve the access policy.

## Limitations

The company is fictional. No company systems were tested, no controls were put in place at a real company and no certification audit took place. Assumptions are marked in the workbook.

This project was created with AI assistance (Claude).
