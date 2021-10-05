# BillyBank Lending
Welcome to the official documentation for BillyBank Lending, your new favorite LOS!

> _"We have to work exponentially, not linearly!"_ - BillyP, 2020

## Table of Contents
  * [Loan Commands Quick Reference](#loan-commands-quick-reference)
  * [Credit Score](#credit-score)
  * [Booking a Loan](#booking-a-loan)
  * [Making a Payment on a Loan](#making-a-payment-on-a-loan)
  * [Viewing Active Loan Information](#viewing-active-loan-information)
  * [Interest Accrual](#interest-accrual)

## Loan Commands Quick Reference
* ```!creditscore``` Show your current credit score, interest rate, and credit limit that BillyBank will offer you.
* ```!bookloan [amount]``` Book a new loan for the specified amount.
* ```!payloan [amount]``` Pay off part or all of your active loan.
* ```!loan``` Show info about your active loan.

## Credit Score
Run ```!creditscore``` to view your current credit score, rating, interest rate, and credit limit:

![!creditscore](https://user-images.githubusercontent.com/1410481/135956739-30408342-1666-4598-a111-80d63f756eda.png)

All users start with a "Neutral" credit score of 500. Making on-time payments and paying off a loan will increase your credit score, while missing payment due dates will decrease your credit score. A higher credit score will give you a better interest rate and a higher credit limit:

| Credit Score Range | Credit Rating | Interest Rate | Credit Limit |
| ------------------ | ------------- | ------------- | ------------ |
| 750 - 850          | Excellent     | 0.5%          | 5000         |
| 650 - 749          | Good          | 1%            | 4000         |
| 550 - 649          | Fair          | 2%            | 3000         |
| 450 - 549          | Neutral       | 3%            | 2000         |
| 350 - 449          | Poor          | 4%            | 1000         |
| 300 - 349          | Very Poor     | 5%            | 500          |

## Booking a Loan
Run ```!bookloan [amount]``` to book a new loan:

![!bookloan](https://user-images.githubusercontent.com/1410481/135968603-6b2280c9-d821-48e9-b77f-0d51606688b5.png)

Each user can only have one active loan at a time. The active loan must be paid off before a new loan can be opened. The minimum loan amount is 100 BillyBucks. The maximum loan amount available to a given user depends on that user's credit limit, which (along with the interest rate) depends on the user's credit score.

## Making a Payment on a Loan
Run ```!payloan [amount]``` to make a payment toward your active loan:

![!payloan](https://user-images.githubusercontent.com/1410481/135968665-9011496b-3324-45fb-b453-e7cfb75dcdeb.png)

The minimum valid payment amount is 10% of the original balance. Payments are due weekly, with the first payment due one week after the loan is opened.

Making a payment will push the next due date one week into the future. Payments will also increase the user's credit score as long as they are not made too frequently (every three days at minimum). Paying off a loan completely will also increase the user's credit score proportionally to the amount of interest paid, as long as the loan has been open for at least one week with no more than one late payment penalty.

If the due date is missed, a penalty will be added to the outstanding balance of the loan in the amount of 5% of the original balance, and the user's credit score will be decreased.

## Viewing Active Loan Information
Run ```!loan``` to view information about your active loan:

![!loan](https://user-images.githubusercontent.com/1410481/135968745-7ae8f87b-4673-4df1-85af-3356414e5438.png)

## Interest Accrual
Interest accrues weekly, with the first accrual date set to one week after the loan is opened. The current loan balance is multiplied by the interest rate, and the result is added back to the current loan balance.
