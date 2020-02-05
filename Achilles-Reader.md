## Overview

The Iliad is one of my favorite stories- in part because Troy is one of my favorite movies ngl, Achilles' finesse in that movie is how I wanna be- for the most part because of how Achilles, the main character, becomes a focal point not just for the reader but for the other characters as well. Throughout Ancient Greek Society their Gods behaved like archetypes, emulating what 'mortals' conceived of as perfection in distinct fields (i.e. Love, Craftsmanship, War, etc) and Achilles was the greatest warrior in a martial-backed patriarchal society. He was pre-established as the archetypal warrior with a decorated military history and so within and outside of combat he had the intense focus, in some cases reverence of his fellow mortals. This was the first story where I observed **the main character becoming the distinct nexus of the story**- being a subject of not only narrative focus but the characters' focus as well. 

### Contents
* Hypothesis
* What is the _Iliad_?
* Themes
* Procedure
* Progress/Results
* Discussion

## Hypothesis

As the greatest Greek warrior Achilles was beholden to many, friend and enemy alike. This makes for a wide variety of perceptions throughout the story. When observed, the data gleaned from the procedure can demonstrate an approximate perception of Achilles as he progresses through the story, and the war itself as he is integral to many of the conflicts. My prediction is that the more that Achilles fights perceptions will begin to skew in a less positive and more negative light as the horror of war and killing is regarded. 


## What is the _Iliad_?

The Iliad is an Ancient Greek epic poem written in dactylic hexameter, dated to 1260 – 1180 BC. It is set during the ten year siege of Troy (Ilium) by a coalition of Greek states under Agamemnon, King of Mycenae. The story is set around Achilles chafing under the authority of Agamemnon as both characters clash in their competing concepts of the good- Agamemnon seeks self-validation through sovereignty while Achilles through action. 


## Themes

The Iliad portrays its characters grappling with several themes throughout, themes that can be indicative of traditional Greek hero values. It portrays Fate, Pride, Wrath, but most importantly kleos (κλεος, “glory”) and nostos (νοστος, “homestead”). These are the two motivators for Greek warriors but Achilles must choose between them. If he participates in battle and earns kleos, it will eventually grant him kleos aphthiton (“imperishable glory”), which for the Greeks is akin to immortality (status of the archetype). Nostos represents the peace that warriors return to, it too is a reward but it naturally requires them to live without war, which becomes more difficult as their lives become increasingly defined by battle. 



## Procedure

The Iliad was downloaded from the Perseus Project3 in XML. It was separated into its 24 books and examined with a program written in python script that utilized a Natural Language Processor. The program identified all sentences that mentioned Achilles and compared the adjectives associated with him to a list of positive and a list of negative ones. If the adjective matched any of the words in either list it was counted as either a positive or negative occurrence. For each book the program returned a total for positive and negative adjectives, which can then be subject to interpretation. 

Positive = ['valiant', 'brilliant', 'swift-footed', 'glorious', 'great-hearted', 'godlike', 'godly', 'fair', 'great']

Negative = ['perish', 'perished', 'fatal', 'distressed', 'bitter', 'hollow', 'dead', 'evil']



## Results

While they almost never surpassed the positive descriptors, the negative adjectives describing Achilles gradually increased as the Iliad progressed. Achilles remained an admired character throughout but his more infamous nature was revealed in his plot line. Significant data points (n.b. Fig. 1) observed were found to be consistent with events in the plot. 


![Achilles Results](https://github.com/amkaminski/PersonalProjects-Logos-Endiathetos-/blob/master/Illiad_Reader/AchillesReader_Results%20(2).PNG)

Figure 1: My attempt to make the data activity as distinct as possible

### Significant Activity

+ **Point 1, Positive Spike**: Achilles pressures Agamemnon to return a captive Trojan girl to alleviate a plague caused by Apollo, whom she worships. After nine days Agamemnon relents and returns his captive but not without exacting a toll on Achilles by demanding his own captive, Briseis, as compensation.

**Note:** 'Captive' in this case meant a human spoil of war, functionally a slave. Many became laborers, concubines or even bore children. They took care of the Soldiers' "home away from home", a social norm even if the Soldier was already married (short attention spans combined with privilege and extreme stress I guess).

+ **Point 16, Positive Spike:** For Agamemnon’s slight, Achilles had declared that he and his warriors would no longer participate in the conflicts. When the Trojans attacked their victory was almost assured until Patroclus (Achilles' cousin, mentee and in all likelihood some form of lover given the normalized practice of pederasty) led a rallying Greek force wearing Achilles’ armor- which may be cause for a margin of error, certain words may have been in reference to Patroclus in Achilles’ armor, not Achilles himself.

+ **Point 17, Positive Dip/Negative Spike:** Hector removes Achilles’ armor from Patroclus and fighting develops around his body.

+ **Point 20, Positive Spike:** After learning of the death of his cousin Achilles rides into battle and slays many Trojans. Agamemnon returns Briseis to him but he is indifferent now. 

+ **Point 22, Positive Dip/Negative Spike:** Achilles kills Hector in single combat and then dishonors his corpse by tying it to his chariot and dragging it behind him. 

+ **Point 24, Positive Spike/Negative Spike:** Achilles continues to abuse Hector’s body. Priam, the King of Troy, comes to him in secret and begs for the body of his son so that he may receive proper burial rites. Achilles is moved to tears, letting go of his anger he agrees and allows Priam to take Hector’s body. 



## Discussion

I was able to prove that the frequency of negative words increased over the course of the Iliad, but they did not surpass the positive words (save books 4 and 5). The growth in negative words reveals growing discontent with Achilles and the Trojan War, while his feats and prowess earn him greater renown, even at his lowest moment (Book 22).

**Reflection:** There is definitely room for improvement and capability for producing more accurate data, this IS my work as a fledgling coder and classicist but I stand by it regardless- 

+ The binary nature of the descriptors selected and their use may not be truly indicative of how people felt about Achilles or how his actions were perceived. The project would benefit from more categories of terms centered around specific themes for a more complete analysis and more robust lists at that. 

+ Instead of breaking it down by books it might be illuminating to mark stages in terms of narrative events.


