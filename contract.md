# The call's contract (part 3)

What `get_score`'s call to the endpoint promises. Fill each part in your own words, but write the field names exactly as `given/signature.json` lists them (the same file as Tuesday's). That file also says which fields are required.

## Fields in


The twelve fields are:

1. filing_status:double:required
2. wages_amt:double:required
3. taxable_interest_amt:double:required
4. other_income_amt:double:required
5. total_income:double:required
6. agi_amt:double:required
7. deduction_amt:double:required
8. deduction_missing:double:required
9.total_tax_amt:double:required
10. withholding_amt:double:required
11. tax_to_agi:double:required
12. deduction_to_agi:double:required


## Back on success
1.) A successful call returns the number 200. Anything other than 200 is a failure. The score is in the last line of get_score and the first value in predictions list.


## Back on failure
1.) If the call is refused, it gives the status code 401 or 403. If it is a bad request, then the status code is 400. If there is no answer in time, then the status code is none: no response comes back within 30 seconds. In all three of these cases, the get_score returns "no score now".
