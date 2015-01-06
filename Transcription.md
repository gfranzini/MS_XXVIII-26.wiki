## About

_De Civitate Dei_ is traditionally made up of 22 volumes. MS XXVIII(26), however, preserves only books 11-16 along with a 9th century introduction. Once complete, the digital version of MS XXVIII(26) will consist of one XML file per book, one XML file for the introduction and one for the back, for a total of 8 files:

1. Introductory pages: [Fol_01v-6r.xml](https://github.com/gfranzini/MS_XXVIII-26-/blob/master/Transcription/Fol_01v-06r.xml)
2. Book 11: [Fol_07r-43r.xml](https://github.com/gfranzini/MS_XXVIII-26-/blob/master/Transcription/Fol_07r-43r.xml)
3. Book 12: [Fol_43v-76v.xml](https://github.com/gfranzini/MS_XXVIII-26-/blob/master/Transcription/Fol_43v-76v.xml) (badly damaged) - **transcription in progress**
4. Book 13: Fol_76v-109v.xml
5. Book 14: Fol_109v-148v.xml
6. Book 15: Fol_148v-197r.xml
7. Book 16: Fol_197r-253v.xml
8. Back: Fol_254v-255r.xml

These files will be uploaded and updated as the project progresses.

The [Transcription](https://github.com/gfranzini/MS_XXVIII-26-/tree/master/Transcription) subfolder of this Git repository also contains the reference text used to create a basic critical apparatus, volume 40 of the _Corpus Scriptorum Ecclesiasticorum Latinorum (CSEL)_. The XML version of CSEL [[CSEL40_1.xml](https://github.com/OpenGreekAndLatin/csel-dev/tree/master/CSEL40_1) and [CSEL40_2.xml](https://github.com/OpenGreekAndLatin/csel-dev/blob/master/CSEL40_2.xml)] was produced by the _Open Greek and Latin Project_, for which I worked in 2013-2014 as a Research Associate, Project Manager and Executive.

While intially comparing the manuscript to a standard edition, I'm in the process of collecting transcriptions and images of a handful of 5th-8th century witnesses with a view to further enhacing the edition once this PhD-specific project is complete.

## Schema
The manuscript is encoded in accordance with [EpiDoc](http://sourceforge.net/p/epidoc/wiki/Home/) standards, a subset of the TEI framework.  

## Scholia
The manuscript contains marginal annotations, also known as _scholia_, which are often difficult to read due to the damage to the text. Where illegible, a `<!--comment-->` is used as a placeholder for future reference. The same approach applies to damaged pages.

## To do
The following is a list of reminders and items I have yet to implement. 

- [ ] Insert long s and carolingian g in the introductory folia
- [ ] f. 40v, scholion 3: encode _-ur_ abbreviation
- [ ] f. 42v, line 29: encode final -um of _duarum_ in scholion
- [ ] Review comments
- [ ] Transcribe damaged folia
- [ ] Encode abbreviations across folia (e.g. folia 46v-47r)