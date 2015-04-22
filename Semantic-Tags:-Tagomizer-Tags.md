## Definitions
### Semantic Tag --> Tagomizer Tag
Technically speaking, the term _Semantic Tag_ is already known in terms of HTML tags with [meaning](http://en.wikipedia.org/wiki/Semantic_HTML). Our use is similar except we are talking about tags, equivalent to hash tags, placed on bookmarks. Therefore, a **Tagomizer Tag** is a member of one or more _vocabularies_; it comes with a _definition_. Tagomizer Tags are drawn from ontologies created by various communities of practice, such as climate, biomedicine, health, and others. That collection is extended through _crowd curation_.

**Implementation**
Tags are implemented as topics in the topic map. They are presented just as a wiki topic is presented. In fact, Tagomizer will use the wiki app's codebase for its semantic tags.

### Vocabulary
We imagine a collection of vocabularies, that is terms used by different communities of practice. Those terms are drawn from a community's vocabulary, typically codified in an ontology document which is published; not all communities have published ontologies, in which case, indexes from text books can serve the purpose of proposed terms, with definitions found in the books.  Tagomizer will provide such a collection.

Vocabularies are extensible; through crowd-curation, new terms, indeed, new vocabularies can be proposed, debated, and codified into tags for the system.

**Implementation**
A vocabulary is an individual element. This implies that vocabularies are collected in a list structure, perhaps in alphabetical order.

At the same time, some vocabularies might emerge as sub-vocabularies to larger domains of discourse; this implies that each vocabulary in the list could be a root of a tree-structured collection of vocabularies; a parent-child structure grows from that.

### Definition
Typically, a short statement, such as the typical introductory material found in many Wikipedia topics, which defines the term used as a tag.

### Crowd Curation
This is a process. It follows roughly these steps:
1. Someone proposes a new term for a given vocabulary, or a new vocabulary. Proposals are made as Blog posts.
2. Others begin a _structured conversation_ to debate and refine the term, seeking general agreement. Structured conversations grow with the blog post proposal as the conversation's root node.
3. A final version is then submitted to a qualified member of the community, typically with Admin or related credentials.
4. The new Tag is then created; it will then appear in the available tags during bookmarking processes.

### Structured Conversation
Given some tree root node, a Tag Proposal in this case, there are these acts which can be performed within a conversation starting with that root node:
* Ask questions (one question per node)
* Answer questions (one answer per node)
* Make claims (one topic per node)
* Agree with claims (one agreement per node)
* Provide evidence for any claim or argument (one piece of evidence per node)
* Challenge (disagree) with a claim or answer, or agreement or evidence (one per node)
* Strike a conclusion (one conclusion per conversation)

**Implementation**
Structured conversations exist as the conversation app. They are tree structured, and supports of [Issue-based Information Systems](http://en.wikipedia.org/wiki/Issue-Based_Information_System).