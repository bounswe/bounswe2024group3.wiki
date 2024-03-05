### Here we have our research based on the given keyboards in the domain of developing an semantic browse and search application: 
Wikidata, Linked Data, SPARQL semantic queries, Wikidata API --- Learn and experiment. Put specific queries and responses in your Wiki under "research".

Mobile application development

Web application development

Application Programming Interface (API) use and development
# Wikidata
In their own words, 

**Wikidata is a free, collaborative, multilingual, secondary knowledge base, collecting structured data to provide support for Wikipedia, Wikimedia Commons, the other wikis of the Wikimedia movement, and anyone in the world.**

*  ##  Well, how does it work?
Wikidata consists of items each one having a label, a description and any number of [aliases](https://www.wikidata.org/wiki/Special:MyLanguage/Help:Aliases).

[Statements](https://www.wikidata.org/wiki/Special:MyLanguage/Help:Statements) describe detailed characteristics of an Item and consist of a [property](https://www.wikidata.org/wiki/Special:MyLanguage/Help:Properties) and a [value](https://www.wikidata.org/wiki/Special:MyLanguage/Help:Statements#Values).


Item | Property | Value
-- | -- | --
Q42 | P69 | Q691283
Douglas Adams | educated at | St John's College

For a person, you can add a property to specify where they were educated, by specifying a value for a school. For buildings, you can assign geographic coordinates properties by specifying longitude and latitude values. Properties can also link to external databases. A property that links an item to an external database, such as an authority control database used by libraries and archives, is called an identifier.

### Glossary

**Item**: In Wikidata, [items](https://www.wikidata.org/wiki/Wikidata:Glossary#Item) are used to represent all the things in human knowledge, including topics, concepts, and objects. For example, the "1988 Summer Olympics", "love", "Elvis Presley", and "gorilla" are all items in Wikidata.

**Label**: The [label](https://www.wikidata.org/wiki/Help:Label) is the most common name that the item would be known by. It does not need to be unique, in that multiple items can have the same label, however no two items may have both the same label and the same description.

**Description**: The description on a Wikidata entry is a short phrase designed to disambiguate items with the same or similar labels. A [description](https://www.wikidata.org/wiki/Wikidata:Glossary#Description) does not need to be unique; multiple items can have the same description, however no two items can have both the same label and the same description.

**Alias**: [Aliases](https://www.wikidata.org/wiki/Help:Aliases) are alternative names for items that are placed in the Also known as column of the table on top of every Wikidata item page.

*  ##  How to work with it?

There are a number of ways to access Wikidata using built-in tools, external tools, or programming interfaces.

* [Wikidata Query](https://query.wikidata.org/) looks like a potential [tool](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Tools) to explore Wikidata items. The tools page has an extensive list of interesting projects to explore.

![image](https://github.com/bounswe/bounswe2024group3/assets/65054425/88166d1e-73fe-49a3-95c8-4646c7c40cbb)

* One can (retrieve all data programmatically) [use different APIs and service](https://www.wikidata.org/wiki/Special:MyLanguage/Wikidata:Data_access).