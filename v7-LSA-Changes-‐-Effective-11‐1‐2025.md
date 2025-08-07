# Identification of Persons and Households Active-in-Residence During the Report Period

## Column Names

The columns in LSAPerson and LSAHousehold that identity people and households active in residence during the report period were originally named 'AHAR' because the distinction between 'active' and 'active in residence' was required for the AHAR.

At this point, the column names are confusing -- particularly because the distinction is also critical for the HIC -- so ‘AHAR’ is being replaced with ‘AIR’. This is primarily a find and replace change; it also impacts the counts in Section 9 LSACalculated Counts (formerly called ‘LSACalculated AHAR Counts’).

## Night-by-Night Shelter

Identification of persons and households active in residence in night-by-night shelter projects now requires a bed night in the report period; this impacts section 5.1 Identify Active and Active in Residence (AIR) HouseholdIDs and section 5.2 Identify Active and Active in Residence (AIR) Enrollments

# HMIS Data Standards Changes

## Gender

All gender-related reporting has been removed from the LSA. This impacts section 5.4 LSAPerson Demographics and section 9.4 Get Counts of People by Project and Personal Characteristics.

# Chronically Homeless Households in LSAExit

Households in exit cohorts were originally identified as either chronically homeless or not chronically homeless in LSAHousehold and LSAExit columns called HHChronic. An expanded list that allows for more nuanced reporting was introduced for reporting on FY2023, but updates to the programming specifications in section 7.8 CHTime and CHTimeStatus for Exit Cohorts were incomplete at that time. That has been corrected for reporting on FY2025.