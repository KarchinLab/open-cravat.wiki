## 1.3.0
January 5, 2019

Improvements in wcravat, the web interface of open-cravat:
- Revamped its design for a more modern look and better user experience.
- Added job detail panel on the job list with various information on each job.
- Added a button on the job list to view a job's log file.
- Added a settings menu icon so that changing system setting is more convenient and safer.
- Improved speed by eliminating synchronous web calls.
- Implemented the check and prevention of redundantly running wcravat.
- Fixed minor bugs.

Improvements in cravat-view:
- Improved the user interface and the performance of the load and in-table filters.
- Improved the layout save and load feature so that table columns' shown/hidden status is also saved and loaded.
- Improved the opening time for large jobs
- Improved the layout so that smaller screens display the result viewer well.
- Improved speed by eliminating synchronous web calls.
- Improved the readability of numbers in widgets by using 4 digits after the decimal point as the default.
- Added selection boxes for filtering module output columns with "category" property set.
- Fixed minor bugs.

Improvements in cravat:
- Improved the column header, size, and shown/hidden setting for each output column of all current annotator modules.
- "Category" property option has been added to the definition of output columns of annotator modules.
- One log file is produced for a whole cravat run instead of one log file for each module.
- Job status and job information files are now one job status file.
- Aggregator has been included in the core package.
- Fixed a bug which prevented using secondary input source with multiprocessing.
- Fixed minor bugs.

Improvements in modules (get them with cravat-admin install or wcravat's Store):
- Added Mutation Assessor annotation module.
- Added FATHMM annotation module.
- Added PhyloP annotation module.
- Added phastcons annotation module.
- Added RVIS annotation module.
- Added GHIS annotation module.
- Added ExAC annotation module.
- Added Essential genes annotation module.
- Added GTEx annotation module.
- Added UK10K Cohort annotation module.
- Added Gerp++ annotation module.
- Added LoFtool annotation module.
- Added new sequence ontology codes and display names to hg38 mapper module.
- Added the functionality of handling empty reference bases to hg38 mapper module.
- Improved VEST widget module.
- Fixed bugs in GRASP annotator module.
- Fixed Sequence Ontology Sample Summary widget module.

## 0.0.140
December 5, 2018
* Annotators run in parallel for faster analysis (# cores - 1 by default)
* 'New' Icon when updates available for installed modules in CRAVAT Store
* Protein Change column (base information)
* Sequence Ontology - Codes translated to full terms (e.g. missense rather than MIS)
* Selected Row Highlighted
* New 'QuickSave" button on top right saves current filter and layout for when results are next opened.
* Fix so applying filter does not remove loaded IGV tracks
* Filter panel fixes.
* Consolidated Error Log
