# NYC Short-Let Market Case Study — Airbnb Listing Supply Dynamics & Regulatory Compliance Overview

**Course:** Tableau for the End-to-End Analytics Lifecycle  
**Programme:** M.Sc. Analytics, Tata Institute of Social Sciences, Mumbai  
**Team:** Group 03

## Project overview
This group Tableau project examines Airbnb listing supply across New York City boroughs and explores listing activity, dormant listings and listings with no recorded reviews. The analysis is framed for a city housing regulator or market-oversight stakeholder considering where to focus market monitoring and host-engagement efforts.

## Business objective
Assess whether intervention should prioritise acquiring new hosts or improving/reactivating existing hosts, while understanding how listing supply and inactivity vary across boroughs and neighbourhoods.

## Questions explored
- How is listing supply distributed across boroughs?
- Where is supply concentrated, and which boroughs have relatively low listing volumes?
- How large is the pool of dormant listings?
- How does the no-review rate vary across boroughs?
- How do listing and review patterns vary by room type and last-review year?

## Selected findings reported in the project
- Total listings: **41,503**
- Dormant listings: **20,623** (approximately **49.7%**)
- No-review rate: **22.60%**
- Manhattan and Brooklyn together account for **79.50%** of listings.
- Borough listing shares: Manhattan **41.71%**, Brooklyn **37.79%**, Queens **15.70%**, Bronx **3.82%**, Staten Island **0.98%**.

## Metric definitions
- **Dormant:** `Last Review` is missing OR the year of `Last Review` is earlier than 2022.
- **No-review:** `Last Review` is missing.
  
These are different measures and should not be used interchangeably.

## Recommendation
Prioritise engagement with and reactivation of existing hosts before pursuing broad, untargeted host acquisition. Consider selective acquisition initiatives in lower-supply boroughs only after validating local demand and regulatory conditions. High listing concentration in Manhattan and Brooklyn suggests that untargeted acquisition there may be less useful than improving the existing supply.

## Tableau dashboard
The published Tableau view used for the group project is available here (access may require Tableau permissions):

[Open Tableau dashboard](https://prod-in-a.online.tableau.com/#/site/tisslmrftableauprojects/views/Final_Group_3_Tableau_Rearranged_Dashboards1/Dashboard2?:iid=1)

## Data handling
The prepared workbook uses an anonymised dataset version: listing and host names were removed, exact latitude/longitude were removed, listing identifiers were replaced with sequential identifiers, and host identifiers were pseudonymised consistently.

## Limitations and responsible use
- This is descriptive analysis; it does not establish causal relationships.
- Low listing supply does not, by itself, prove unmet demand.
- Occupancy, bookings, revenue, compliance outcomes and other demand-side data would be needed for stronger policy decisions.
- The original dataset's redistribution licence/terms should be checked before sharing the underlying data publicly.
- The work was completed as a group project; it should be represented as such.

## Team
Sweta Kumari, Bipin Kumar, Radhika Raina and Aneesha Ann Solomon (Group 03).
