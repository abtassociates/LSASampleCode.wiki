## v6 - Effective 11/1/2024  

### HIC-Specific Requirements
#### LSAScope
The LSA will include an additional option for the LSAScope parameter to allow users to specify that they are running a HIC report. The option is defined in Section 3.1 Report Parameters and Metadata (lsa_Report). When selected, a single day LSA where report start date and report end date are identical will be generated. 
This option will cause reporting procedures to skip some portions of the code that are not relevant to HIC reporting. These include:
* Section 6 HMIS Business Logic: LSA Household 
* Section 7 HMIS Business Logic: LSAExit
* Section 8 HMIS Business Logic: LSACalculated Averages
Finally, the option will trigger the inclusion of counts for OPH clients, which are required for the HIC. The logic for these counts is defined in Section 9.6 Get OPH Point-in-Time Counts for HIC.

#### Align Enrollment Entry and Exit Dates with HMIS Participation Dates 

For consistency between available bed nights and client bed nights, AHAR requires that enrollments align with HMIS participation dates. As such, only enrollments that overlap with a period in which the project is participating in HMIS will be included in reporting. 
For enrollments that only partially overlap with HMIS participation, the LSA will use adjusted entry and exit dates so that only dates within the period of participation are included. The period of participation includes all dates on or after the _HMISParticipationStatusStartDate_ and prior to the _HMISParticipationStatusEndDate_.  

The impact of this change is that some participants’ lengths of time homeless (or in housing, depending on the project type) will be shortened in the LSA and Stella, relative to the participants’ actual length of time served, but the overall impact of projects that switch participation types mid-year is relatively low.

This change occurs in Section 3.3 HMIS Household Enrollments (tlsa_Enrollment).  It also impacts Section 10.5. DQ – Enrollments in Non-Participating Projects. Previously, this was a count of enrollments where the entry and/or exit dates used for LSA reporting conflicted with projects’ participation status. The count now reflects the number of enrollments that have been excluded from the LSA or that have adjusted entry and/or exit dates based on HMIS participation status. 