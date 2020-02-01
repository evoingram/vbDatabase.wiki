* pfUpdateCheckboxStatus:   
   * Description:  updates Statuses checkbox field you specify
   * Arguments:    sStatusesField
* pfGenericExportandMailMerge:  
   * Description:  exports to specified template from \Database\Templates\ and saves in \Production\2InProgress\####\
   * Arguments:    sQueryName, sExportTopic
* pfSendWordDocAsEmail:         
   * Description:  sends Word document as an e-mail body
   * Arguments:    vCHTopic, vSubject, Optional sAttachment1, sAttachment2, sAttachment3, sAttachment4
* pfCreateCDLabel:  
   * Description:  makes CD label and prompts for print or no
* pfSelectCoverTemplate:        
   * Description:  parent function to create correct transcript cover/skeleton from template
* pfCreateCover:                
   * Description:  creates transcript cover/skeleton from template
   * Arguments:    sTemplatePath
* fCreatePELLetter:             
   * Description:  creates package enclosed letter
* fFactorInvoicEmailF:          
   * Description:  creates e-mail to submit invoice to factoring
* pfInvoicesCSV:                
   * Description:  creates CSVs used for invoicing
* fCreateWorkingCopy:           
   * Description:  creates "working copy" sent to client