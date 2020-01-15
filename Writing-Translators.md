## Writing Zotero Translators
Zotero translators are small Javascript programs that are used to extract metadata from webpages. The official developer documentation can be found [here](https://www.zotero.org/support/dev/translators). The docs are admittedly a bit out-of-date, but most - if not all - of the information contained therein is still valid and relevant. 

We almost exclusively write web translators for our purposes. They end being used in two scenarios:
* Semi-automatic harvesting: In this case, the user of our translator(s) (librarians) will synchronize their local translator repository with the contents of this repo and directly harvest metadata using the Zotero client and the web browser.
* Fully-automatic harversting: In this case, the translators in this repo are deployed on our [translation server](https://github.com/ubtue/zotero-translation-server), which is in turn used by the `zotero_harvester` tool to automatically harvest metadata from a large number of websites.

## Development Environment
Ideally, one would want to replace the default translators that are bundled with the Zotero client with those from this repo. This can be done by replacing the `translators` folder in the local Zotero installation with a local Git repository that points to this one. Also, one should turn off the automatic updating of translators in the Zotero client's preferences.

Translators can be written using the [Zotero Scaffold](https://www.zotero.org/support/dev/translators/scaffold) tool built into the Zotero client or manually using any text editor. Filenames of newly-written translators are prefixed with "ubtue_".

### Debugging Translators
Debugging can be tricky for multiple reasons. First and foremost, the Zotero client and the web browser extension can be finicky and refuse to update any locally/recently made changes to translators. This can be frustrating as the issue crops up constantly and yet is inconsistent enough to prevent one from fixing it. The workflow that seems to work most consistently involves the following steps:
* Update the last modified timestamp in the translator and save your changes.
* Close both the web browser and the Zotero client. Firefox is highly recommended as Chrome often exacerbates the above behaviour.
* Re-open the Zotero client first and wait till it has fully loaded.
* Re-open the web browser and navigate to the desired web page.
* Force reload the web page whilst bypassing the cache (Ctrl + Shift + R).
* Use the Zotero browser plugin to harvest the web page's metadata.
Alternatively, one could use the "Reset Translators" button in the browser plugin's setting page. Theoretically, it should have the same effect as the above steps, but empirical results have shown that this method is rather hit-or-miss.

Finally, one can post questions in the [Zotero development forum](https://groups.google.com/forum/#!forum/zotero-dev).


