## Corpus

A (*temporal*) [Corpus](#corpus) is a collection of [Document](#document)s.

A [Corpus](#corpus) has a [Vocabulary](#vocabulary).

### Operations

A **Time-Snapshot-View** of a *temporal* [Coprus](#corpus) can be requested. It consists of only those [Revision](#revision)s that are the most up to date ones at a specified *point in time*. The result is a *non-temporal* [Corpus](#corpus).

A **Time-Slotted-View**  of a *temporal* [Corpus](#corpus) can be requested. It consists of all [Document](#document)s of the original corpus, but with at most one revision per specified *time slot*. Other revisions are removed/merged/etc.
* Alternative: Given a list of timestamps. The **Time-Slotted-View** is a collection of **Time-Snapshot-Views** at the timestamps from that given list.

A **Time-Interval-View** of a *temporal* [Corpus](#corpus) can be requested. It contains only those [Revision](#revision)s whose **timestamp** lies in a specified *time slot*. Other revisions are *removed*.

A **Vocabulary-Limited-View** of a [Corpus](#corpus) can be requested. It consists of all [Document](#document)s and [Revision](#revisions) as the original one, but with all words that do not occur inside a specified *limited vocabulary* being mapped to the *unknown word*.

## Document

A [Document](#document) has [Revision](#revision)s. For most corpora (especially all *non-temporal* ones) each document has only one revision. 

## Revision

A [Revision](#revision) contains the **text** of a [Document](#document) at a certain point in time.

A [Revision](#revision) has a **timestamp** specifying the time at which it was created. For *non-temporal* corpora this timestamp is *undefined* and the [Revision](#revision) is always seen as the current state of the assigned [Document](#document), because for *non-temporal* corpora it must be the only one.

## Vocabulary

A [Vocabulary](#vocabulary) is a collection of all **word**s that occur inside a [Corpus](#corpus).

Each **word** is mapped to an *identifier*. Each identifier must be unique for all **word**s in a [Corpus](#corpus).

## Open Questions

* Corpus content definitely should not *only* be stored as plain text, but rather as a list of word ids (i.e. in *tokenized* form). However this is only possible once the text has been *preprocessed*.

* We need to define a data flow for text *preprocessing*, i.e. taking raw text and transforming it into a stream of words. This is not the same for each corpus and we probably want to offer a range of options (think stemming, removing markup, etc.). Also it is not clear yet whether preprocessing happens only from raw text input or whether a [Corpus](#corpus) can be transformed after its creation.

* How is [Revision](#revision) **text** stored? As a *literal* or as a *diff* from the last [Revision](#revision)?

* How are [Vocabulary](#vocabulary) *word identifiers* stored? As a fixed-with bit integer or as something more dynamic? What bit-width is enough?

* How do we embed **Meta-Information** (e.g. *authorship*, *namespace*, etc.)? I imagine trying to preserve the absolute state of the corpus source entails replicating its structure, which might be too much word / impossible for arbitrary corpora. Is it enough to have string-value pairs for each entity ([Corpus](#corpus), [Revision](#revision), ...)?

  * In this document the meta information **time** has a special position because of its relevance. I can imagine given other meta information equal consideration should there be a use case.

* We should separate API and data structures but compressed storage and encoding like Fano Code's might make a lot of sense