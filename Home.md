Welcome to the VBProjects wiki!

This wiki contains a little explanation of what's going on in the database.  See right-hand list for links to more details.  Each page has a list of the functions within that module, a description what it does, and any arguments it requires.

Everything in this wiki is subject to change, because I am currently refactoring this to clean up the amateur hours I used to make this :D.  So don't be surprised if the code doesn't match the wiki exactly.  It'll probably be pretty close, but not exact.


This database does the following and more: 
* Developed using Visual Basic for Applications, Microsoft Access, and MySQL
* Company database for used for transcript production and management
* Saved an average of 15 to 20 hours per week
* Generates 25 to 30 different documents automatically such as price quotes, invoices, cover pages, indexes, and others
* Manages schedule and production workflow
* Auto-imports e-mails from Outlook
* Automatically hyperlinks authority within transcripts via CourtListener API
* Manipulates PDFs to auto-generate bookmarks and create different transcript versions
* Tracks communication and document history of each transcript order
* Manages and plays audio and reporter notes
* Integrated with Office, Acrobat, and WinSCP libraries and several APIs such as CourtListener, Wunderlist, PayPal, OneNote, and others

There are a few what i would call 'remnants' which i may eventually take out, that are there only to show i can do them.  They were attached to this software at some point in the past, but have been removed/made obsolete as I've issued DB upgrades.

This database has been created with concepts from GTD incorporated into its workflow. It uses a strict folder system developed by me to manage all of the related files it deals with.

There is also a working speech recognition component that I have never used because I need something more robust than PocketSphinx; it will do things at the click of a button like record the audio in the proper format, complete the speech recognition, and auto-feed the engine audio & transcripts to make it more accurate. It formats court transcripts into an engine-readable format. A chunk of it was done using batch files, but comes out of VBA & starts from clicking an Access form button.

* [References/Libraries Used](https://github.com/evoingram/VBProjects/wiki/1.-General----References-Libraries) @ https://github.com/evoingram/VBProjects/wiki/1.-General----References-Libraries
* [DB Table Schema](https://github.com/evoingram/VBProjects/blob/master/database/doc_rptObjects.pdf) @ https://github.com/evoingram/VBProjects/blob/master/database/doc_rptObjects.pdf
* [DB SQL Queries](https://github.com/evoingram/VBProjects/blob/master/database/SQL_Queries.pdf) @ https://github.com/evoingram/VBProjects/blob/master/database/SQL_Queries.pdf
* [DB Forms Info](https://github.com/evoingram/VBProjects/blob/master/database/Forms_Info.pdf) @ https://github.com/evoingram/VBProjects/blob/master/database/Forms_Info.pdf
* [DB Relationship Report](https://github.com/evoingram/VBProjects/blob/master/database/RelationshipReport.pdf) @ https://github.com/evoingram/VBProjects/blob/master/database/RelationshipReport.pdf
* [DB Classes](https://github.com/evoingram/VBProjects/tree/master/database/classes) @ https://github.com/evoingram/VBProjects/tree/master/database/classes
* [DB Modules](https://github.com/evoingram/VBProjects/tree/master/database/modules) @ https://github.com/evoingram/VBProjects/tree/master/database/modules
* [DB Forms Code](https://github.com/evoingram/VBProjects/tree/master/database/forms%20code) @ https://github.com/evoingram/VBProjects/tree/master/database/forms%20code

* [Speech Recognition Batch Files](https://github.com/evoingram/VBProjects/blob/master/database/speech/) @ https://github.com/evoingram/VBProjects/blob/master/database/speech/
* [Batch Files/VBScripts Used](https://github.com/evoingram/VBProjects/tree/master/database/scripts) @ https://github.com/evoingram/VBProjects/tree/master/database/scripts
* [Excel Files Used](https://github.com/evoingram/VBProjects/tree/master/database/InProgressExcels) @ https://github.com/evoingram/VBProjects/tree/master/database/InProgressExcels

* [Word Templates](https://github.com/evoingram/VBProjects/tree/master/database/Templates) @ https://github.com/evoingram/VBProjects/tree/master/database/Templates
(everything in /Templates/Other/ are old/outdated/not used)