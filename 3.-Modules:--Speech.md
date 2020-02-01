* pfGetFile:                                 
   * Description: read binary file as a string value
   * Arguments:  sFileName
* pfDoFolder:                                
   * Description: cycles through subfolders of /Prepared/####/ and makes find/replaces listed below
   * Arguments:  Folder
* pfIEPostStringRequest:                     
   * Description: sends URL encoded form data To the URL using IE
   * Arguments:  sURL, sFormData, sBoundary
* pfUploadFile:                              
   * Description: uploads corpus file to Sphinx site to get LM/DIC files back, upload file using input type=file
   * Arguments:  sDestinationURL, sCorpusPath, sFieldName, Optional sFieldName = "corpus"
* pfCorpusUpload:                            
   * Description: uploads corpus to lmtool at Sphinx to get compatible LM & DIC files back via download
* pfDownloadFile:                            
   * Description: downloads provided file
   * Arguments:  sURL, sSaveAs
* pfAddSubfolder:                            
   * Description: add concatenatedaudio folder to /UnprocessedAudio/####
* pfTrainEngine:                             
   * Description: HOW TO PREPARE FILES FOR TRAINING
* pfPrepareAudio:                            
   * Description: runs batch file audioprep / audioprep1.bat in Prepared folder
* pfSplitAudio:                              
   * Description: runs batch file splitaudio / audioprep1.bat in Prepared folder
* pfRenameBaseFiles:                         
   * Description: runs batch file FileRename / audioprep1.bat in Prepared folder
* pfSRTranscribe:                            
   * Description: runs batch file SRTranscribe
* pfTrainAudio:                              
   * Description: HOW TO TRAIN AUDIO / run batch file audiotrain.bat
* pfCopyTranscriptFromCompletedToPrepared:   
   * Description: copies transcripts from /completed/ folder in T drive to corresponding /prepared/ folder in S drive
* pfMultipleAudioOneTranscript:              
   * Description: HOW TO RUN MULTIPLE AUDIO FILES LIST
* pfPrepareTranscript:                       
   * Description: makes changes to each transcript so it fits into speech recognition requirements
* pfRunCopyTranscTextBAT:                    
   * Description: runs batch file CopyTranscriptTXT