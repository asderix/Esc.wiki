# Welcome to the ESC wiki!

## Roadmap

### Release 3.4.0 - Ceased
* This software library is no longer being developed.

## Release Notes
### Release 3.3.0
* Add new function to check if a string contains letters from more than one alphabet.
* Add handling for special Whitespaces
* Add new name similaritiy entries
* Add new test cases

### Release 3.2.0
Comprehensive release. Includes the following:
* New Gemini API client for LLM actions.
* +8000 new entries in the similarity db.
* +80 new test cases.
* New edit distance implementation.
* New and changed rules for text standardization.
* Diverse fixes in Regex stuff.
* Add full licenses and notices in accordance with Apache 2 requirements.
* Update to Scala 3.8.1
* Update dependencies.

### Release 3.1.0
* This release introduce local LLM capabilities to transliterate complex scripts like chinese and arabic in a good way. Also provide experimental functions to explain and assess a match.
* Further more some normalization rules are added.

### Release 3.0.0
* New feature transliterator.
* Many smaller improvements.
* Dependency updates.

### Release 2.5.0
* Dependency updates.

### Release 2.5.0
* Dependency updates.
* Includes refactoring of Lucene API.
* Includes refactoring of the Edit Distance implementation (:/ Operator is deprecated in Scala 3).

### Release 2.4.0
* Dependency updates.

### Release 2.3.0
* Dependency updates.

### Release 2.2.0
* Extension of the index factory with methods that can be used to create or open an index with a Lucene directory. This allows you to use your own implementation of Directory via the index factory.
* Upgrade to Scala 3.4.0.
* Update the dependencies to the newest version.

### Release 2.1.0
* New function for adding own name similarities.

### Release 2.0.1
Improvements:
* Improving the recognition and matching of countries.
* Improvement of the IR search with an address. Alternative spellings and abbreviations etc. are now also found.
* Refactoring: The implicits were rewritten to the new Scala 3 standard with extension.

### Release 2.0.0
Upgrade to Scala 3.

### Release 1.1.0
New address search. The new function findByAddress let's you search the indexed persons and entities with an address block.

### Release 1.0.5
This release just added the newest possible lucene dependency and Scala 2.13.12. Internally the assembly build configuration was updated.

### Release 1.0.4
This release just added the newest possible lucene dependency and Scala 2.13.8.

### Release 1.0.3
This release includes statistic information about the index (number of documents an load time). And some small changes in the name database.

### Release 1.0.2
This release includes the following changes:
* Update to Scala 2.13.1 with code changes
* Update lucene dependencies to 8.3.0

### Release 1.0.1
This release includes the following changes:
* Considers abbreviations with one letter (B. = Bernhard), configurable
* Some new Thai and Englisch nicknames/shortnames
* Documentation improvement (ScalaDoc)
* New test cases for the new abbreviation feature

### Release 1.0.0
The very first release. Including the following features:
* Name normalization
* Name similarity
* Name indexing
* Name searching with secondary criteria (dob, countries)
