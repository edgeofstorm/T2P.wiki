Text-to-Pictogram Summarization for
Augmentative and Alternative Communication

 
Enes Hakkı Ekinci,Hakan Çalışkan, Onur Enüstün
Department of Computer Engineering
İstanbul Kültür Üniversity
İstanbul, Turkey
1401020042@stu.iku.edu.tr, 1401020060@stu.iku.edu.tr, 1501025004@stu.iku.edu.tr



 
Abstract— People with intellectual and developmental disabilities have difficulty in communicating. The aim of the project is to make people's lives easier by enabling them to communicate more effectively with their environment. We examine sentences on children’s book with the Turkish language, a morphological rich language. The main function of our project is to translate Turkish texts into corresponding pictographs. The methods that we used consists of syntax analysis tool, linking structure that links pictograms to database, pictogram selecting structure and morphological analysis tool.

I.	INTRODUCTION 

Many people suffer from language disorders that affect their communicative capabilities. Augmentative and alternative communication devices assist learning process through graphical representation of common words. In this study, a complete text-to-pictogram (or speech to pictogram) system will be developed which is able to simplify complex texts and ease its comprehension with pictograms. To achieve this, content words and important actions in Turkish must be determined. Several pictogram databases (Sclera/Beta) in varying detail must be utilized and map with the content words in database. Developed system will provide two-way conversion from pictogram to text / text to pictogram. The system will be supported using Natural Language Processing (NLP) tasks based on lexical and syntax analysis of Turkish.
The purpose of the project is allowing people with cognitive disabilities that limit their communicative capabilities. We believe that our application can increase quality of their lives. Our project focus on socialization of people with communicative and Intellectual or Developmental Disabilities (IDD) that knows Turkish language. In a few words, we developed a software application that translate Turkish sentences to special images called pictogram. We did research and studied on Turkish grammar and implemented this grammar in software application.


II.	RELATED WORK

 The implementation of NLP in various areas can't be ignored. This main aim of this project is allowing people with cognitive disabilities to use the internet can increase their quality of life. Augmentative and Alternative Communication (AAC) assists people with severe communication disabilities to be more socially active in interpersonal interaction, learning, education, community activities, employment, volunteering, and care management.

Only few works related to the task of translating texts for pictographic communication can be found in the literature. One of the most related work for our project is [1] Linking Pictographs to SynSets Sclera2Cornetto. This document is about a resource linking the Sclera pictographs to synonym sets in lexical-semantic database (Cornetto) which is linked to the EuroWordNet [2] consisting of 118 000 synonym sets (SynSets) which are linked to each other through several relationships such as hyponymy, meronymy, and antonymy.

         Sclera [1] is a large set of mainly black-and-white pictographs. Usually these were used as directives, just like the pictographs we are come across with in everyday life (figure 1 [1]). When people are not able to write and/or read ﬂuently, pictographs may provide a solution. Therefore, schools and institutes for people with IDD have since long been using pictographs to guide them.

The subset of 5710 Sclera pictographs have manually linked to Cornetto SynSets in Scleara2Cornetto study. We translate the most usable pictographs and then we automatically linked the subset of Sclera pictographs to our exclusive SynSets. A tool was built which took each Sclera pictograph and checked the Cornetto database to see whether there was an entry with the same name as the ﬁlename (without the .png extension). We built the similar tool which appropriate for structure of our project. This pictograph sometimes explains complex concepts, they can be linked to one or two more SynSets defining that their meaning combines the meanings of the SynSets. In these cases, they have identiﬁed one of the SynSets as the head SynSet, indicating that the other linked SynSets are in some kind of dependency relation with the head SynSet. 

The first step that they apply for input text is tokenization, splitting of all the punctuation signs from the words, apart from the hyphen/dash and the apostrophe, using a rule-based tokenizer. The next step concerns word-based spelling correction, as a lot of the messages contain spelling mistakes. Then they apply part-of-speech (POS) tagging. Then they apply lemmatization. Apart from the lexicon lookup procedure, we have implemented a rule-based lemmatize that uses the token and part-of-speech tag as input and returns the lemma.

Translating into pictograms the pictographs that are linked to one and only one SynSet, which called the sclera_single pictographs. Secondly, they have the pictographs that represent a more complex concept than a single SynSet, and these pictographs have been linked to two or more SynSets. For each of these complex SynSets they consider one of the SynSets as the head SynSet, and the rest as dependents.

One of the convenient studies is called Turkish Morphology [3]. That is an informal document about morphological features of Turkish from a viewpoint of a software developer. That document is written with the intention of assisting the development of a morphological analyzer.

We used the study for learning morphological features of Turkish and we built the tools according to this information. This document contains phonological and lexical rules and exceptions for Turkish language. However, the document covers POS information and many types of suffixes and prefixes information for developing our tools and database features besides, we used the Turkish NLP tools called Zemberek [4].

We study the WordNet for Turkish document [5] for use and understand the Turkish WordNet structure. This document covers a WordNet is a graph data structure where the nodes are word senses with their associated lemmas (and collocations in the case of multiword expressions (MWEs) and edges are semantic relations between the sense pairs. Besides the document explains the NLP, finding the words that share a sense and identifying in which of their senses they mean the same thing is the task of WordNet construction.

Text Simpliﬁcation is the process of transforming existing language text into a new form with aim of reducing their syntactic or lexical complexity while preserving their meaning. The Simpliﬁcation of Turkish Sentences [6] document covers that they take advantage of inﬂectional groups in Turkish and investigate certain types of complex structured sentences. They divide these sentences under three main categories as: 1. Coordinate Sentences, 2. Paratactic Sentences, 3. Subordinating Sentences and each main category also has sub-categories.

The document called Text-to-Pictogram Summarization for Augmentative and Alternative Communication [7] present a novel text-to-pictogram system that aims to support AAC by conveying meaningful information to Spanish-speaking people with language impairments. They retrieve a sequence of representative images for each word or constituent, i.e. group of words that function as a single unit within a hierarchical structure. We figured out that in order to improve understanding, we omit stop words and further process complex text structures according to the document.

The study called PictNet: Semantic Infrastructure for Pictogram Communication [8] is an online pictogram communication system. This study designed for children from any different country by reflecting each user’s cultural background. It was suggested that WordNet, an online lexical reference system, supports most of the new concepts requested by children with keeping its consistency. It was confirmed that findability and scalability are realized by grounding PictNet repository onto WordNet.

III.	METHODOLOGY

       We divided the system 5 parts; Linker, NER, GUI, Morphological Analysis, Pictogram Retriever. Let’s look how are they work;
A.	Linker

       This process provides to access easily pictograms through SynSets. Simply, pictograms name reference to SynSets ID. On related work, they done this with manual work. But, we did with automatically. We decided to retrieve and link pictogram name’s lemma(s) to related all SynSet IDs. Also, for database search, we added lemma and POS to database.
B.	NER

This process provides detection of proper nouns. First, it trains a NER Model using Zemberek [3], to be able to detect proper nouns, using train and dev datasets. After the model is created, it takes sentence as an input then detects proper nouns.
C.	GUI

This process provides simple Gui for user interaction. It takes user input and sends it to other classes. Then, receives the pictogram list and displays it to user
D.	Morphological Analysis

This process provides tagging, lemma extraction and syntax analysis. After retrieving user input, it splits the user input into sentences an analyze each sentence morphologically and extracts lemma and POS of each word, while doing this it also checks for special conditions such as named entities, noun-phrases, null-subject, preposition and postposition and tags them accordingly. Syntax analysis, dependency parser, is only used for detecting subject, to construct a dependency parser, METU Treebank [9-11] and MaltParser [12] and its algorithms [13] is used.
E.	Pictogram Retriever

       This process provides to retrieve related and correct pictograms through tagged and other elements of parameter Morphed List. There is one main function that use utility other functions like lexical search, query builder and combinator, remove Lemma Pos. Because, when everything executes in one function, we prevented multiple opening database connection. Basically, Main function firstly, check elements that are simple. Add the pictogram related element condition. Other tagged ones go to lexical search and database search. Let’s look first main function, after utilities.








IV.	EXPERIMENTAL RESULTS


Total Morphed Words	Sentences	Related	Unrelated	Nothing

532	53	322	72	138

100%	100%	60.52%	13.53%	25.93%

We tried a half of child story “Rapunzel Masalı” for input. We wanted to see how pictograms related and understandable.
•	Related: Acceptable translated pictograms.
•	Unrelated: Non-acceptable translated pictograms.
•	Nothing: Failure in translation.

Startup time is long. It depends on computer but average startup time is 20 seconds.

V.	CONCLUSIONS AND FUTURE WORK

We set out implementation and evaluate Text-to-Pictograph translation system for Turkish language. We did research about grammar of Turkish language and implementation of Turkish grammar in applications. We used Zemberek NLP tools for analyzing the sentence. We figured out that Zemberek tool has many stabile functions and tools, besides for example, disambiguation module selects wrong lemmas (root of the word) which causes many errors in forward sections. We used WordNet Turkish structure and documents and the structure itself is eliminate many problems like finding hypernyms, hyponyms and synonyms of specific words. We see that WordNet Turkish structure are lack of hypernyms, hyponyms, and synonyms in critical words. Also, the structure is poor according to performance standards. We try to go around that problems with using more reliable relations of WordNet Turkish structure. We implemented a morphological analysis because we need to extract lemma(s) and POS tags (provide efficiency and accuracy) from input for us to search in Database thus show the Pictogram(s), result of search, to User.

Future work consists of implementing A* search algorithm (Artificial Intelligence Algorithm) on pictogram search in database for improving accuracy and performance. We may improve this project with translating many more pictographs to Turkish. Also permitted, banned, approval or disapproval pictograms may translate. Syntax analysis for morphological analysis is being developed.

REFERENCES

[1]	Vandeghinste, V., & Schuurman, I. (2014). Linking Pictographs to Synsets: Sclera2Cornetto. In LREC (pp. 3404-3410).

[2]	Vossen, P. J. T. M. (2002). EuroWordNet: general document.

[3]	https://github.com/ahmetaa/zemberek-nlp

[4]	Akın, A. A., & Akın, M. D. (2007). Zemberek, an open source nlp framework for turkic languages. Structure, 10, 1-5.

[5]	Ehsani, R., E. Solak, O. T. Yildiz, "Constructing a WordNet for Turkish Using Manual and Automatic Annotation", ACM Transactions on Asian and Low-Resource Language Information Processing, Vol. 17, No. 3, Article 24, 2018.

[6]	Torunoglu-Selamet, D., Pamay, T., & Eryigit, G. (2016). Simplification of Turkish sentences. In The First International Conference on Turkic Computational Linguistics, ss (pp. 55-59).

[7]	Cabello, L., Lleida, E., Simón, J., Miguel, A., & Ortega, A. (2018). Text-to-Pictogram Summarization for Augmentative and Alternative Communication. Procesamiento del Lenguaje Natural, 61, 15-22.

[8]	Sasmaz, E., R. Ehsani, O. T. Yildiz, "Hypernym extraction from Wikipedia and Wiktionary", Signal Processing and Communication Applications Conference (SIU), Antalya, Turkey, 2017.

[9]	Gülşen Eryiğit, Tugay İlbay, Ozan Arkan Can. Multiword Expressions in Statistical Dependency Parsing, In Proceedings of the Workshop on Statistical Parsing of Morphologically-Rich Languages SPRML at IWPT, Dublin, October 2011.

[10]	Kemal Oflazer, Bilge Say, Dilek Zeynep Hakkani-Tür, Gökhan Tür,"Building a Turkish Treebank", Invited chapter in "Building and Exploiting Syntactically-annotated Corpora", Anne Abeille Editor, Kluwer Academic Publishers, 2003.

[11]	Nart B. Atalay, Kemal Oflazer, Bilge Say, "The Annotation Process in the Turkish Treebank", in 

[12]	Joakim Nivre and Johan Hall and Jens Nilsson, MaltParser: A data-driven parser-generator for dependency parsing, In Proc. of LREC-2006, 2006, 2216—2219

[13]	Nivre, J. (2003). An Efficient Algorithm for Projective Dependency Parsing. In Proceedings of the 8th International Workshop on Parsing Technologies (IWPT 03), Nancy, France, 23-25 April 2003, pp. 149-160.
 

