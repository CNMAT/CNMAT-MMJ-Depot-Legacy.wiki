# Characters
When in doubt, stick to a-z, A-Z and numbers. To be safe on multiple operating systems, avoid these characters:

* Asterisk *

* Pipe |

* Brackets < >[ ]

* Question mark ?

* Equal sign = 

* Plus sign + 

* Percent sign %

* Quotes " 

* Slashes \ /

* Comma, Period, Colon, Semicolon , . : ;


(Currently, we have a few `+` signs in our depot without incident, but it's still worth avoiding.)

# Filename suffixes

Every filename must end with a valid suffix to ensure cross-platform compatibility.

* **Max 5/6/7 patches:**  _.maxpat_
* **Max 4 patches:**  _.pat_, or _.mxt_ for patches in text format, or _.mxb_ for patches in binary format
* **Collections:** _.txt_ (If you say `coll foo.txt`, Max will load the file _foo.txt_ in your search path.)
* **Tables:** _.txt_ (If you say `table foo.txt`, Max will load the file _foo.txt_ in your search path.)
* **Help patches:** _.maxhelp_ (so that Max's help system will find them)
* **Sound files:** _.aif, _.aiff_, _.wav_, _.snd_, _.mp3_, etc.
* **SDIF files:** _.sdif_
* **Java source code:** _.java_
* **Javascript source code:** _.js_
* **MIDI files:** _.mid_
* **PDF files:** _.pdf_
* **Text files:** _.txt_
* **XML files:** _.xml_
* **Image files:** _.gif_, _.jpg_, _.png_, etc.

# All filenames must be unique

It must be possible to have "everything from CNMAT" (the MMJ Depot, all CNMAT's externals, our [recommended third-party externals](https://github.com/CNMAT/CNMAT-MMJ-Depot/wiki/Recommended-3rd-Party-Externals), etc.) in one's search path with no name conflicts.

Whenever possible (**always**) avoid name conflicts with other third-party externals, patches, packages, etc.

* _Note: CNMAT does not have a filename prefix for all the patches in the MMJ Depot.  (E.g., our envelope follower is called "envelope-follower~", not "cnmat.envelope-follower~".)_

# All filenames should be descriptive

Patches names should say what the patch does clearly and succinctly.  It's a bit of an art to find the "sweet spot" between completely descriptive but annoyingly long and hard to type patch names versus terse and noninformative patch names.

The name of a patch should say what the patch does, not what context the author of the patch originally intended it to be used in.  E.g., a GUI wrapper around lookup~ should not be called "phasor-groove~" just because it was written to sit between a phasor~ object and a groove~ object.