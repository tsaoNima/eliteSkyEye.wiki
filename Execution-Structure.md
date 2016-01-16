# User-Side
* Specify changes you need to make (system owner changed, faction % changed...)
  * ? What changes will we support? See [[Required Features.User Submissions|Required Features.User Submissions]].
* POST to server via API.
  * ? What does this API look like?

# Cleanup and Upload
* Only need to update every 12 hours or so; have a data system, the recon data analyzer (RDA) set aside to process user submissions.
* [[RDA|Recon Data Analyzer]] _must_ sanitize API input (faction % outside [0, 100], faction not actually existing, whatever is definitely invalid by BGS rules).
* Ideally (but not required), RDA checks for anomalous submissions (faction % jumping over 10% in a tick, faction over 75% but _not_ owning the system) and reports these things on upload.
* This data can be combined with EDDB data that we may care about, such as PP sovereignty; EDDB uses JSON and so the daily mirror must be parsed first.
* RDA then uploads to [[geographic data warehouse (GDW)|Geographic Data Warehouse]].

# Server-Side
* After getting the RDA upload, GDW can perform analysis of data - what factions are expanding nearby, what factions are vulnerable, etc. Any wars pending should be reported.
  * ? What is our reporting method?