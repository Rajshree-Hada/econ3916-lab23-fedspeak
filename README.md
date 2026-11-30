# econ3916-lab23-fedspeak

# Reading the Fed: FOMC Minutes as Data

## Objective

I wanted to see what can be learned about the Federal Reserve's meetings by treating the text of the FOMC minutes as data.

## Methodology

- I loaded the minutes of 243 FOMC meetings, from 2000-02-02 to 2026-07-29, and cleaned the text: lowercase, letters only, stop words removed, words reduced to their dictionary form.
- I built a TF-IDF matrix of 243 documents by 5000 terms (69.14% of the entries are zero). The top terms by average TF-IDF were messrs, july, loan, january, october, september, august, march, june and april.
- I scored each meeting's net sentiment and uncertainty with short word lists in the style of Loughran-McDonald (55 negative, 44 positive and 46 uncertainty words). Net sentiment is positive words minus negative words, divided by total words. Uncertainty is uncertainty words divided by total words.
- I plotted both scores over time against four events: [FILL IN: one sentence on what I found].
- I wrote a function, `tfidf_score()`, that computes the TF-IDF score of a word in a document: the word's share of the tokens in the document, times the natural log of the number of documents divided by the number of documents that use the word.
- I reduced the TF-IDF matrix to 50 components with truncated SVD (the 50 components explain 74.3% of the variance), grouped the meetings into 4 clusters with K-means, and checked the clusters with a silhouette score.

## Key Findings

- **Sentiment:** the mean net sentiment was 0.007020 and the mean uncertainty was 0.021718. The most negative meeting was 2008-12-16 and the most positive was 2004-06-30.
- **The top TF-IDF terms are mostly formatting, not economics.** Nine of the ten are month names or "messrs", which come from how the minutes are written (dates and lists of attendees). Only "loan" is an economic word.
- **TF-IDF finds what is particular to a meeting.** `coronavirus` scored 0.01852 in the 15 March 2020 minutes and 0.00000 in the December 2008 and May 2025 minutes. `tariff` scored 0.01205 in May 2025 and 0.00000 in the other two. `recession` was the only one of the four words with a nonzero score in December 2008 (0.00044).
- **TF-IDF cannot see a word that appears in every meeting.** `inflation` scored 0.00000 in all three meetings, because a word found in every document has an IDF of ln(1) = 0. The score measures how distinctive a word is, not how important it is.
- **A fixed word list cannot do what TF-IDF did here.** I don't expect the sentiment lists to flag `coronavirus` or `tariff`, since a fixed list only counts the words it was built with.
- **Clustering:** the 4 clusters split the meetings like this:
  - Cluster 1: 86 meetings, 2008-12-16 to 2019-12-11.
  - Cluster 2: 79 meetings, 2000-03-21 to 2008-10-29.
  - Cluster 3: 51 meetings, 2020-03-03 to 2026-07-29.
  - Cluster 0: 27 meetings, 2000-02-02 to 2022-01-26. These are not a period. 23 of them are in January and 3 are in early February, and nearly all are the first regular meeting of the year, which carries the annual organizational business. A few are conference calls held just before a January meeting (2008 and 2009), and one (2016-09-21) I could not explain from its date.
- The silhouette score for the 4 clusters was 0.167, which is low. The clusters overlap, so I read them as rough groupings, not sharp categories.
