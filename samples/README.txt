Use company data: ABC Pvt Ltd | PAN ABCDE1234F | GSTIN 29ABCDE1234F1Z5 | state Karnataka | HDFC Bank | acct 123456789012 | IFSC HDFC0001234
1_approved       -> Approved (also shows "Pvt Ltd" vs "Private Limited" normalisation)
2_bank_mismatch  -> Pending (bank proof holder differs)
3_wrong_company  -> Rejected (incorporation + GST belong to another company)
For the GSTIN state edge case, set the declared state to Maharashtra with GSTIN 29... -> Pending.
Upload the 4 files from a folder in the matching slots.
4_scanned_approved -> Approved, but read through real OCR (PNG, JPG and an image-only PDF). Needs Tesseract installed.
