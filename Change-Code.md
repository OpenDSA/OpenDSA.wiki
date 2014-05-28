This page explains how one controls changing the programming language that is displayed in code snippets.
If you want to change the natural language used for the text, see [Translating OpenDSA](https://github.com/OpenDSA/OpenDSA/wiki/Translating-OpenDSA).

##Where the files live

Code examples can appear in OpenDSA modules or in OpenDSA AVs and exercises. But first, you have to have the relevant code examples available. These should appear in some file within `~OpenDSA/SourceCode/<codelang>`. Within that directory, there might be subdirectories that divide the contents by topic. The file itself can contain both portions of code that is displayed, and portions that is not displayed. This allows a developer to create executable programs for testing purposes, but only display the parts that are pedagogically useful.

##Code displayed in eTextbook instances

The default coding language used by a textbook instance is controlled by the `code_lang` setting in an OpenDSA configuration file. See the OpenDSA User's Manual for details.

##Code displayed in an AV or exercise

The coding language used in an AV or exercise is controlled by a URL parameter such as `JXOP-code=processing`. For instance the code language of the insertion sort visualization can be changed to C++ with the parameter `JXOP-code=c++`. [OpenDSA/AV/Sorting/InsertionSortAV.html?JXOP-code=c++](http://algoviz.org/OpenDSA/dev/OpenDSA/AV/Sorting/InsertionSortAV.html?JXOP-code=c++)