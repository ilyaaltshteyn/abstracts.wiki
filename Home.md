#Abstracts project wiki

This wiki acts as a roadmap and notes repository for the project.

* *[Description of data](#description-of-data)*
 * *[Basic descriptive stats](#basic-descriptive-stats)*  
* *[Analysis ideas](#analysis-ideas)*
* *[Topic 1: Sexism in academia](#topic-1-sexism-in-academia)*
 * *[Stats tests](#sexism-stats-tests)*
* *[Links](#links)*  

<hr>
##Description of data  

171,810 psychology paper abstracts collected from [PsycNET](psycnet.apa.org)-- a network of psychology journal databases run by the APA. Abstract urls were collected from [the journals in the network](http://psycnet.apa.org/journals/), from the first issue available to the last issue from 2013. Citation counts were collected using CrossRef's [OpenURL tool](http://labs.crossref.org/openurl/). More details on that tool [here](http://articlemetrics.github.io/docs/crossref/). Citation counts are lower than Google Scholar's citation counts because CrossRef uses a different counting method **(need more info on this)**. We have data from exactly 100 journals, out of a total 113 journals in the network. There is no data for some journals because they only had a single volume, or the script hit some error.

| Variable   |      Description/Notes |
|----------|-------------|
| Abstract |There are a few that aren't proper abstracts. E.g. "Review of X book." |
| Journal | |
| Publisher | |
| Authors | Format is: surname, firstname, middle initial. Authors separated by semicolons. |
| Title | |
| Date | Formats vary in original column, but years have been moved into a new column called 'year' |
| Journal volume | Journals usually have 1 volume per year, with numbering beginning in the journal's first year. |
| Journal issue | Issue numbers start over from 1 at each new volume. |
| First page | The first page of the article. Page numbers tend to be continuous through a VOLUME, rather than restarting at each issue. |
| DOI | Digital object identifier. |
| Abstract HTML | URL from which abstract was pulled. |
| Fulltext HTML | URL of the full paper in HTML format. |
| PDF HTML | URL of the full paper in PDF format. |
| Language | Language that the paper is in. |
| Keywords | List of keywords for the paper, separated by semicolons. Many keywords are phrases of several words. **Move into separate columns** |
| Citation count | According to CrossRef. |
| Editor name | According to CrossRef. First name of the editor for the journal @ time of paper publication. Most data is missing in this column. |
| Editor surname | Last name of the editor. Data missing everywhere that Editor name is missing. There are editor surnames for 460 abstracts, with 178 unique surnames. |
  
#####Basic descriptive stats:

171,810 abstracts from 100 journals.  
Mean abstract count per journal = 1,718.10  
Stdev abstract count = 2,734.35  
Smallest number of abstracts in a single journal = 9
Largest number in a single journal = 12,032  


![Distribution of # of papers per journal](https://dl.dropboxusercontent.com/s/c6s0t6ubdcsu5c1/distribution%20of%20abstracts%20across%20journals.jpg?dl=0)



##Analysis ideas

1. A Google Trends-like analysis for specific topics
 * An interactive tool that lets someone search for any keywords?
 * Can do the analysis by targeting certain terms (e.g. theories, stats methods). Or, can look at what the most popular topics were for each year, then track their popularity across all years to capture something like "psychology's attention span."
 * Can do this for theories explaining a particular phenomenon. E.g. aggression-- start with frustration-aggression and move forward through others until you reach the current popular one. This might require looking through a history of psychology book.
2. Are an author's earlier papers more likely to be cited after they have later highly-cited papers?
3. It's often hard to assess the quality of a paper. Once a researcher becomes established by having one or a few highly-cited papers, people might start to think that the researcher's earlier work is "better" than they would have otherwise. You could see whether the slope of time X citations for a researcher's early papers increases after the researcher publishes highly-cited papers.
4. See how the % of first authors who are women compares with the % of psych researchers who are women, and how this changes over time. Or maybe just: % of first authors who are women compared to % of second authors who are women. 
 * What about % of first authors who are women as a function of journal impact factor?
 * Clean way: compare likelihood that the first author is a woman to likelihood that a second author is a woman.
5. Once someone becomes the editor of a journal, do they end up publishing more frequently in that journal?
6. # of co authors over time - have people become more collaborative or more individualistic? Similarly can look at # of interdisciplinary collaborations over time - has academia become more specialized?
 * Not sure we could do this last one, because I don't know how we'd get data about what discipline researchers work in.
7. # of co authors vs journal impact factor - do higher IF journals publish article swith more or fewer coauthors?
8. Are some journals leaders in new topics while others follow suit, or are all journals equally likely to start publishing about a new topic at the same time (eg. ev psych - did it become generally accepted in psych journals or did it start with one (psych science or something) and spread from there?
9. Cultural evolution of pretty-arbitrary things: length of abstract, length of title, does the title have a ? in it, does the title have a semi-colon in it, etc. Can also look at the length of articles themselves - have they gotten shorter or longer over time?
10. How does editor sex affect who publishes papers in that journal? (eg. women may be less likely to get their papers published when the editors are male)
11. Something about the age of the authors at publication - are younger scientists more likely to use certain words in the abstract? Get their work published in lower/higher impact journals? Be first / last author?
12. I wonder if other stuff about author names influences citation counts, or the journal that they get published in? For instance, what if something like inferred ethnicity influences whether or not people cite a paper? Or the length of the last name? 

##Topic 1: Sexism in academia
The dataset includes author names for all abstracts. We can determine the likely gender of most names and answer some questions. For example, we can look at the likelihood of a paper's first author being a woman compared to the likelihood of a paper's second or third author being a woman. This way we hold constant the base rates of men and women in psychology, and look just at who is given the coveted first author spot. See below for more questions.  

**How do we determine the sex of names?**  
So far, I have seriously considered only 2 tools, because they are straightforward to use and there are pretty clear descriptions of how they work. The tool I chose is [SexMachine (0.1.1)](https://pypi.python.org/pypi/SexMachine/), which uses a database of about 40,000 names. Some of these names were manually coded, many of them by native speakers of the language they're from. The Python SexMachine module assigns gender by pulling from a local database. The alternative tool, that I chose not to use, is [Genderize](http://genderize.io/). Genderize uses an API. I chose not to use it because it currently contains only 12,122 names, because API requests will likely be much slower than requests to a database on my own harddrive, and because the API usage is limited to 2,500 requests per day. Genderize gives you the option to send several requests as one, but I'm not sure if this marks multiple hits against the daily rate limit.  

**Some Qs to answer:**  
 1. How many names were identified as either *male* or *female*?
 2. Summary stat: How many unique first name/last name combos do we have in the dataset?
   * This is just a liberal estimate of the total number of different researchers, because I've removed middle initials from the data. Verify the estimate by running the same analysis with middle initials included (as optional parameter, bc people don't always publish with their name in the same format) on a subset of the data.
 3. How does the gender breakdown of publishing psychologists change over time?
 4. How does the likelihood that a first author is female compare to the likelihood that a second author is female? How does this change over time?
 5. Do papers with female first authors get cited less than papers with male first authors, controlling for journal impact factor?
 6. What can these measures tell us, and what can't they tell us?  

*Initial findings:*  
 1. There is a positive correlation between author count and likelihood of first author being female. In papers with a first author with a hard gender (n = 130,236): women are first author on 20.3% (10,127/49,869) of single-author papers, 29.3% (11,041/37,688) of two-author papers, 32.3% (6,867/21,239) of 3-author papers, 37.0% (3,983/10,772) of 4-author papers, 39.0% (2,022/5,182) of 5-author papers, 42.0% (2,303/5,486) of 6+ author papers. 
 2. In papers with more than 1 author (n = 69,590), which have both a first author and a second author with a hard gender (either 'male' or 'female'), 32.4% (22,581) of first authors are women and 33.2% (23,116) of second authors are women. This is across all years. **Graph these numbers by year**  
 3. For papers with 3 or more authors (n = 36,441), which have both a first author and a third author with a hard gender, 35.4% (12,887) of first authors are women and 37.7% (13,737) of third authors are women. **Look @ 'obscure' authorships -- ones that get lost in between other names. For example, second authors in 3-author papers, or 3rd authors in 4+ author papers**
 4. These rough drafts of graphs show sexism change over time:
![Rough draft graph 1](https://dl.dropboxusercontent.com/s/hazt5jfpm6p3szu/first_second_3plus_auth.jpg?dl=0)
![Rough draft graph 2](https://dl.dropboxusercontent.com/s/99bgformiy7ps0f/first_third_4plus_auth.jpg?dl=0)  
 5. This draft of a graph shows the proportion of PhDs in psychology awarded to women (data from [NCES](http://1.usa.gov/1DmQpni)) compared with the proportion of unique author names that were genderized as "female" for each year since 1970:
![Rough draft graph 3](https://dl.dropboxusercontent.com/s/z4d4g31doknc0m9/proportion%20women%20publishing%20and%20phds.png?dl=0)

*OBSCURE AUTHORS:* 
 1. In papers with 4 or more authors (n = 18,201), which have both a first author and a THIRD author with a hard gender, 38.5% (7,008) of first authors are women and 43.0% (7,835) of third authors are women. **This is more promising... Get the fourth/fifth/sixth authors split up so you can look at more "obscure authorship" stuff.**  
 2. In papers with 5 or more authors (keep in mind, this is overlapping with papers with 4 or more authors!) (n = 9,005), which have both a first author and a THIRD author with a hard gender, 40.3% (3,625) of first authors are female and 45.4% (4,088) of third authors are female.

###Sexism stats tests
 1. I ran a chi square test on the quantity of first authorships compared to third authorships for men and women in each year. The test was a contingency table chi square. It tells you whether or not the quantity of first authorships and third authorships differ from what you'd expect by chance. The test is done separately for each sex, so the expected count for the chi square test is the mean of the counts for first authorship and third authorship. 
Here's a description: http://bit.ly/1LrSyqI
  * One thing that might mess up the validity of the chi square here is that it's in principle possible that the same people who are in the first author position are also in the third author position. That is, the test assumes that authorship position depends only on the sex of the human being in that position.
 2. I did a linear regression on the size of the percent difference between first and third authorships for women, against time.

##Links
####Lit review about relevant metascience findings and methods:
* [Longer papers in astronomy get cited more](http://bit.ly/1wtkOfV) - *Is the same true of psych papers?*
* [Papers with more references get more citations](http://bit.ly/1BfnFNE)
 * [Critique that claims the reference count-citation count correlation is spurious](http://bit.ly/1xalD23)
* [Trends of research topics in Ev Psych.](http://bit.ly/1tpfMGI) - Also shows that citing more papers leads to more citations.
* [Strategies for increasing citation frequency paper pdf](http://www.ccsenet.org/journal/index.php/ies/article/viewFile/30366/18385) - Discusses 33 variables that correlate with citation frequency. *Replicate some of these?*
* [A paper that does a Google ngrams-like analysis on articles from the journal Cognition](http://www.sciencedirect.com/science/article/pii/S0010027714002261)
* Gender composition of psychology:
 * [2007 APA article](http://www.apa.org/monitor/jun07/changing.aspx)  
 * [2011 APA article](http://www.apa.org/gradpsych/2011/01/cover-men.aspx)  

####Other project-related links:
* [What DOIs are and aren't](http://www.carlboettiger.info/2013/06/03/DOI-citable.html)

####Links to interesting stuff that's not directly relevant to this project: