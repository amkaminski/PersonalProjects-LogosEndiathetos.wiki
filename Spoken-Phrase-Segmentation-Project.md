# Phrase Segmentation Project
Determining where precisely a sentence ends programmatically is not exact but can be approximate. Over the summer (2020) I developed a function to insert periods as sentence breaks (add_punctuation_function.py) based off of data from another script (mobydick_phrase_endings.py).

The phrase endings data set was determined by using NLTK (Natural Language Tool Kit developed at Stanford). I applied the word distinction (tokenizing) feature of NLTK to Moby Dick, the most modern built-in resource in the NLTK Corpus. With the phrase endings program I extracted the most frequent word-type pairings at the end of each sentence in Moby Dick (see phrase_endings.PNG).

I examined the data set, took the 6 most frequent phrase endings and used them in the add_punctuation_function.py to insert punctuation into verbal communication. The result had *60% accurately punctuated sentences*.

## Moving Forward
Areas for improvement are as follows (These will be removed from this list as they're addressed).
* Use a more up to date data set, Moby Dick is just a little 1851. Trick is that I need modern text that mimics speech- presently I'm searching for podcast transcriptions.
* Will adjust to test for the last 3 words in a sentence and review performance. My prediction is that the greater variance will divide the phrase_endings.py result set and likely produce more erroneous syntax, but it is an area worth exploring if only to eliminate it as a possible area of improvement.