[[https://github.com/mcode/clinical-trial-matching-engine/blob/master/images/architecture.png|alt=architecture]]

Data from patient records (in mCODE) is bundled with additional user input search criteria. This information is then sent to a third party trial matching service via a wrapper. The results are returned as a bundle of FHIR ResearchStudy resources. These results are then displayed to the user.
