### Issues

1. Title matching: special characters (e.g. accented vowels, certain punctuation) and typos won't match to original title, but this occurs for few cases (e.g. 8 titles as of 4/10/20).
> Solution: able to match based on low-cased, un-punctuated first five words or first 25 characters. 1 manual matched as title (Q1) was entered as https link.

2. Consolidating/collapsing double-reviewed papers. As of 4/10 there are 39 unique papers double-reviewed (including one reviewed by 3 people).

3. What to do with information in optional text answers for question and final notes question?

4. Best practice for changing/correcting answer if fails logic check (but can be auto-corrected from data, no need for human input) and keeping track of changes
* If raw Qualtrics data = level 0 (unprocessed), Level 1a =  tidied data (workable format for analysis), titles verified and junk entries removed (e.g. testing Qualtrics survey), otherwise uncorrected.
* Level 1b = Flagging added, answers not corrected
* Level 2 = Answers modified, flagging preserved, QA note col for changes made added
* Could have col to indicate whether answer auto-corrected or human-reviewed?

### Logic checks/flags added
1. Exclude: "Yes" answered in one of the Q3 exclusion questions
* A few papers noted exclude for social dimensions/valuation in final note (Q's 3b and 3c not made yes, but had they been likely would have answered "Yes" to 3b

x. Multi-scale screening
* Check notes for instructions to remove answers (not possible to uncheck answers, so reviewer might have put notes in Q9 notes OR final survey notes)

x. Add flag for comments in notes that needs class consensus
* e.g. when reviewer unsure whether paper should have been included because speaks more to social dimensions, valuation, a model/method (i.e. probably should have been excluded in round 1)

x. ESP biotic driver x ESP types selected x Kremen Topics (ESP and/or Community Structure)


### Gleaned from note-screening (discuss before data analysis)
+ Q12: no place to record geographic predictor/explanatory vars (e.g. latitude -- person included in "Environmental)
+ Q12: no place to record time as predictor variable 
+ general: paper more focused on introducing new model/method but output/demo DOES quantify ES's by predictor variables
+ metrics/output that can't be mapped onto Q12: e.g. variance partitioning of metrics that explain ES provisioning, wall-to-wall maps, from notes: 
> Ex1: "*Really difficult paper to code, it doesn't fit our structure very well. They had two models, one for the lake ecology and one for the management practices. The two models were linked, such that lake ecology influenced management and vice versa. Neither had 'response variables' as they were exploring the stability of the state of the system. Cool feedbacks example, but complicated modeling and they didn't actually measure services in the way we were expecting.*"

> Ex2: "*lots of the drivers were only shown in CCA plot so hard to determine driver-service/function directionality*"

> Ex3: "*This paper didn't really have \"response variables\". Instead they looked at people's perceptions of services in urban parks, so everything was qualitative/descriptive. Wasn't sure how to express this in the big table!*"

> Ex4: "*very hard to code- answers to survey about forest recovery's impact on water purification*"

+ When paper is on ecosystem *disservice* provider (so far only 1 as of 4/12/2020)
> "*Difficult to fill in the table because the Emerald Ash Borer is not an ESP (it is an invasive species). the relationship was negative though and strongest after a 5 year lag*"

### Questions for class from data cleaning
1. What to do with 16 unsure-exclude cases [Q3]? (16 as of 4/12/2020, *see qa_figs for review*)
2. Issues from questions with notes:
* Q4: Ecosystem -- where to put peri-urban? lab? urban simulated in rural? wetland/riparian? microcosm or simulated ecosystem? greenhouse, greenroof? silvo-pastoral? agroforestry? "human communities"? (*see qa_figs for review*)
* Q6: Methods/GenInfo -- are we calling NZ Australia or Oceania? how are we classing meta-analyses? or parameters pulled from lit/published data used? (*wrote out methodsnotes csv for review*)
* Scale question has a TON of notes to go through.. needs team review..
> Ex1: "I don't think this Q is relevant for this paper, they used data from a wide variety of sources and looked at entire species ranges"

> Ex2: "had to calculate number of plots as 6 trays per site (total of 18 siteS) = 108; plots (trays) were only 0.44m2 but there is no bin here"

> Ex3: "Confusing to report via table; there were originally 18 total sites between 2000 and 280000km2; For 13 of these chinook sites, they then aggregated sites spatially into six larger sites (70000 - 670000km2) and looked at both the smaller and larger scales." 

> Ex4:  "Completely a simulation. No actual plots."

> Ex5: "729m2 plots (called 'sites' in the paper) across a stretch of the James River. Total area of the stretch was not specified, but pre-study sampling to designate sites covered a 6.7km2 area of shoreline. Multiple spatial scales of a human driver (land development) are considered, but NOT multiple spatial scales of the EF/ES response."

* What to do with studies that noted area less than 1m^2? Did people note this consistently?
> Ex1: "****Plots are LESS than 1m2 in size (0.5625m2) but marked as smallest option here; 24 sampling transects x 5 plots per transect = 120 plots "  

* How do we intend used of Q8, MultiScale (Yes/No).. if multiple levels of sites or plots indicated? if study had both plots and sites (okay to have one level of each)? Or if connectivity noted?

* Accordance between Q12, Q13 and Q14: e.g. ESP biotic driver x ESP types selected x Kremen Topics (ESP and/or Community Structure); if environmental variables entered, but Kremen T3 (env) not checked? [or vice versa]; if multiscale checked yes [or time dimensions entered], but KT4 (scale) not checked [or vice versa]?


## Document emailed + written corrections
6/24/20, Tim emailed CTW his corrections for single-reviewed papers

6/30/20, Aislyn re: missing other driver --
Thanks for this note! I just revisited my outstanding paper ('Other' driver). I don't know if that was an accident, but it looks like they just looked at different climate scenarios and land cover changes. What is the best way to adjust that response, since neither are really an 'Other'.

*CTW will remove "Other" as an env driver in the code. Climate and land use/land cover are already checked as drivers.*

7/2/20, Nick emailed CTW corrections for TM and CK single-reviewed papers

7/2/20, Grant re: inconsistent double review answers --
Aislyn and I went through our double review inconsistencies, and attached is a .csv for the two papers we wanted to make changes to. For the other papers (three titles below), we can just accept Aislyn’s answers for all of the questions. Sierra had said that she would go through our one shared paper, so I don’t have anything on that one right now.

Titles to accept Aislyn’s answers:
- An analysis of trade-offs between multiple ecosystem services and stakeholders linked to land use and water quality management in the Great Barrier Reef, Australia
- Applying network theory to prioritize multispecies habitat networks that are robust to climate and land-use change
- When things don't add up: quantifying impacts of multiple stressors from individual metabolism to ecosystem processing

CSV attached with two papers’ edits.


7/7/20, Aislyn re: inconsistent double review answers -- 
I just finished working through inconsistencies with my double reviews with Anna. The final answer column for these papers is in this csv (also in the outstanding review folder under the same name). I worked with Grant last week to go through our double reviews, but let me know if you need those from me as well! 

7/10/20, LD emailed CTW corrections for missing other driver

7/29/20, JL re: inconsistent double review answers --
I have corrections for the more important questions. Was going to follow up on one I wasn't sure about at the meeting today, but maybe I can just attach anyway and ask real quick... 

First one highlighted in yellow is one where I put Atlantic and Pacific for study system but Tim selected 'Global marine'.. couldn't find anything in the guide about the criteria there, so curious what would be consistent.

Second one highlighted in yellow is one that I checked and decided neither Tim or I had all the right answers checked... so I put a new combined answer in there.

All the green rows are the paired answers that I checked. All the other rows I did not check... basically, I skipped everything related to the giant ES - Driver table, I just haven't had time to go through all of those, and I figured (As we talked about) that they were less critical due to the fact that they are a lot of ES wording, ES/EF questions and +/- questions that we won't use, etc....
Would it be fine to just use all my answers for those?

*CTW: will defer to JL's answers in Q12, will compare Pac/Atl vs. marine to how others answers "global marine" (there are only 3 other papers) and select final answer accordingly, will incorporate JL's reviewed "green row" answers to final dataset*

7/29/20, LD re: inconsistent double review answers--
Use Laura's answers for: 
- Using citizen scientists to measure an ecosystem service nationwide
- Global evidence of positive impacts of freshwater biodiversity on fishery yields [LAURA TO CHECK THE # of YEARS] 
> *CTW checked-- it's Laura's answer +10yrs.. not straightforward.. main text says they calculated yields based on period 2001-2010 [falls in Tim's 6-10yr answer], but supplement says for variance analysis they looked at years 1981-2010.. so going with LD's answer of 10+ years since they did consider 10+ years as part of analyses.*

Use Tim's answers for:
 Abundance of urban male mosquitoes by green infrastructure types: implications for landscape design and vector management  -- Except, I think that it studied habitat (green roof) versus multiple ESPs since its control of mosquitoes VIA green roof. 
There are couple other papers still though... there were two cases where we had different # of years, so I feel like we need to check that, since that's an objective Q. 
> *CTW took care of final two papers on 8/2/20.. settled on a mix of Tim and Laura's answers depending on the question (skimmed papers in question)*

8/2/20, CTW reviewed outstanding corrections for KCG (handful of missing other drivers) and KCG/TK double review papers (only 3) to finish outstanding corrections from the whole dataset. Can move on with finalizing dataset now for GV and AK.
