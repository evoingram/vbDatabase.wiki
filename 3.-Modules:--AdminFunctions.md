
* pfUpdateCheckboxStatus:   
   * Description:  updates Statuses checkbox field you specify
   * Arguments:    sStatusesField
* pfDownloadfromFTP: 
   * Description:  downloads files
* pfDownloadFTPsite:   
   * Description:  downloads files modified today (a.k.a. new files on FTP)
   * Arguments:    mySession
* pfCheckFolderExistence:   
   * Description:  checks for Audio, Transcripts, FTP, WorkingFiles, Notes subfolders and RoughDraft and creates if not exists
* pfCommunicationHistoryAdd: 
   * Description:  adds entry to CommunicationHistory
   * Arguments:    CHTopic
* pfStripIllegalChar:   
   * Description:  strips illegal characters from input
   * Arguments:    StrInput
* pfGetFolder:
   *   Description:  gets folder
   * Arguments:    Folders, EntryID, StoreID, fld
* pfBrowseForFolder:   
   * Description:  browses for folder
   * Arguments:    StrSavePath, optional OpenAt
* pfUpdateCheckboxStatus:   
   * Description:  updates Statuses checkbox field you specify
   * Arguments:    sStatusesField
* pfDelay:
   * Description:  sleep function
   * Arguments:    lSeconds
* pfPriorityPointsAlgorithm:
   * Description:  assigns priority points to various tasks in Tasks table and inserts it into the PriorityPoints field
   * priority scale 1 to 100
* pfDebugSQLStatement:   
   * Description:  debug.prints data source query string
* pfGenerateJobTasks:   
   * Description:  generates job tasks in the Tasks table
* pfDownloadfromFTP:   
   * Description:  downloads files
* pfDownloadFTPsite:   
   * Description:  downloads files modified today (a.k.a. new files on FTP)
   * Arguments:    mySession
* pfProcessFolder:  
   * Description:  process emails in Outlook folder named AccessTest and places them in db as UnprocessedCommunication
   * Arguments:    oOutlookMAPIFolder
* pfFileExists: 
   * Description:  check if file exists
   * Arguments:    path
* pfAcrobatGetNumPages:   
   * Description:  gets number of pages from PDF and confirms with you
   * IS TOA ON SECOND PAGE?  IF YES, -2 pgs; IF NO, -1 pg
   * Arguments:    sCourtDatesID
* pfReadXML: 
   * Description:  reads shipping XML and sends "Shipped" email to client
* pfFileRenamePrompt:   
   * Description:  renames transcript to specified name, mainly for contractors
* pfWaitSeconds:
   * Description:  waits for a specified number of seconds
   * Arguments:    iSeconds
* pfDailyTaskAddFunction:   
   * Description:  adds static daily tasks to Tasks table
* pfAvailabilitySchedule:   
   * Description:  opens availability calculator
* pfWeeklyTaskAddFunction:
   * Description:  adds static weekly tasks to Tasks table
* pfMonthlyTaskAddFunction:
   * Description:  adds static monthly tasks to Tasks table
* pfMoveSelectedMessages:   
   * Description:  move selected messages to network drive
* pfEmailsExport1:   
   * Description:  export specified fields from each mail / item in selected folder
* pfCommHistoryExportSub:   
   * Description:  exports emails to CommunicationsHistory table
* pfAskforNotes: 
   * Description:  file dialog picker to select notes and copy them to notes folder for job
* pfAskforAudio:
   * Description:  file dialog picker to select audio and copy them to audio folder for job
* fWunderlistGetFolders()   
   * Description:  gets list of Wunderlist folders or folder revisions
* fWunderlistGetTasksOnList() 
   * Description:  gets tasks on Wunderlist list
* fWunderlistAdd() 
   * Description:  adds task to Wunderlist
* fWunderlistGetLists()   
   * Description:  gets all Wunderlist lists
* pfRCWRuleScraper1()   
   * Description:  builds RCW rule links and citations
* GetLevel():  
   * Description:  gets header level in word
