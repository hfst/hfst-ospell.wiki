# Using HFST as spell checker

First, [[install|Download-And-Install]] hfst-ospell. Then install libvoikko:
fetch the newest release [here](https://sourceforge.net/projects/voikko/files/libvoikko/) and

 <nowiki>
    
    $ tar zxvf libvoikko-V.V.tar.gz  #  V.V is the version number
    $ ./configure --enable-hfst
    $ make
    $ sudo make install
    $ sudo ldconfig   # this is necessarily not needed
    
<nowiki>

Now we can just go about adding the spellers to right directories. For example we can use [Finnish speller](https://sourceforge.net/projects/hfst/files/spell-transducers/) based on omorfi downloadable from hfst repo:

 <nowiki>

    $ mkdir -p ~/.voikko/3/
    $ cp speller-fi.zhfst ~/.voikko/3/
    
</nowiki>

Now you should be able to test the spell-checker by using `voikkospell` (in lines saying `[CTRL-D]`, press Control key and then D while holding control, do not type `[CTRL-D]`):

 <nowiki>
    
    $ voikkospell -l
    fi-x-standard: Suomen kielen oikaisuluin (omorfi 20120401)
    $ voikkospell -d fi-x-standard 
    talo
    C: talo
    taloq
    W: taloq
    [CTRL-D]
    
</nowiki>

 <nowiki>

    $ voikkospell -d fi-x-standard  -s
    talo
    C: talo
    taloq
    W: taloq
    S: talo
    S: taloa
    S: talot
    S: talon
    S: Jalon
    [CTRL-D]
    
</nowiki>

Now everything works.

You can continue by installing [enchant](http://www.abisource.com/projects/enchant/) (your distribution should have this, possibly even with voikko support, already), which will provide this spelling functionality to most of the reasonable open source software, such as everything that uses GtkSpell, GnomeSpell or SexySpell widgets. You'll need your LANG environment variable set to the language you're correcting for this to work, unless the software has dictionary selection widgets somehow.

For problematic huge software behemoths like [firefox (spell checker extension)](https://addons.mozilla.org/fi/firefox/addon/finnish-spellchecker/) or [libreoffice (spell checker extension; 64-bit version only](http://sourceforge.net/projects/hfst/files/spell-transducers/voikko-international-linux-x86_64-dynamic.oxt/download) (open the extension file with LibreOffice) you need to fetch those specific extensions.

To go about building one such a spelling-checker dictionary for your language, please refer to [[tutorial on FST spell-checker building in FSMNLP 2012 Donostia|SpellCheckerBuildingTutorialFsmnlp2012]] or study the finite-state morphology and language resource repository by [Divvun/UiT](http://divvun.no).
