Use Small Basic Extension Manager on [TechNet Gallery](https://web.archive.org/web/20220120132204/https://gallery.technet.microsoft.com/Small-Basic-Extension-e54560ce).

Alternatively, click the appropriate icon next to an extension from those listed in the [Extension Downloads](https://web.archive.org/web/20220120132204/https://litdev.co.uk/#LitDev%20Extension%20Downloads) section below to download a zip file containing the required files.

Zip files can be un-zipped using various compression software, including [JZip](https://web.archive.org/web/20220120132204/http://www.jzip.com/) or [7Zip](https://web.archive.org/web/20220120132204/http://www.7-zip.org/).

As with all Small Basic extensions, copy the extension dll and xml (inside the dll zip) to a lib sub-folder of the Small Basic installation folder, usually in one of the following locations:

C:\Program Files\Microsoft\Small Basic\lib
C:\Program Files (x86)\Microsoft\Small Basic\lib

You may require to create the lib folder if it doesn't exist.

Copy all other files (documentation and samples) elsewhere.

All extensions have to be rebuilt for each Small Basic version.  Only the current versions are maintained on this site in most cases with some selected previous versions also available.  Earlier versions can usually be rebuilt from the extension source code.

If the extension commands fail to appear in Small Basic (type LD and no options appear) then you may need to unblock the downloaded dll.  Right click LitDev.dll and select Properties and clear the block if present.  If it fails to unblock, then copy LitDev.dll to a folder where you have write access (e.g. Documents), unblock it there and then move back to the Small Basic lib folder.  Alternatively, unblock the downloaded zip file before unzipping the content.

Thanks to OzJerry, Pappa Lapub, NaochanON amd Tryhest for helping diagnose this issue.
