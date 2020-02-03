
# About This Database


## Features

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


## Speech Recognition

There is also a working speech recognition component that I have never used because I need something more robust than PocketSphinx; it will do things at the click of a button like record the audio in the proper format, complete the speech recognition, and auto-feed the engine audio & transcripts to make it more accurate. It formats court transcripts into an engine-readable format. A chunk of it was done using batch files, but comes out of VBA & starts from clicking an Access form button.  What held me back in this process was I need to figure out a way to build a big dictionary against which to use it, and i can't use PocketSphinx for the engine because of the dictionary size need.  Using the smaller version results in having to use too small a dictionary, which makes for a very inaccurate read due to the high level of vocabulary and varying people in any given court situation, generally speaking.  But other than that, the process is solid.

