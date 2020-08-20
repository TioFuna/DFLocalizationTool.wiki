### Welcome to the DFLocalizationTool wiki!

#### Requeriments:

* Java installed or install it ([JAVA](https://www.java.com/))

#### Start:

* Download the .jar file from lastest [release](https://github.com/TioFuna/DFLocalizationTool/releases) and run it.

#### Some Instructions:

* Pick file **'Dwarf Fortress.exe'** to find path base.
* Choose a language/codepage to be used in translation.

![Basic](https://i.ibb.co/kg1bcw2/DFLocalization-Tool-01.jpg) ![Pick File](https://i.ibb.co/Qn8q912/DFLocalization-Tool-02.jpg)

* Program will create a folder **'Localization'** in path base. All the stuff will be there.

![Folder Localization](https://i.ibb.co/vJwZw4g/DFLocalization-Tool-03.jpg) ![Folders](https://i.ibb.co/s34znX6/DFLocalization-Tool-04.jpg)

***

* **To Translate Files**,
  * put on folder **'Translations'** the PO Files, like downloaded from [Transifex - Dwarf Fortress](https://www.transifex.com/dwarf-fortress-translation/dwarf-fortress/dashboard/) (only plain texts)

![Folders](https://i.ibb.co/rk55jtc/DFLocalization-Tool-06.jpg)

![Folders](https://i.ibb.co/KssyzNb/DFLocalization-Tool-07.jpg)

  * press button 'Translate Files' and wait all process

![Folders](https://i.ibb.co/Mf62SVz/DFLocalization-Tool-08.jpg)

  * localized files will be in folder **'Localized'**

![Folders](https://i.ibb.co/L874tm5/DFLocalization-Tool-09.jpg)

  * just copy and paste to path base and/or saved games, recommended make backups before copy/paste
  * if you cancel or want a new localization, delete folder **'Localized'** and repeat the process


***


* **To Create PO Files**, if necessary any update.
  * put on folder 'PO' the original file names that want get words/lines to be translated

![Folders](https://i.ibb.co/L6MQ26n/DFLocalization-Tool-10.jpg)

  * press button 'Create PO Files' and wait all process
  * this action will result in a Plain Text with coded texts, in same folder

![Folders](https://i.ibb.co/gFK24px/DFLocalization-Tool-11.jpg)

* Understand the Codes of PO Files:

  * **#:** _filename.txt_ **:** _lines where are found_
  * **msgctxt** "_Top Item Text_"
  * **msgid** "_Original Text_"
  * **msgstr** "_Translated Text_"
  * **codeIN:** "_Code page of original file_"