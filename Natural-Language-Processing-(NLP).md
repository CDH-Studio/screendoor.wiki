# How does ScreenDoor's NLP work?

ScreenDoor's NLP uses spaCy, an open source Python library that allows for easily modifiable and extensible NLP programs. This was the reasoning behind using spaCy over alternative NLP frameworks. While NLTK is well-established, its intended users are people already familiar with the linguistic concepts. StanfordNLP, while the best performing in terms of the test answers provided to it, was the most obtuse of the three, and it was not realistic to use in our environment.

spaCy comes pre-packaged with three trained English models, all trained on the OntoNotes corpus, containing roughly 1.5 million words total. These models differ in their size; the small model is 10MB, the medium model is 91MB, and the large is 788MB. While using larger models increases the accuracy of all facets of its analysis, it also comes with a significant performance hit. For the relatively simple use-case of ScreenDoor, the small model was sufficient, and adding additional performance costs was not desirable.

# What does ScreenDoor use NLP for?

ScreenDoor uses NLP to generate its "extracts", snippets of relevant data extracted from longer text. These extracts are intended to filter the "noise" of an applicant's answer, returning the most relevant pieces of information as concerns an applicant's qualifications. The goal is to allow a user to rely as much as possible on extracts when evaluating a candidate's responses. Extracts are divided into two types, "when," and "how" extracts.

## "When" extracts
A "when" extract is either a date or date range, during which an applicant accomplished a task, worked in a position, acquired a skill, or indicated some other relevant experience. This type of extract is split into two parts: the date(range) identification, and the context construction. Take this example sentence written by a job applicant:

`Between July 2015 - March 2018, I was working on ScreenDoor.`

In this example, the date would be identified as `Between July 2015 - March 2018`, with the context of this being `working on ScreenDoor`. This is similar to a relationship extraction, albeit without knowing what the relationship is, or even what it could be.

## "How" extracts
A "how" extract is defined as a specific action, duty, or task an applicant described themselves doing. This extract attempts to atomize its information as much as possible, such that the minimum amount of information is returned, to minimize noise. For example:

`I was working on ScreenDoor, as well as working on things besides ScreenDoor.`

This sentence should only return `was working on a ScreenDoor` as an extract. While the latter half of the sentence could be a valid experience, it should be returned as a separate extract if that is the case.

## Qualifiers

Qualifiers attempt to evaluate whether an applicant has met a specific time requirement in a question. For instance, a question may define that "significant" experience in a particular field or with a particular skill means at least five years, or may say that the experience must have been within the past six months. "When" extracts are used to compare the dates and date ranges specified by the applicant against the question requirements, and results in a value of "passed," "failed," or "undetermined."

### Significance

A significance date qualifier checks for a duration of experience that meets or exceeds a certain threshold. For example:

`Do you have over 3 years of experience screening applicants with ScreenDoor?`

Would be considered to have a significance qualifier of 3 years.

### Recency

A recency qualifier checks for experience that lies within a certain date range. For example:

`Have you used ScreenDoor to screen applicants within the last 6 months?`

Would be considered to have a recency qualifier of 6 months.

# Why not use a custom model?

One question was raised during ScreenDoor's development: rather than use a pre-trained model, not specifically designed for ScreenDoor's use case, why not train a new model? Barring that, why not explore spaCy's options for model retraining? There are several reasons why this avenue was not explored.

Firstly, the corpus on which spaCy's model is trained (OntoNotes), contains nearly 1.5 million words total. To get close to the performance of SpaCy's model, a custom model would require a similar amount of data. Amassing a comparable amount of annotated data in the nearly four-month time-frame of the project was not feasible.

Secondly, an NLP model works on the level of sentences, and the information it outputs is the structural/semantic information of that sentence. To fully train a complete model would involve generating hundreds of test sentences, along with the breakdown of each word, in terms of its part of speech, lemma, relation to other words in the sentence, whether it belongs to a named entity, etc.

Both of these issues meant that training a model was not feasible for a small-scope NLP program such as ScreenDoor. Additionally, adding new training values to the model was not feasible for the same reasons. 

Note: spaCy's model retraining _does_ allow for specific aspects of the analysis to be retrained. For example, retraining the named entity recognition would only require annotation of the named entities within a sentence. However, this does not solve the issue of effective retraining requiring hundreds of test cases. The volume required was the main inhibitor for our team.

## The alternative

SpaCy was chosen as the NLP engine for ScreenDoor due primarily to its ease of extensibility. The major source of this extensibility used for the project was spaCy Entity Ruler, which allowed for modifications of the "pipeline." The standard spaCy pipeline can be visualized in the following way:

![SpaCy's pipeline](https://d33wubrfki0l68.cloudfront.net/16b2ccafeefd6d547171afa23f9ac62f159e353d/48b91/pipeline-7a14d4edd18f3edfee8f34393bff2992.svg)

SpaCy supports the creation and modification of new pipeline objects that can add or modify attributes on the end result. Most importantly, these pipelines can be added anywhere in the process, and given any priority. Moreover, pipeline components later in the pipe can freely use information from the earlier components to build their information. This allows for the creation of an entity ruler, running after the part of speech tagger and the named entity recognizer, to use the parts of speech and generated entities to create new entities, which spaCy respects over those it already created. For example:

```
{'label': 'DATE RANGE', 'pattern': [
     {'LOWER': 'between', 'OP': '?'},
     {'ENT_TYPE': 'DATE', 'OP': '+'},
     {'LOWER': 'and'},
     {'ENT_TYPE': 'DATE', 'OP': '+'}
]}
```

The object above creates a new named entity with the label DATE RANGE, defined as an optional term 'between', followed by any number of Dates, the word and, and any number of Dates. Using this as an example, the string 'Between October 2015 and July 2019', which normally gets identified as two entities (October 2015, July 2019) would instead return a single 'date range' entity: 'between October 2015 and July 2019'. Any further pipeline components using any named entities would respect this new 'date range', as though it were always there.

### Why the entity ruler is needed

The entity ruler allows for the date identification to function according to ScreenDoor's needs. This is for two reasons, both of them important. Firstly, it allows for fixing of any faulty date formats that spaCy does not recognize "out of the box." Dates such as `Apr. 2015 ~ Feb. 2019` (the ~ (tilde) character has no grammatical meaning in English), `since 2011' (to be interpreted as '2011 to present'), and `09/2015-10/2016` (meant as 'September 2015 to October 2015') are just a few examples of the problematic date entities that spaCy does not catch by default.

Secondly, it allows for durations (as mentioned in the above section), to be identified as single entities rather than two distinct entities. This is crucial to both the understanding of the extracts (as an applicant writing, say 2011-2015, intends for that to be interpreted as a single _duration_ rather than two _bounds_), as well as determining the efficacy qualifier logic, which attempts to determine how much experience an applicant has in total. While durations can be determined and added/subtracted from each other, individual dates do not give that information.

# Specific pitfalls

NLP is a difficult process to build around, due to both to the complexity of the model and the variance in the data. Due to the nature of English and how spaCy handles certain situations, there are several considerations that needed to be made for specific situations or issues.

## Newlines and lists

As previously mentioned, SpaCy works on the level of _sentences_. While it works well with sentences, it also means that it has difficulty handling things that are not sentences. Consider the following:

```
2013-2015:
-Worked on ScreenDoor
-Made screening board reports
-Hired recruits to my team

2016-2017:
...
```

The important nuance here is that _new lines are not sentence terminators_. The other important nuance is that _newlines don't make sense as sentence terminators_ (as much as it would simplify things). The only ways to terminate a sentence are . ! and ?. Thus, the following example would be parsed as `... 2013-2015: -Worked on ScreenDoor -Made screening board reports -Hired recruits to my team 2016-2017: ...`, in one single sentence. Evidently, this is not what the applicant intends for the answer to be interpreted as. It would be more realistic that the answer would be interpreted as the following:

```
2013-2015:
-Worked on ScreenDoor,
-Made screening board reports,
-Hired recruits to my team.

2016-2017:
...
```

Such that each bullet pointed list element would be interpreted as a single sentence/unit. This means that, in order for the NLP to function properly, the answer must first be stripped of all its newline characters, and replaced with the punctuation characters needed for the answer to be interpreted by the NLP model as it was intended to be read by human eyes.

Note: new line characters are not preserved in extracts, as occasionally the NLP model gets tripped up with the presence of white space at the start/end of sentences. While this caused some issues with making links between the NLP extracts and where they originated in the original text, it was needed for the NLP system to become functional.

## Date ambiguity

Consider the following dates:

```
For 2 years
Between 2013-2015
Between July 2013 - July 2015
```

At first, it seems that these dates provide the same information: a range of 2 years. However, there are important differences to be made between these dates. The first date, '2 years', is inadmissible due to not being able to veritably determine when those two years happened. For recency qualifiers, the statement '2 years' is meaningless. For significance qualifiers, if an applicant peppers their statement with dates such as '2 years', '5 years', etc., it is then impossible to determine the exact number of years that applicant possesses. Would it be seven years, or would it be anywhere from five to seven years, depending on when those experiences might overlap? If so, how does those dates relate to dates that can be quantified?

Dates following the style of `2013-2015` have a similar inherent issue in that they are ambiguous. At first, it seems apparent that this date means two years. However, it is possible that this applicant is referring to `December 2013-January 2015`, which would actually be a period of just over _one_ year. It could also refer to 'January 2013 - December 2015', which would actually be a period of just under _three_ years. What would be the correct interpretation, if any?

Currently, ScreenDoor tosses out any `2 years` styled dates, which cannot be linked to any specific date months. Dates that only mention years are taken as they are logically parsed (in the above example, 2 years), despite the ambiguity that can arise. Testing has shown only a handful of cases where this line causes false negatives, but custom logic would need to be appended to the qualifier logic if it becomes more common.

## Subject identification

Consider the following four extracts - two "when," and two "how":

```
In 2010, I started using ScreenDoor after it was adopted by my company.
In 2010, my company officially adopted and starting using ScreenDoor.
I used ScreenDoor for screening applicants.
My team used ScreenDoor for screening applicants.
```

Recall that the goal of the NLP processing is to only return the information that a manager would be looking for in an answer. The criteria that comprises that information is restricted to only information that can be veritably linked to actions/experiences to the _applicant_. In other words, somebody stating `my team did this` would not be permissible, as it is not clear what role the applicant played. Similarly, stating `my company did this` is not direct enough, despite the applicant most likely being a part of that statement, and intending it to be interpreted as such.

This is the root cause for the subject identification functions, which attempt to filter out any cases of subjects that do not refer to the applicant themselves. While on the surface, this is a benign process (use NLP to identify the subject of the sentence, determine if it meets specific criteria), this introduces a large issue that could not easily be solved with ScreenDoor's relatively simple NLP setup. Consider the following:

```
2013-2015:
-Worked on ScreenDoor.
-Made screening board reports.
-Hired recruits to my team.
```

This is a case of what was internally referred to as a "implied subject", common with list structures like the above. In cases like these, there is no subject evident in the sentences the applicant creates. While in certain situations it would potentially be possible to derive a subject from earlier in the sentence, entire answers often took the form of these bullet points. In these cases, no subject could be determined, and the NLP processing must as a result start making judgement calls.

In cases like these, should the NLP adopt a [open-world assumption](https://en.wikipedia.org/wiki/Open-world_assumption) (if no subject is identified, the subject must be referring to themselves), or a [closed-world assumption](https://en.wikipedia.org/wiki/Closed-world_assumption) (if no subject is identified, the answer is impermissible)? In its current form, ScreenDoor is adopting an open-world belief, but there is no guarantee that either approach to subject identification is superior than the other. It may be the case as well that this problem is unsolvable with ScreenDoor's current approach.