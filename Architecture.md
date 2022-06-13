# Architecture

## Introduction

The J&J Vaccine Monitoring Platform (VMP) application is a stand-alone application build by J&J which functions as an independent platform for the identification of patients and the logging of vaccine administrations and follow-ups via calls, sms and WhatsApp messages and can be used and managed by external parties.

The main components of the application are:
*	Android tablet application for operator
*	Backend OpenMRS system for management of trial arms and event scheduling
*	Intermediate API layer
*	Iris scan system, based on Neurotechnology VeriEye


## Components

| Component        | Description|
| ---------------  | ---------------------------------------------------------------------------------------------------------------- |
| Movile Application for Operators     | Operator controls a mobile application on a tablet to identify and register a patient, verify eligibility for a dose and store these interactions in a central database.<br><br> Screens: <br> * Login <br> * Select location <br> * Start workflow <br> * Scan card with QR code, representing his unique ID <br> * Scan patient iris (left and right eye) <br> * Take patient photo <br> *	Capture biographic details: age, location, gender, mobile phone <br> * Display match result <br> * Confirm patient registration <br> * Show dose eligibility <br> *	Confirmation of administration <br> * Follow-up notice|
| OpenMRS backend      | Backend system that provides functionalitiy for: <br> * Campaign configuration, including sites and participant home location metadata<br> * Participant Management <br> * Visit Management and schedule creation |
| Iris Scan system      | Integration with Neurotechnology biometrics tool to perform iris scan of patient to identify against the patient database. |
| Messaging      | Patient mobile phone numbers are captured during registration. Messages may be sent to this number (sms, telephone call, ...) to confirm their registration, remind them of follow ups or after the final session.<br><br> Ad-hoc messages should be possible: send non-scheduled message to all patients in a campaign or to a specific person.|
| Reporting      | Reporting on aggregate numbers for studies, as well as more detailed view for operators.<br><br> Compliance metrics: how many outside window, inside window but not dosed, how many of dose 1, dose 2, missed|

## Scalability

The application is scalable to a high volume of patients and sites:
*	Up to 20 sites
*	Up to 100 operators
*	Up to 80.000 patients

## Restrictions

The platform can only be used online. No local on-site servers can be used.



