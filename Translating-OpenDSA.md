The purpose of this page is to provide information about how (human language) translating should be done in the OpenDSA project. For information on how to change between programming languages in displayed program listings, see the `changing code <https://github.com/OpenDSA/OpenDSA/wiki/Change-Code>`_ page.

##General
The OpenDSA project uses [ISO 639-1](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) two-letter language codes to manage translations.

##Translating Chapters
The text for the text books can be found in the [OpenDSA/RST](https://github.com/OpenDSA/OpenDSA/tree/master/RST) folder. The OpenDSA/RST folder contains folders for different (human) languages. For instance, [OpenDSA/RST/en](https://github.com/OpenDSA/OpenDSA/tree/master/RST/en), where "en" is the [ISO 639-1](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language code for English. Each language folder contains folders for different chapters and each chapter folder contains [reStructuredText](http://en.wikipedia.org/wiki/ReStructuredText) files for modules in the chapter.

You generate a book instance in a particular language

##Translating Algorithm Visualizations
The algorithm visualizations (AVs) are located in a category folder inside the [OpenDSA/AV](https://github.com/OpenDSA/OpenDSA/tree/master/AV) folder. For instance, the proficiency exercise for mergesort can be found at [OpenDSA/AV/Sorting/mergesortPRO.html](https://github.com/OpenDSA/OpenDSA/blob/master/AV/Sorting/mergesortPRO.html). The translation for an AV is located in a JSON file with the same name as the AV. The translations for the mergesort exercise are located at [OpenDSA/AV/Sorting/mergesortPRO.json](https://github.com/OpenDSA/OpenDSA/blob/master/AV/Sorting/mergesortPRO.json).

In addition to the AV text, the AV framework, JSAV, has some strings that need to be translated. The translation file for JSAV can be found [here](https://github.com/vkaravir/JSAV/blob/master/src/translations.js).