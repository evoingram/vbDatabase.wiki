* fPPGetInvoiceInfo:
   * Description:  gets status of invoice
* fPPUpdate:
   * Description:  updates PayPal invoice on PayPal website
* pPDraft:
   * Description:  creates PayPal draft invoice on PayPal website
* fSendPPEmailBalanceDue:
   * Description:  sends PP email for balance due
* fSendPPEmailDeposit:
   * Description:  generates PP email for deposit
* fSendPPEmailFactored:
   * Description:  generates factored invoice email for pp        
* fPPGenerateJSONInfo:
   * Description:  get info for invoice
* fManualPPPayment:
   * Description:  marks invoice as paid with manual payment, like with check/cash
* fPayPalUpdateCheck:
   * Description:  Check PP for update on invoice        
* fPPRefund
   * Description:  refund with pp

* PP Templates:
   * deposit invoice (PP-DraftInvoiceEmail) fSendPPEmailDeposit
   * payment receipt (PP-PaymentMadeEmail) vCHTopic PP-PaymentMadeEmail, vSubject "Payment Received"
   * refund with invoice details (PP-RefundMadeEmail) pfSendWordDocAsEmail:  vCHTopic "Stage4s\PP-RefundMadeEmail", vSubject "Refund Issued"
   * factoring invoice (PP-FactoredInvoiceEmail) fSendPPEmailFactored
   * balance due invoice (PP-BalanceDueInvoiceEmail) fSendPPEmailBalanceDue
   * invoice payment reminder
