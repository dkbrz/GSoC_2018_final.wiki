# TO-Do list

## Minor 

1. Finish some function descriptions (the last ones)
2. Update instructions on Apertium wiki (finish Githib and copy changes with proper formatting)
3. Leave only one evaluation variant (grid, others do the same)

The last version of evaluation (**grid** that shows how many entries we can add and precision/recall) does the same as **addtition** and **eval**. So they can be deleted because grid with one option of each parameter does the same.

4. Release on Apertium Github. Synchronization and how to contribute

Create a repository on Apertium Github that will be the official version of instrument so any user may find it there.

## Major

1. More elegant work with dialects.

Add new attribute to **Word** class object that would represent dialect information. 

Complications: 
- search (another comparison by this rare attribute will inrease time to process words), 
- dialect information (some files represent dialects, so they have to be parsed with automatic addition of dialet attribute + tables of dialect and languages), 
- memory (this attribute must be optional to save memory)
- divide all dialect entries (in cat(?) there were labels that join information about dialect like vr="val_gva val_uni" that have to be parsed differently from nno|nob)

2. Sorting by frequency. Use Apertium instrument and link its output with mine.

Integrate this [instrument](http://wiki.apertium.org/wiki/Make_a_frequency_list#Lemmas)

- find parameters that give the most useful output
- how to handle all information we get from it
- add links and instructions from that tool and settings that are relevant to this project

3. Different folders for language pairs. Something like sessions. Check dependent files and use more mobile way.

All files are stored in main folder with program files. That is ok for the developer of one languges pair, but if a person works with several ones, this have to be saperated to different folders.

- create a folder for a language pair 
- store all new working files (stats, languages, parsed dictionaries etc) there
- this folder should be sharable so if anyone would like to use the same state this can be shared and run with these files on another computer
