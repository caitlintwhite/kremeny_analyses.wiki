LD and IS Discussed on 20200416 to address r2qa_q4ecosystemnotes.pdf (in round2_metareview/clean_qa_data/qafigs)
and decided on the update: kremeny_analyses/round2_metareview/clean_qa_data/needs_classreview/ecosystem_classification_notereassignments.csv

CW will initially code and IS will work now work further on keyword searching all papers' general notes, abstract, and title to assign Riparian/Wetland type papers consistently to BOTH Terrestrial and Freshwater

Keywords to flag:
* terrestrial-riparian (water basin)
* Riparian
* Riparian Zone
* Wetland
* Catchment
* Basin 
* Watershed
* Fen
* Meadow (double check wet meadow)


base code ex: grepl(“basin|catchm|rip*|wetl”, x, ignore.case = T)  