# BillyBank Lending
Welcome to the official documentation for BillyBank Lending, your new favorite LOS!

> _"We have to work exponentially, not linearly!"_ -BillyP, 2020

## Quick Command Reference

## Credit Score
Run ```!creditscore``` to view your current credit score, rating, interest rate, and credit limit. All users start with a "Neutral" credit score of 500. Making on-time payments and paying off a loan will increase your credit score, while missing payment due dates will decrease your credit score. A higher credit score will give you a better interest rate and a higher credit limit:

| Credit Score Range | Credit Rating | Interest Rate | Credit Limit |
| ------------------ | ------------- | ------------- | ------------ |
| 750 - 850          | Excellent     | 0.5 %         | 5000         |
| 650 - 749          | Good          | 1 %           | 4000         |
| 550 - 649          | Fair          | 2 %           | 3000         |
| 450 - 549          | Neutral       | 3 %           | 2000         |
| 350 - 449          | Poor          | 4 %           | 1000         |
| 300 - 349          | Very Poor     | 5 %           | 500          |

![test](https://imgur.com/a/0RDqeGf)

## Booking a Loan
Run ```!bookloan [amount]``` to book a new loan, where the [amount] parameter represents the number of BillyBucks the loan is for. Each user can only have one active loan at a time. The active loan must be paid off before a new loan can be opened. The maximum loan amount available to a given user depends on that user's credit limit.

## Viewing Active Loan Information
Run ```!loan``` to view information about your active loan.