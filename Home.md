![reference-map](https://raw.githubusercontent.com/anoopkcn/obsidian-reference-map/master/images/reference-map.png)

# Welcome to Reference Map
Reference Map is a plugin for [Obsidian](https://obsidian.md/) that helps you manage and create/discover references and citations. It provides a sidebar view to manage cited/citing references of your bibliography. You can use it to create a reference map for a paper(s). You can also quickly look up published documents related to a subject using the search functionality.

## Installation

To install go to Obsidian: 

**Settings → Community Plugins → Browse → Search for "Reference Map"**

After installation **enable the plugin**.

## Main features:

- **Reference Map View** - View details of your references in the current document.
- **Reference Map Search** - Search for references using keywords or DOI to create or insert details of the reference.
- **Reference Map Graph** - Visualize the relationship between references and citations using Graph View.

## Documentation
- [Basic Usage of Reference Map View](#basic-usage-of-reference-map-view) [Current Page]
- [Basic Usage Reference Map Search](https://github.com/anoopkcn/obsidian-reference-map/wiki/reference-map-search)
- [Basic Usage of Reference Map Graph](https://github.com/anoopkcn/obsidian-reference-map/wiki/reference-map-graph)
- [Basic Settings and Descriptions](https://github.com/anoopkcn/obsidian-reference-map/wiki/basic-settings-and-descriptions)
- [Integrating with Zotero or BibDesk](https://github.com/anoopkcn/obsidian-reference-map/wiki/integrating-with-zotero-or-bibdesk)
- [Metadata Templates](https://github.com/anoopkcn/obsidian-reference-map/wiki/metadata-templates)
- [Visual Customizations](https://github.com/anoopkcn/obsidian-reference-map/wiki/visual-customizations)
- [Sample Workflow Using Obsidian Graph View](https://github.com/anoopkcn/obsidian-reference-map/wiki/sample-workflow-using-obsidian-graph-view)
- [FAQ](https://github.com/anoopkcn/obsidian-reference-map/wiki/FAQ)

## Basic Usage of Reference Map View
If you enable the plugin you would see a scroll icon in the Obsidian ribbon panel. Clicking on it would open the Reference Map sidebar. The sidebar would be empty at first. You can add references to the sidebar by using the following methods:

### Adding a Static Reference
Static references are references that are created by detecting an ID from the current active markdown page in Obsidian. The plugin currently supports the following IDs:

| ID Syntax | Description | Example |
| --- | --- | --- |
`DOI:<doi>` | A [Digital Object Identifier](http://doi.org/). |`10.1017/9781108955652.006` or `DOI:10.1017/9781108955652.006`
`@<citekey>`| [Zotero](https://www.zotero.org/) citekey(Default=OFF)* |`@smith2019attention`
`ARXIV:<id>`| [arXiv.org](https://arxiv.org/)|`ARXIV:2106.15928`
`MAG:<id>` | Microsoft Academic Graph|`MAG:112218234`
`PMID:<id>`| PubMed/Medline|`PMID:19872477`
`PMCID:<id>`| PubMed Central|`PMCID:2323736`
`URL:<url>`| URL from sites|`URL:https://arxiv.org/abs/2003.05991`
`CorpusId:<id>` | Semantic Scholar numerical ID|`CorpusId:215416146`

With the exception of `@<citekey>` pattern every other ID type should work out of the box, i.e without additional settings. 

*For `@<citekey>` pattern you need to enable(toggle ON) the `Get References Using CiteKey` setting in the plugin settings. For detailed setup documentation checkout the [Integrating with Zotero](https://github.com/anoopkcn/obsidian-reference-map/wiki/integrating-with-zotero-or-bibdesk) section

Once you add a few ID's to your markdown page you will see the cards appear on the side bar as follows:

![orm-wiki-index_cards](https://raw.githubusercontent.com/anoopkcn/obsidian-reference-map/master/images/wiki_orm_wiki_index_cards.png)

These are called **Index Cards**. These cards correspond to DOI's `10.1017/9781108955652.006` and `10.1016/S0006-3495(99)77153-5`
In the default view every text does something when you click on it. For example, clicking on the title of the card would open the reference in SemanticScholar. The following table shows the functionality of each of the text elements and buttons from 1-6

|Button| Section | Description | On Click |
|---| --- | --- | --- |
|text| Title | Title of the paper | Open the paper in [Semantic Scholar](https://www.semanticscholar.org/) |
|| Abstract | Abstract of the paper (Default=OFF) | -  |
|text| Authors | Authors of the paper | Open the author's details in [Semantic Scholar](https://www.semanticscholar.org/) |
|| Year | Year of publication | -  |
|text| citekey | Pandoc citekey (Default=OFF)  | Open reference in the Zotero Library
|(1)| Metadata copy | User defined format of metadata. Default=`bibtex` of the paper | Copy the `<bibtex>` to the clipboard (If Batch copy is enabled it will copy `<bibtex>` for all the cited paper) |
|(2)| Metadata copy | User defined format of metadata Default=Formatted `metadata` details | Copy the `<metadata>` to the clipboard (If Batch copy is enabled it will copy `<metadata>` for all the cited paper) |
|(3)| Metadata copy | User defined format of metadata. Default=Reference title as `wikilink` (Default=OFF)  | Copy the `<wikilink>` to the clipboard (If Batch copy is enabled it will copy `<wikilink>` for all the cited paper) |
|(4)| PDF | Open Access PDF of the paper | Open the [Open Access](https://de.wikipedia.org/wiki/Open_Access) PDF of the paper if it is present for a reference |
|(5)| Reference count | Number of references | Open a searchable list of all cited papers (References) |
|(6)| Citation count | Number of citations | Open a searchable list of all citing papers (Citations) |
|| Influential citation count  | [Number of influential citations](https://www.semanticscholar.org/paper/Identifying-Meaningful-Citations-Valenzuela-Ha/1c7be3fc28296a97607d426f9168ad4836407e4b) (Default=OFF) | - |

*You can customize the content of metadata buttons(1,2,3) according to your workflow, possible variables for the metadata template for the buttons copy/create contents are listed in the settings tab*

*Batch operations are exclusive to Index Cards*

When you click on button (5) or (6) you will see a list of references or citations as shown below:

<img src="https://raw.githubusercontent.com/anoopkcn/obsidian-reference-map/master/images/wiki_orm_ref_cite.png" width="500">

Button 5 reveals a searchable and sortable list of reference of the paper(cited papers). Button 6 reveals a searchable and sortable list of citations of the paper(citing papers)

The search looks for metadata of all the listed papers, which includes titles, authors, abstract, etc. The search is case insensitive and the search term can be a substring of the metadata. For example, if you search for `attention` it will return all the papers that have the word `attention` in their metadata.

The default sort order is the most recent publication. You can change the sort order in the settings tab of the plugin. Toggle On the `Sorting References and Citations` and choose a preferred sort order.

### Adding a Dynamic Reference

Dynamic references are references that are created by search keywords. One can provide search keywords using the filename of the markdown file or using the front matter keyword.

By default This feature is disabled and can be enabled by **toggling ON** the `Search References Using File Name` or `Search References Using Frontmatter` setting in the plugin settings. Currently the plugin allows up to 10 results per search(the default value is 3 results per search).

This is a dynamic reference list since search result might vary each time you load the same markdown file sine there could be new entries in the database with more accurate matches to the search keywords.

For the frontmatter search you can use the following pattern:
```
---
keywords: autoencoders, machine learning
---
```
`keywords` is the default keyword for the frontmatter search. You can change the keyword in the plugin settings in the `Search References Using Frontmatter` section.

![orm_dynamic_list](https://raw.githubusercontent.com/anoopkcn/obsidian-reference-map/master/images/wiki_orm_dynamic_list.png)

Index Cards 1,2 and 3 are result of the frontmatter keyword search. 

## Additional Documentation
**Search functionality and its descriptions in the [Basic Usage Reference Map Search](https://github.com/anoopkcn/obsidian-reference-map/wiki/reference-map-search) section**

**Graph view and its descriptions in the [Basic Usage Graph view](https://github.com/anoopkcn/obsidian-reference-map/wiki/reference-map-graph) section**

**Settings and descriptions of the plugin in the [Basic Settings and Descriptions](https://github.com/anoopkcn/obsidian-reference-map/wiki/basic-settings-and-descriptions) section**

**Detailed setup documentation for [Integrating with Zotero or bibDesk](https://github.com/anoopkcn/obsidian-reference-map/wiki/integrating-with-zotero-or-bibdesk) section**

**Possible template variables and button customization in the [Metadata Templates](https://github.com/anoopkcn/obsidian-reference-map/wiki/metadata-templates) section**


**Customizing the look and feel of the Reference map view in the [Visual Customizations](https://github.com/anoopkcn/obsidian-reference-map/wiki/visual-customizations) section**


**A sample workflow using the plugin in documented in the [Sample Workflow Using Obsidian Graph View](https://github.com/anoopkcn/obsidian-reference-map/wiki/sample-workflow-using-obsidian-graph-view) section**

**Commonly asked questions in the [FAQ](https://github.com/anoopkcn/obsidian-reference-map/wiki/FAQ) section**

