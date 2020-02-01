
* pfUpdateCheckboxStatus:   
   * Description:  updates Statuses checkbox field you specify
   * Arguments:    sStatusesField
* pfCreateBookmarks:             
   * Description:  replaces #TOC_# notations in transcript with bookmarks and then places index at bookmarks
* pfReplaceBMKWwithBookmark:     
   * Description:  replaces #__# notations with bookmarks
* pfApplyStyle:                  
   * Description:  finds specific phrases in activedocument(transcript) and applies a specific style
   * Arguments:    sStyleName, sTextToFind, sReplacementText
* pfFindRepCitationLinks:        
   * Description:  adds citations and hyperlinks from CitationHyperlinks table in transcript
* pfCreateIndexesTOAs:           
   * Description:  creates indexes and indexes certain things
* pfSingleFindReplace:           
   * Description:  find and replace all of one item
   * Arguments:    sTextToFind, sReplacementText
   * Optional wsyWordStyle = vbNullString, bForward = True, bWrap = "wdFindContinue", Optional bFormat = False, bMatchCase = True, bMatchWholeWord = False, Optional bMatchWildcards = False, bMatchSoundsLike = False, bMatchAllWordForms = False
* pfReplaceFDA:                  
   * Description:  doctor speaker name find/replaces for FDA transcripts
* pfDynamicSpeakersFindReplace:  
   * Description:  gets speaker names from ViewJobFormAppearancesQ query and find/replaces in transcript as appropriate
* pfSingleTCReplaceAll:          
   * Description:  one replace TC entry function for ones with no field entry
   * Arguments:    sTexttoSearch, sReplacementText
* pfFieldTCReplaceAll:           
   * Description:  one replace TC entry function for ones with field entry
   * Arguments:    sTexttoSearch, sReplacementText, sFieldText
* pfWordIndexer:                 
   * Description:  builds word index in separate PDF from transcript
* FPJurors:                      
   * Description:  does find/replacements of prospective jurors in transcript
* pfTCEntryReplacement:          
   * Description:  parent function that finds certain entries within a transcript and assigns TC entries to them for indexing purposes
* pfFindRepCitationLinks:        
   * Description:  'originally named fEfficientCiteSearch 'old one now named pfFindRepCitationLinks1
   * find citation markings like phonetic in transcript
   * list separately so marking doesn't take so long