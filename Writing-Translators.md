## Writing Zotero Translators
Zotero translators are small Javascript programs that are used to extract metadata from webpages. The official developer documentation can be found [here](https://www.zotero.org/support/dev/translators). The docs are admittedly a bit out-of-date, but most - if not all - of the information contained therein is still valid and relevant. 

We almost exclusively write web translators for our purposes. They end being used in two scenarios:
* Semi-automatic harvesting: In this case, the user of our translator(s) (librarians) will synchronize their local translator repository with the contents of this repo and directly harvest metadata using the Zotero client and the web browser.
* Fully-automatic harversting: In this case, the translators in this repo are deployed on our [translation server](https://github.com/ubtue/zotero-translation-server), which is in turn used by the `zotero_harvester` tool to automatically harvest metadata from a large number of websites.

## Development Environment
Ideally, one would want to replace the default translators that are bundled with the Zotero client with those from this [repo](https://github.com/ubtue/zotero-translators). This can be done by replacing the `translators` folder in the local Zotero installation with a local Git repository that points to this one. Also, one must turn off the automatic updating of translators in the Zotero client's preferences.

Translators can be written using the [Translator Editor](https://www.zotero.org/support/dev/translators/scaffold) tool (recommended) built into the Zotero client (Tools > Developer > Translator Editor) or manually using any text editor. Filenames of newly-written translators are prefixed with "ubtue_". Also, "inRepository" should be set to false for all "ubtue_" translators, and the priority should match the [Priority Guidelines](https://www.zotero.org/support/dev/translators/priority).

### Debugging Translators
Debugging can be tricky for multiple reasons. First and foremost, the Zotero client and the web browser extension can be finicky and refuse to update any locally/recently made changes to translators. This can be frustrating as the issue crops up constantly and yet is inconsistent enough to prevent one from fixing it. The workflow that seems to work most consistently involves the following steps:
* Update the last modified timestamp in the translator and save your changes.
* Close both the web browser and the Zotero client. Firefox is highly recommended as Chrome often exacerbates the above behaviour.
* Re-open the Zotero client first and wait till it has fully loaded.
* Re-open the web browser and navigate to the desired web page.
* Force reload the web page whilst bypassing the cache (Ctrl + Shift + R).
* Use the Zotero browser plugin to harvest the web page's metadata.
Alternatively, one could use the "Reset Translators" button in the browser plugin's setting page. Theoretically, it should have the same effect as the above steps, but empirical results have shown that this method is rather hit-or-miss.

Sometimes when using the Translator Editor and executing doWeb, you might only see the message "Translation successful" without any item being generated. If this occurs, try restarting Zotero and executing doWeb again. If the error still occurs, there might be some kind of Cookie mechanics that you should accept or any other kind of popup which you need to close, before you can use the translator.

Finally, one can post questions in the [Zotero development forum](https://groups.google.com/forum/#!forum/zotero-dev).

## Example Translator
```{javascript}
// The initial metadata block every translator begins with.
{
	"translatorID": "b2fcf7d9-e023-412e-a2bc-f06d6275da24",		// A UUID/GUID that uniquely identifies the translator.
	"label": "Brill",											// Name of the translator. When using the Scaffold, the filename of the translator is automatically set to this name. However, filenames and labels _do not_ have to be the same.
	"creator": "Madeesh Kannan",								// Name of the author.
	"target": "^https?://brill.com/view/journals/",				// Regular expression that is matched on the target web page's URL. If the it doesn't return a match, the translator is not considered as a candidate for the target page.
	"minVersion": "3.0",										// Minimum Zotero version. Can be left unmodified.
	"maxVersion": "",											// Maximum Zotero version. Can be left unmodified.
	"priority": 90,												// Zotero attempts to enumerate a list of candidate translators for the target URL/web page that are ranked by their priority. Lower the value, higher the priority.
																// It then walks through the sorted list of translators and attempts to translate the target page until a candidate translator returns a valid result.
	"inRepository": false,										// Is the translator found in the official Zotero translator repository. Always set to false.
	"translatorType". 4,										// 4 indicates a Web translator.
	"browserSupport": "gcsibv",									// Can be left unmodified.
	"lastUpdated": "2019-05-17 14:20:25"						// Automatically updated when the translator is save in the Scaffold. Failing to update this timestamp after each modification can cause inconsistent behaviour during runtime.
}

/*
	***** BEGIN LICENSE BLOCK *****

	Copyright © 2019 Universitätsbibliothek Tübingen.  All rights reserved.

	This program is free software: you can redistribute it and/or modify
	it under the terms of the GNU Affero General Public License as published by
	the Free Software Foundation, either version 3 of the License, or
	(at your option) any later version.

	This program is distributed in the hope that it will be useful,
	but WITHOUT ANY WARRANTY; without even the implied warranty of
	MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
	GNU Affero General Public License for more details.

	You should have received a copy of the GNU Affero General Public License
	along with this program.  If not, see <http://www.gnu.org/licenses/>.

	***** END LICENSE BLOCK *****
*/


// This function is called once the target RegEx matches the target page's URL.
// Returns the type of metadata found on the target page. If the translator calls
// another translator in its logic, this function can return "journalArticle" as a
// placeholder (assuming that the called translator fills in the correct value).
// If the page has links to other pages with metadata, the function must return "multiple".
// Returns nothing in case the page cannot be translated for some reason. Useful when
// the target RegEx alone cannot filter potential target pages.

// Different item types have different fields/representations of the underlying metadata item.
// The underlying JSON schemas can be view in the Scaffold tool (accessible through its "Help" menu ).
function detectWeb(doc, url) {
	if (url.match(/article-.+\.xml$/)) {
		return "journalArticle";
	} else if (url.match(/issue-\d+(-\d+)?\.xml$/)) {
		return "multiple";
 	}
}


// If detectWeb() returns a valid value, this function is automatically called next. Performs the translation logic.
function doWeb(doc, url) {
	if (detectWeb(doc, url) === "multiple") {
		// Show a dialog with the list of harvestable items/pages to let the
		// user choose which ones to harvest.
		Zotero.selectItems(getSearchResults(doc), function (items) {
			if (!items) {
				return true;
			}
			var articles = [];
			// "items" is a list of candidate URLs
			for (var i in items) {
				articles.push(i);
			}
			// For each URL in "articles", download the target page and 
			// call the "invokeEmbeddedMetadataTranslator" one each Document object
			// generated after the download.
			ZU.processDocuments(articles, invokeEmbeddedMetadataTranslator);
		});
	} else
		// Call "invokeEmbeddedMetadataTranslator" on the singular target.
        invokeEmbeddedMetadataTranslator(doc, url);
}


// This function should return a dictionary mapping URLs to their titles.
function getSearchResults(doc) {
	let items = {};
    let found = false;
    let links = ZU.xpath(doc, '//a[contains(@class, "c-Typography--title")]');
	let text = ZU.xpath(doc, '//a[contains(@class, "c-Typography--title")]/span')
	for (let i = 0; i < links.length; ++i) {
		let href = links[i].href;
		let title = ZU.trimInternal(text[i].textContent);
        if (!href || !title) continue;
        if (!href.match(/article-.+\.xml$/))
            continue;

		found = true;
		items[href] = title;
	}
	return found ? items : false;
}


// In most cases, writing a new translator involves using the results of a "generic" translator.
// A large majority of the web pages embed their metadata in the HTML markup of the same. The
// Embedded Metadata translator is one of the few "generic" translators (others include CoiNS, DOI, etc)
// that can be invoked to return a basic skeleton of the metadata item that contains common fields
// such as title, author name, year, etc. The skeleton metadata object can then be enriched with information
// that is specific to the target page, i.e., with metadata that the generic translator was unable to retrieve.
function invokeEmbeddedMetadataTranslator(doc, url) {
	var translator = Zotero.loadTranslator("web");
	translator.setTranslator("951c027d-74ac-47d4-a107-9c3069ab7b48");	// UUID of the Embedded Metadata translator
	translator.setDocument(doc);
	translator.setHandler("itemDone", function (translator, item) {					// Callback invoked once the Embedded Metadata translator has successfully retrieved metadata
		// Update the skeleton metadata item.
		postProcess(doc, item);
		// Call the complete() member function to finalize the metadata item
		// and notify the Zotero Client about the operation's success.
		item.complete();
	});
	translator.translate();
}


// Target webpage/website specific translation logic goes here.
function postProcess(doc, item) {
	if (!item.abstractNote) {
        item.abstractNote = ZU.xpath(doc, '//section[@class="abstract"]//p');
        if (item.abstractNote && item.abstractNote.length > 0)
            item.abstractNote = item.abstractNote[0].textContent.trim();
    }

    item.tags = ZU.xpath(doc, '//dd[contains(@class, "keywords")]//a');
    if (item.tags)
        item.tags = item.tags.map(i => i.textContent.trim());
}
```

