# Introduction

### Requirements/Features

* offline-first design
* searchable knowledge-base (scientific documents, web sites)
* peer to peer information sharing
* agent-based support system for managing incidents
* comprehensible logging and auditing of activities
* modeling transaction flows (based on EMV transaction process) of concrete incidences
* direct links from incidence flow item to document part saved in the library

### Implementation

* self-contained, cross-platform desktop application [(Electron)](http://electron.atom.io)
* implemented using web standards such as HTML5, CSS, JavaScript [(AngularJS](http://angularjs.org), [Material Design for AngularJS)](http://material.angularjs.org)
* embedded document-oriented database [(PouchDB)](http://www.pouchdb.com)
* integrated PDF viewing / annotating [(PDF.js)](http://mozilla.github.io/pdf.js/)
* [JSON-LD](http://json-ld.org/) data structures following official schema definitions at [Schema.org](http://www.schema.org)
* peer to peer sharing via local network, bluetooth -> TBD [(PouchDB-sync via WebSockets)](https://github.com/nolanlawson/socket-pouch)
* querying [MS Academic Search](http://academic.research.microsoft.com/) for information -> TBD

### In-depth

### [Data Structures](DataStructures)

# User manual

This demonstrator is a stand-alone desktop application which is being used in the funded project INSPECT. It is based on the concept "view-controll-service": the web forms (views) post data through controllers to the back-end services. The demonstrator is implemented by using of the state-of-the-art web technologies listed above (AngularJS, PouchDB, Electron etc.).

## Installation

The INSPECT demonstrator is a cross-platform application. It installs on your existing Intel or AMD-based computers, whether they are running Windows, Mac or Linux operating systems.

* inspect.demonstrator_x.x.x-x.amd64.deb
* inspect.demonstrator_x.x.x-x.amd64.dmg
* inspect.demonstrator_x.x.x-x.x86.deb
* inspect.demonstrator_x.x.x-x.x86.rpm
* inspect.demonstrator_x.x.x-x.x86.exe
* inspect.demonstrator_x.x.x-x.x86_64.exe
* inspect.demonstrator_x.x.x-x.x86_64.rpm

Dependent on your operating system and its architecture (32bit or 64bit) you can choose one of the installation files above. By certain OS version (MS Windows) the installer will install the necessary add-on (eg. .NET framework).

## Main view / library mode

Once the demonstrator has been started, the main gui is shown in the following figure

![screenshot](inspectDemonstrator_0.6.8_mainview.png)

In the current version the demonstrator supports two modules: Library and Activities which can be switched by clicking the icons in the right corner on top.

The figure above shows you the main functions supported in the library mode:

* Search bar for knowledge-based searching
* Overview about saved documents in the library which are shown as miniatures
* Insert new document into the library
* Loading or archiving the documents as the library

### Knowledge-based searching

In the search bar you can give your keyword(s) which has been defined in your document as searching and/or reminder mark. Terms are keywords which has been saved as meta data in the document information structure. Currently the search words are context-insensitive. Searching for substrings/subwords is not supported yet. Search results are documents, they are shown below the search bar.

![screenshot](inspectDemonstrator_0.6.8_searchresults.png)

Results are such documents which contain the search word in their document information as meta data.

### Insert/Add new document into the library

There are two types of documents which can be inserted into the library: PDF or/and web !sites.

![screenshot](inspectDemonstrator_0.6.8_addDocument.png)

Once the url of the web site is given for capturing, it will be shown as embedded content. The real address will be complete expanded automatically. All of the meta information of this web site will be automatic parsed and separated into the defined meta structure of the document (see the screenshot below)

#### Inserting document from type web site
![screenshot](inspectDemonstrator_0.6.8_addDocument_meta.png)

Currently the information is structured in the following categories

* Title
* Description
* Author
* Publication Date
* Page URL (by web site)
* Tags

#### Inserting document from type pdf (local)
![screenshot](inspectDemonstrator_0.6.8_addDocument_pdf.png)

The local document (PDF) can be dropped into the viewed mask. The meta information of the document will be automatic filtered and applied into the documentation structure.

![screenshot](inspectDemonstrator_0.6.8_addDocument_pdf_meta.png)

All of defined keywords in these structure can be used for searching. Apart from this document information and its structure, you can also complete additional information as meta data. Note that you should do this before you save the document in your library. The parsed data and your inserted information will be archived with the document.

By the document type web site, while you have not saved the capturing web site yet, the links on the web site will work like within a web browser. By clicking the archive button the current content of the web site will be saved as document.

Finally the document and its meta data can be saved or the saving action can be cancelled. This can be done by clicking the buttons in the right corner at the bottom.

In this version there are some limitations. They are described below.

### Content view / delete / archive

For viewing a document in the library you can click on the miniature. You can see the document information which has been saved as meta data by folding out the hidden area (on the left side). To go back to library view you can click on the symbol '< Library' on the left side on top (see the snapshots).

![screenshot](inspectDemonstrator_0.6.0_documentview_website.png)

![screenshot](inspectDemonstrator_0.6.0_documentview_pdf.png)

In this view you are able to save the document as a archive in another place or to delete the document from the library. The strings in the document can be marked and are available via copy and paste operation.

### Sharing / Importing library

All documents and their meta information can be saved as a entire library archive locally. This archive can be shared with other users or backed up for a later use. By choosing the sharing command from the main menu, you should select a destination directory where the library will be saved to. The archived library will contain the documents with their contents embedded inside.

![screenshot](inspectDemonstrator_0.6.8_sharearchive.png)

To import a local saved archive you should choose the command for importing from the main menu, as shown in the figure below. The dialog for selection the library to be imported will display the right filtered file type (see screenshot). So the entire library with its contained documents can be loaded into the demonstrator for use.

![screenshot](inspectDemonstrator_0.6.8_importarchive.png)

## Activities mode

This mode is self-explaining ...

![screenshot](inspectDemonstrator_0.6.8_activityview.png)

# Limitations

### Capturing of web site contents

The capturing of the following web site contents will be not supported:

* Flash animations
* Pictures which are loaded via javascript dynamically
* IFrame which is used to represent a web content
* Web sites with application form or registration

Work-around

* Web sites will be saved as pdf document so that the contents can be keep permanent in the library
* Links on the web site will not work from the saved web-based documents

### Knowledge-base search

* Full-text search will not work yet
* Subsequent indexing will be supported, re-input of the content is not necessary.

### Documentation structure

These features are not supported yet:

* Support for Annotations and outline
* Searchable for own annotations and outlines
