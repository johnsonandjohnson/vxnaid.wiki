# Architecture

## Components

| Component        | Description|
| ---------------  | ---------------------------------------------------------------------------------------------------------------- |
| Movile Application for Operators     | Operator controls a mobile application on a tablet to identify and register a patient, verify eligibility for a dose and store these interactions in a central database.<br><br> Screens: <br> * Login <br> * Select location <br> * Start workflow <br> * Scan card with QR code, representing his unique ID <br> * Scan patient iris (left and right eye) <br> * Take patient photo <br> *	Capture biographic details: age, location, gender, mobile phone <br> * Display match result <br> * Confirm patient registration <br> * Show dose eligibility <br> *	Confirmation of administration <br> * Follow-up notice|
| OpenMRS backend      | Backend system that provides functionalitiy for: <br> * Campaign configuration, including sites and participant home location metadata<br> * Participant Management <br> * Visit Management and schedule creation |