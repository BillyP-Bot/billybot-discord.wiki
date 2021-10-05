# BillyBank Lending
Welcome to the official documentation for BillyBank Lending, your new favorite LOS!

> _"We have to work exponentially, not linearly!"_ - BillyP, 2020

## Table of Contents


## Loan Commands Quick Reference

## Credit Score
Run ```!creditscore``` to view your current credit score, rating, interest rate, and credit limit. All users start with a "Neutral" credit score of 500. Making on-time payments and paying off a loan will increase your credit score, while missing payment due dates will decrease your credit score. A higher credit score will give you a better interest rate and a higher credit limit:

| Credit Score Range | Credit Rating | Interest Rate | Credit Limit |
| ------------------ | ------------- | ------------- | ------------ |
| 750 - 850          | Excellent     | 0.5%          | 5000         |
| 650 - 749          | Good          | 1%            | 4000         |
| 550 - 649          | Fair          | 2%            | 3000         |
| 450 - 549          | Neutral       | 3%            | 2000         |
| 350 - 449          | Poor          | 4%            | 1000         |
| 300 - 349          | Very Poor     | 5%            | 500          |

![!creditscore](https://user-images.githubusercontent.com/1410481/135956739-30408342-1666-4598-a111-80d63f756eda.png)

## Booking a Loan
Run ```!bookloan [amount]``` to book a new loan. Each user can only have one active loan at a time. The active loan must be paid off before a new loan can be opened. The maximum loan amount available to a given user depends on that user's credit limit, which (along with the interest rate) depends on the user's credit score.

## Viewing Active Loan Information
Run ```!loan``` to view information about your active loan.

## Making a Payment on a Loan
Run ```!payloan [amount]``` to make a payment toward your active loan. The minimum valid payment amount is 10% of the original balance. Payments are due weekly, with the first payment due one week after the loan is opened.

Making a payment will push the next due date one week into the future. Payments will also increase the user's credit score as long as they are not made too frequently (every 3 days). Paying off a loan completely will also increase the user's credit score, especially for larger, longer-term loans with greater interest accrual.

If the due date is missed, a penalty will be added to the outstanding balance of the loan in the amount of 5% of the original balance, and the user's credit score will be decreased.

## Interest Accrual

