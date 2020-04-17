# **Scale Analysis Plan**

We envision four broad assessment areas related to scale that could serve as standalone focal questions or be tied into downstream interdisciplinary questions in the manuscript. These focal areas are: spatial extent, temporal extent, multi-scale approaches, and scale consideration (i.e. addressing Kremen’s call to consider scale by incorporating it in any way beyond a single scale approach). Each focal area has its own data needs in terms of QA/QC and analytical approach, but the multi-scale and Kremen sections largely build off of cleaned data generated and utilized in prior sections.  We outline a plan for each area below. 

# **Q1) Spatial extent: What spatial scales are studies working at?**

## Anticipated variables (i.e. data columns) to be estimated for each study (i.e. data row) for use in analyses:
-Max. unit of replication size - raw (1m2 - 1000000km2)
-Min. unit of replication size - raw  (1m2 - 1000000km2)
Note that if min & max are the same, studies are assumed to have a single spatial scale
-Scale bin (includes single or multi: S, M, L, S/M, SL, ML, SML)
Note that this could be captured as a single column or multiple dummy columns
-List of all reported raw scales per study, separated by commas (to have the raw data available as a backup)
-Study title (to merge with full dataset)

Note: This is the most extensive list we felt we could confidently generate. We have determined, e.g., that we can’t infer the maximum spatial extent based on table data.

## Variable Details (estimation and remaining questions)
-Max. unit of replication size = the largest scale reported in the table for either plot or site
-Min.unit of replication size = the smallest scale reported in the table for either plot or site
One case to consider is a study with a single site containing multiple plots. If the larger size of the site is reported alongside a smaller plot size, this will be reflected as two different replication sizes. Do folks agree that this is an okay reflection of scale, even though there is no replication across the larger (site) scale? 
Importantly, the case above would likely NOT be determined to be ‘multi-scale’, since we will use scale bins to determine multi-scale (so a small site with slightly smaller plots would show up as just a small scale study, ‘S’, rather than working across small, medium, and or large scales)
-Scale bin (includes single or multi: S, M, L, S/M, SL, ML, SML)
Raw unit of replication sizes will be binned into broader small, medium and large categories for both broader summarizing (e.g., in the conceptual scale figure) and for determining more conservatively when studies worked across scales. For example, just studies utilized two different plot sizes (1m2 and 50m2), doesn’t mean they truly looked across scales; with binning, the study would be classified as only small-scale. 
When adding up totals for each bin, should we double count studies? (i.e. does the total number of studies working at an ‘S’ scale include SM, SL, and SML studies?). If so, a dummy variable coding in the raw data may be most useful.
Need to decide what constitutes S ‘local’ vs M ‘regional’ vs L ‘continental/global’
Can we assess whether it makes a difference where we draw these bins?
All reported raw scales, separated by comma
We anticipate different interpretations in terms of when to call something a ‘plot’ versus ‘site’, and thus potential uncertainty in the numbers of sites and plots reported. We therefore feel that the most trustworthy raw data is likely to be the reported areas for any unit of replication, regardless of its classification of site/plot.

## Relevant Figures:
What range of spatial scales are studies working at? [relevant also to cross-scale question]
-- Sankey diagram showing proportion of studies falling into each minimum (left) and maximum (right) units of replication, with each study’s min and max connected as flows (so that studies spanning larger scales move more drastically across the middle space)

--Conceptual scale figure with numbers of studies reported at the top
	 -- Will use spatial bin data:  S, SM, M, ML, L  [where do SML studies fall?]
	 -- For this figure, will bins double count? (i.e. SM studies are also S and M?)

## Additional interdisciplinary questions that can be asked with these data:
Do small-scale and large-scale studies utilize different methodologies? 
Is there a relationship between scale classification and study system (e.g., terrestrial vs aquatic?)?

## Random notes:
Do we care if they had intermediate sizes?
Sometimes studies replicate units in across different bins


# Q2) Temporal extent: What temporal scales are studies working at?

## Anticipated variables (i.e. data columns) to be estimated for each study (i.e. data row) for use in analyses:
Temporal dynamics
Temporal extent

## Variable details
Temporal dynamics - Column capturing whether the study quantifies trends over time
	-Raw answers from the survey: Yes, No, or Space for time
Temporal extent - Column capturing how long the study occurred
-Raw answers from the survey: 1 yr, 2-5yrs, 6-10yrs, 10+yrs

## Relevant Figures
TBD (standalone histograms like Laura’s, or incorporated into other figures)

## Additional interdisciplinary questions that can be asked with these data:
Do long-term studies utilize different methodologies than short-term studies?
Are longer-term studies only occurring at larger spatial scales?
Is there a relationship to study system (e.g., terrestrial vs aquatic?)



# Q3) Multi-scale Approaches:  Does the paper consider or compare multiple scales? 

## Anticipated variables (i.e. data columns) to be estimated for each study (i.e. data row) for use in analyses:
-[Spatial] Determined spatial multi-scale (Y/N)
-[Spatial] Loose spatial multi-scale (Y/N)
-[Spatial] Conservative spatial multi-scale (Y/N)
-[Temporal] Temporal multi-scale (Y/N)
-[Spatio-temporal] Multi-scale (Y/N)


## SPATIAL: Because spatial scales were reported in many different ways, we propose several possible quantification approaches for determining whether a study was ‘multi-scale’. For each of the approaches (captured as variables) below, studies will receive a ‘yes’ (meets criteria) or ‘no’ (does not meet criteria)l We expect to either compare these different modes of classification in a productive way in the text, or to choose one or two approaches for all assessments.


## Variable details
-Determined spatial multi-scale
Based on reviewer-reporting: ‘Yes’ if reviewers identified explicitly that a study considered multiple spatial scales, regardless of how raw scales or binning appear.
-Loose spatial multi-scale
Based on data: ‘Yes’ if study reports any set of multiple size rows in the spatial scale table (i.e. if ‘min’ and ‘max’ columns generated in Q1 are different)
-Conservative spatial multi-scale
Based on data: ‘Yes’ if study reports multiple units of replication that fall into different scale bin classes (e.g., small-scale AND medium-scale)


## B) TEMPORAL: We will reuse the ‘temporal dynamics’ variable from Q2 to identify studies occurring over time

## Variable details
-Temporal multi-scale: ‘Yes’ for any study with ‘Yes’ in the Temporal Dynamics column (Q2). The main difference here is that studies that quantified space for time will NOT be counted here as quantifying dynamics over time

## C) MULTI-SCALE STATUS: To calculate the total number of studies that work across either spatial scales OR over time (i.e. multi-scale in any sense), we will generate a final designation based on variables in (A) and (B) above

## Variable details
-Multi-scale: ‘Yes’ for any study that has a ‘Yes’ in ANY of the following columns: Determined spatial multi-scale, Loose spatial multi-scale, Conservative spatial multi-scale, Temporal multi-scale
OR just choose one of the spatial multi-scale columns to use consistently
For example, do we want to also include Determined spatial multi-scale studies if they do not have Y for either Loose or Conservative multi-scale??? Do we trust those designations in that case? 

## Relevant Q3 figures
Venn-diagram for multi-scale studies (showing number of studies that are spatial multi-scale, temporal multi-scale, or both, with studies not over space OR time in the negative)
Others?

## Additional interdisciplinary questions that can be asked with these data:
TBD

## Random notes
Stringent definition of cross-scale - did they have nested plots within plots/sites
Loose definition of cross-scale - did the study have units of replication across different-sized bins (or raw sizes)? I.e. are the minimum and maximum unit of replication size in different categories (small, medium, large)?
	

## Q4) Scale consideration: Does the study fit Kremen’s criteria of considering scale in the ecology of ecosystem services?

TBD. Current thoughts are to incorporate a ‘spatial connectivity’ variable to use alongside variables mentioned above. The new variable and determining criteria for addressing Kremen are described belowl

## Anticipated variables (i.e. data columns) to be estimated for each study (i.e. data row) for use in analyses:
Spatial connectivity (Y/N)
Kremen scale (Y/N)

## Variable descriptions
-Connectivity (Y/N) - ‘Yes’ if reviewer answered yes to the question ‘Does the paper consider connectivity between spatial replicates (sites, plots)?’
-Kremen scale (Y/N) - ‘Yes’ if the study meets any of the following criteria for addressing or incorporating time and space beyond a singular approach:
‘Multi-scale’ = Y
OR
‘Connectivity’ = Y

## Interdisciplinary question:
How often are studies that incorporate spatial connectivity ALSO working across multiple scales? (e.g., barplot with spatial multiscale status on the X, bars shaded by connectivity status [Y/N])


## Remaining To Do (QA/QC, next steps)
Merge notes table with raw spatial data to aid QA/QC
Go through and check on spatial  notes. Take note of the broad classes: 
clarification only (use these for verification of reporting?)
uncertainty that needs to be addressed, etc.) 
Studies classified as ‘uncertain’ that had notes allowing proper reporting
Quantify proportion of studies that have NO scale reported (unspecified/unclear or otherwise) so we can decide what to do with them
Possible first step: Re-review ~10 studies (excluding model/simulation studies) that report unclear spatial scale to determine whether lack of clarity reflects the study and not uncertainty related to the way the question was worded
If studies are unclear, not the question: Report portion that were unclear (as a finding), and clearly state that further assessments were limited to studies with clear reporting 
If re-review reveals that the question was unclear:   TBD??
-Temporal variables should require almost no QA/QC work, largely because there are not many ways to perform data checks (there aren’t any redundant questions). The main task here will be to check all scale and overall study notes for any studies that need to be revisited for temporal questions
Work on definition for ‘yes’ to Kremen category for scale 
Spatial - Does it need to be cross-scale? What about connectivity? Any other ways?
Temporal - can we take the question at face value?
Possible criteria for Kremen Scale ‘Yes’: Multi-scale (spatial, temporal or both) OR incorporates connectivity
As a check: Any ‘yes’ answers to the KremenQ without the above spatial or temporal indicators? (i.e. are we missing criteria outside of multi-scale or connectivity?)
Flag potential mis-reporting
Studies that report ‘yes’ for ‘cross-scale’ but only report one replication size
Studies that report ‘no’ for ‘cross-scale’ but report more than one replication size

