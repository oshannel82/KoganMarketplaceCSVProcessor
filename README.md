A skill that you can install on your own instance of Claude to process Kogan marketplace reports

It will ask for two pieces of information:

When the bank remittance was received into your bank account
How much the bank remittance was that was received into your bank account
It requires two documents:

Kogan marketplace - Commission Invoice: It gets the "Merchant Payment Processing Fee" from the PDF
Kogan Marketplace - Remittance Advice: This is where it sources the order, refund and fee information
Once claude has this information, it will produce a result in CSV format with the following columns:

Transaction Date
Transaction Description
Transaction Amount: Negative amounts are debit/charges, positive amounts are credits/invoices
How it does it:

Removes blank rows between order data and credit notes
Copies the commission amounts from the order data and adds them as separate rows
Deletes the columns not needed from both order data and credit notes
Adds merchant fee as new row from input
Sums total amount from rows, compares to bank remittance amount supplied by user, adds additional row for rounding adjustments (usually less than $0.05
