###Welcome to the DFLocalizationTool wiki!

####Some Instructions:

* Pick file **'Dwarf Fortress.exe'** to find path base.
* Choose a language/codepage to be used in translation.

![Basic](http://s20.postimg.org/6d2t0gwd9/DFLocalization_Tool_01.jpg) ![Pick File](http://s20.postimg.org/p8354mlst/DFLocalization_Tool_02.jpg)

* Program will create a folder **'Localization'** in path base. All the stuff will be there.

![Folder Localization](http://s20.postimg.org/3nbum8t7h/DFLocalization_Tool_03.jpg) ![Folders](http://s20.postimg.org/pb0swotlp/DFLocalization_Tool_04.jpg)

-

* **To Translate Files**,
  * put on folder **'Translations'** the PO Files, like downloaded from [Transifex - Dwarf Fortress](https://www.transifex.com/dwarf-fortress-translation/dwarf-fortress/dashboard/) (only plain texts)

![Folders](http://s20.postimg.org/q33gvvxst/DFLocalization_Tool_06.jpg)

![Folders](http://s20.postimg.org/ak60yrpi5/DFLocalization_Tool_07.jpg)

  * press button and wait all process

![Folders](http://s20.postimg.org/spo19xvbx/DFLocalization_Tool_08.jpg)

  * localized files will be in folder **'Localized'**

![Folders](http://s20.postimg.org/997x15plp/DFLocalization_Tool_09.jpg)

  * just copy and paste to path base and/or saved games, recommended make backups before copy/paste
  * if you cancel or want a new localization, delete folder **'Localized'** and repeat the process

-

* **To Create PO Files**, if necessary any update.
  * put on folder 'PO' the original file names that want get words/lines to be translated

![Folders](http://s20.postimg.org/cu3skdu59/DFLocalization_Tool_10.jpg)

  * press button and wait all process
  * this action will result in a Plain Text with coded texts, in same folder

![Folders](http://s20.postimg.org/xs9yigtzx/DFLocalization_Tool_11.jpg)

* Understand the Codes of PO Files:

  * **#:** _filename.txt_ **:** _lines where are found_
  * **msgctxt** "_Top Item Text_"
  * **msgid** "_Original Text_"
  * **msgstr** "_Translated Text_"
  * **codeIN:** "_Code page of original file_"