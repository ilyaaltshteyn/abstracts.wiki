#Abstracts project wiki

This wiki acts as a roadmap for the project, to keep ideas organized and public. Please shorten long links with bit.ly and/or hyperlink. Use bolding for things that need to be done. Otherwise, use italics for emphasis.

[High-level outline](#high-level-project-outline)
[Description of data](#description-of-data)
[Ideas](#ideas)
[Links](#links)

##High-level project outline
1. Collect data -- 65% done as of 2pm on Tuesday Dec 30th.
2. Analyze data
 1. Decide on a few questions that would be most interesting to ask. 
 2. Collect any more data needed to answer the questions.
 3. Analyze and visualize.
3. Report findings
 * Our laziness and the quality of findings can determine output format.

Please put lower-level ideas in the "ideas" section.

##Description of data
[PsycNET](psycnet.apa.org) is a network of psychology journal databases, run by the American Pscyhological Association (APA). Abstract urls were collected from [the journals in the network](http://psycnet.apa.org/journals/), from the first issue available to the last issue from 2013. Citation counts were collected using CrossRef's [OpenURL tool](http://labs.crossref.org/openurl/). More details on that tool [here](http://articlemetrics.github.io/docs/crossref/). Citation counts are lower than Google Scholar's citation counts because CrossRef uses a different counting method **(need more info on this)**. We have data from exactly 100 journals, out of a total 113 journals in the network. There is no data for some journals because they only started in 2014 (we don't have 2014 abstracts), they only had a single volume, or the script hit some error.

| Variable   |      Description/Notes |
|----------|-------------:|
| Abstract |There are a few that aren't proper abstracts. E.g. "Review of X book." |
| Journal | |
| Publisher | |
| Authors | A list of surname, firstname, middle initial. Authors separated by semicolons. **Separate into multiple columns** |
| Title | |
| Date | Formats vary. **Regularize formats** |
| Journal volume | Journals usually have 1 volume per year, with numbering beginning in the journal's first year. |
| Journal issue | Issue numbers start over from 1 at each new volume. |
| First page | The first page of the article. Page numbers tend to be continuous through a VOLUME, rather than restarting at each issue. |
| DOI | Digital object identifier. |
| Abstract HTML | URL from which abstract was pulled. |
| Fulltext HTML | URL of the full paper in HTML format. |
| PDF HTML | URL of the full paper in PDF format. |
| Language | Language that the paper is in. |
| Keywords | List of keywords for the paper, separated by semicolons. Many keywords are phrases of several words. **Move into separate columns** |
| Citation count | Pulled from CrossRef's OpenURL tool. |
| Editor name | First name of the editor for the journal @ time of paper publication. Pulled from CrossRef's OpenURL tool. Most data is missing in this column. |
| Editor surname | Last name of the editor. Data missing everywhere that Editor name is missing. |


##Ideas
Suggested organization for this section: add suggested questions to ask as a numbered list, and specifics about how to answer them as sublists.

1. A Google Trends-like analysis for specific topics
 * An interactive tool that lets someone search for any keywords?
2. 

##Links
####Lit review about relevant metascience findings and methods.
* [Longer papers in astronomy get more citations](http://bit.ly/1wtkOfV)
* [Papers with more references get more citations](http://bit.ly/1BfnFNE)
 * [Critique that claims the reference count-citation count correlation is spurious](http://bit.ly/1xalD23)

####Other project-related links


####Links to interesting stuff that's not directly relevant to this project.
