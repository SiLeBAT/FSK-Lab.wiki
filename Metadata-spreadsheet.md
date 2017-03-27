The spreadsheet file has the *Metadata-Sheet* with the following structure.

Information concept | Information | Dimension | Format | CodeList-Lookup | Example (value)
--------------------| ----------- | --------- | ------ | --------------- | ---------------

Out of these six columns only two the *Example (value)* column is relevant.

Information | Example
----------- | -------
Name        | ESBL Ecoli in Broiler
Identifier  | initialize_parents_flocks.R
Organism(s) | Escherichia coli o157:h7 `||` Broiler
Organism(s) details | 
Environment(s) | Broiler
Environment(s) details | Broiler as living organism
Creator | Carolina Plaza-Rodríguez `||` Guido Correia Carreira
Reference Description | C. Plaza-Rodríguez, H. Sharp, U. Roesler, A. Friese, A. Kaesbohrer (2015), Development of a model for the spread of ESBL/AmpC E.coli in broiler production. Poster presented at the National Symposium on zoonosis Research, Berlin, Germany
Creator | 11.18.2015
Modified | 06.09.2015
Rights | Public
Notes | This module initializes the prevalence of ESBL E.Coli among parent flocks. Initialization is beeing done by drawing a random sample (with a sample size of n.iter) with values between 0 and 100 from a Beta distribution whose parameters are given by the values Npos and Ntotal (see below).
PMF-Type | Prevalence
PMF-Subject | Prevalence
PMF-Software | R / KNIME
PMF-Link-URL |
PMF-Curation status | No
PMF-Goodness-Of-Fit |
PMF-Stochastic-Modeling? | 
PMF-Prediction-Conditions | Static
PMF-Dependent-Var(s) | Prevalence
PMF-Dependent-Var(s)_Unit | % (percent)
PMF-Dependent-Var(s)_Min | 0
PMF-Dependent-Var(s)_Max | 100
PMF-Independent-Var(s) | n.iter `||` Npos `||` Ntotal
PMF-Independent-Var(s)_Unit | 
PMF-Independent-Var(s)_Min | 1 `||` 1 `||` 1
PMF-Independent-Var(s)_Max | 100000000 `||` 100000000 `||` 100000000

## Data types
Name | Data type
---- | ---------
Name | Free text
Identifier | Free text
Organism(s) | Free text
Organisms(s) details | Free text
Environment(s) | Free text
Environment(s) details | Free text
Creator | Free text
Reference-Description | Free text
Created | DD/MM/YYYY date
Modified | DD/MM/YYYY date
Rights | Free text
PMF-General-Notes | Free text
PMF-Type | [PMF types](#pmf-type)
PMF-Subject | [PMF subjects](#pmf-subjects)
PMF-Software | Free text
PMF-Link-URL | URL

## PMF-Type
|PMF types |
| -------- |
| Growth |
| Inactivation |
| Survival |
| Rate-Transfer |
| Growth / No-Growth |
| Spoilage |
| Production |
| Growth-Diff |
| Rate-Growth / Survival / Inactivation |
| MPD |
| Reduction due to processing |
| LPD |
| Time to X lag reduction |
| Relative rate of spoilage (RRS) |
| Dose-response |

## PMF-Subject
| PMF-Subject |
| ----------- |
| microbial growth / survival / inactivation |
| colonisation |
| toxin production |
| carry-over |
| dose-response |
| sporulation |
| germination |
| spoilage |
| metabolite production |