## payment related globals<br>
-- These are going to be gone very soon, changed to a class/props.<br>
Public sCourtDatesID As String<br>
Public sClientTranscriptName As String<br>
Public vmMemo As String<br>
Public sTerms As String<br>
Public sMinimumAmount As String<br>
Public sPaymentTerms As String<br>
Public sNote As String<br>
Public sTime As String<br>
Public sTime1 As String<br>
Public sInvoiceTime As String<br>
Public sDescription As String<br>
Public sInvoiceDate As String<br>
Public Const sPPTemplateName As String = "Amount only"<br>
Public Const sTermDays As String = "30"<br>
<br>
## timer variables
Public lngNumOfHrs As Long<br>
Public lngNumOfMins As Long<br>
Public lngNumOfSecsRem As Long<br>
Public lngNumOfSecs As Long<br>
Public lngNumOfHrs1 As Long<br>
Public lngNumOfMins1 As Long<br>
Public lngNumOfSecsRem1 As Long<br>
Public lngNumOfSecs1 As Long<br>
Public i As Long<br>

## speech recognition variables
'Public SharedRecognizer As SpSharedRecognizer<br>
'Public theRecognizers As ISpeechObjectTokens<br>

## various query names
Public Const qnTRCourtQ As String = "TR-Court-Q"<br>
Public Const qnShippingOptionsQ As String = "ShippingOptionsQ"<br>
Public Const qnViewJobFormAppearancesQ As String = "ViewJobFormAppearancesQ"<br>
Public Const qnTRCourtUnionAppAddrQ As String = "TR-Court-Union-AppAddr"<br>
Public Const qnOrderingAttorneyInfo As String = "OrderingAttorneyInfo"<br>
Public Const qnQInfobyInvNo As String = "QInfobyInvoiceNumber"<br>
Public Const qTempShippingOptions As String = "TempShippingOptionsQ"<br>
Public Const qTRIQPlusCases As String = "TRInvoiQPlusCases"<br>
Public Const qFCSVQ As String = "FactoringCSVQuery"<br>
Public Const qSelectXero As String = "SelectXero"<br>
Public Const qXeroCSVQ As String = "XeroCSVQuery"<br>
Public Const qUPQ As String = "UnitPriceQuery"<br>
<br>
## company constants
Public Const sCompanyEmail As String = "inquiries at aquoco.co"<br>
Public Const sCompanyFirstName As String = "Erica"<br>
Public Const sCompanyLastName As String = "Ingram"<br>
Public Const sCompanyName As String = "A Quo Co."<br>
Public Const sPCountryCode As String = "001"<br>
Public Const sCompanyNationalNumber As String = "2064785028"<br>
Public Const sCompanyAddress As String = "320 West Republican Street Suite 207"<br>
Public Const sCompanyCity As String = "Seattle"<br>
Public Const sCompanyState As String = "WA"<br>
Public Const sCompanyZIP As String = "98119"<br>
Public Const sZCountryCode As String = "US"<br>
Public Const sDrive As String = "T:\"<br>
Public Const slURL As String = "\Administration\Marketing\LOGO-5inch-by-1.22inches.jpg"<br>
    <br>
## wunderlist IDs
Public Const sWLLIDIngramH As String = "0" 'ingram household<br>
Public Const sWLLIDEricaI As String = "0"  'erica<br>
Public Const sWLLIDAdamI As String = "0"   'adam<br>
Public Const sWLLIDInbox As String = "0"   'inbox<br>
Public Const sWLLID1TBE As String = "0"    '1ToBeEntered<br>
Public Const sWLLID2IP As String = "0"     '2InProgress<br>
Public Const sWLLID3C As String = "0"      '3Complete<br>
Public Const sWLLIDPF As String = "0"      '"Production" folder<br>
<br><br>
* fPPGenerateJSONInfo:
   * Description:  get info for invoice