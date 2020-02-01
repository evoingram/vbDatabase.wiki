
* pfUpdateCheckboxStatus:   
   * Description:  updates Statuses checkbox field you specify
   * Arguments:    sStatusesField
* pfStage4Ppwk:          
   * Description:  completes all stage 4 tasks
* pfNewZip:              
   * Description:  creates empty ZIP file
   * Arguments:    sPath
* fTranscriptDeliveryF:  
   * Description:  parent function to deliver transcript electronically in various ways depending on jurisdiction
* fAudioDone:            
   * Description:  completes audio in express scribe
* fRunXLSMacro:          
   * Description:  parent function to ZIP various necessary files going to customer
   * Arguments:    sFile, sMacroName
* pfSendTrackingEmail:   
   * Description:  generates tracking number e-mail for customer
* fZIPTranscripts:       
   * Description:  zips transcripts folder in \Production\2InProgress\####\
* fZIPAudioTranscripts:  
   * Description:  zips audio & transcripts folders in \Production\2InProgress\####\
* fZIPAudio:             
   * Description:  zips audio folder in \Production\2InProgress\####\
* fUploadZIPsPrompt:     
   * Description:  asks if you want to upload ZIPs to FTP
* fUploadtoFTP:          
   * Description:  uploads ZIPs to ftp
* fGenerateZIPsF:        
   * Description:  parent function to ZIP various necessary files going to customer
* fEmailtoPrint:         
   * Description:  sends an email to print@aquoco.co to be printed
   * Arguments:    sFiletoEmailPath
* fDistiller:            
   * Description:  distills for PDFs
   * Arguments:    sExportTopic
* fPrint2upPDF:          
   * Description:  prints 2-up transcript PDF
* fPrint4upPDF:          
   * Description:  prints 4-up transcript PDF
* fAcrobatKCIInvoice:    
   * Description:  inserts page count into KCI invoice
* pfUpload:              
   * Description:  sends to website ftp
   * Arguments:    mySession
* fPrivatePrint:         
   * Description:  prompts to send necessary transcript files to print@aquoco.co to be printed