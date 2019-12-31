# functions:
* ApplyShipDateTrackingNumber:   
   * Description:  functions like ApplyPayPalPayment for shipping<br>
                   checks outlook email table for ShipDate & tracking number and adds to courtdates
* ApplyPayPalPayment:
   * Description:  applies found PayPal payment to job ##
* fTranscriptExpensesAfter:
   * Description:  logs post-completion transcript expenses<br>
'                                                 ink x actualquantity (after job completed)   |<br>
'                                                 paper x actualquantity (after job completed)   |<br>
'                                                 Vendor, ExpensesDate, Amount, Memo<br>
* fTranscriptExpensesBeginning:
   * Description:  pre-completion transcript expenses
'                                         covers x 2 per volume & copy (beginning)<br>
'                                         velobind (beginning)<br>
'                                         1 CD or 2 CDs if superior court (beginning)<br>
'                                         1 cd sleeve or 2 (beginning)<br>
'                                         1 business card (beginning)<br>
'                                         Vendor, ExpensesDate, Amount, Memo<br>
* fUpdateFactoringDates:
   * Description:  updates various factoring dates in CourtDates table
* fPaymentAdd:
   * Description:  adds payment to Payments table
   * Arguments:    sInvoiceNumber
* AutoCalculateFactorInterest:
   * Description:  add 1% after every 7 days payment not made
* DepositPaymentReceived:
   * Description:  does some things after a deposit is paid
* IsFactoringApproved:
   * Description:  checks if factoring is approved for customer
* GenerateInvoiceNumber:
   * Description:  generates invoice number