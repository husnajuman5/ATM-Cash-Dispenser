# ATM Cash Dispenser Simulation

A small, browser-based ATM simulation built with **HTML, CSS and JavaScript**. It demonstrates basic PIN checking, balance enquiry, cash withdrawal, denomination calculation and transaction history.

> **Important:** This is an educational front-end demo only. It is not connected to a bank, server or database. The demo PIN and starting balance are stored in the JavaScript source and are not secure. Do not enter real banking details or use this application for real transactions.

## Features

- Demo PIN screen (PIN: `1234`)
- Balance enquiry
- Cash withdrawal with input and balance validation
- Cash breakdown using ₹2,000, ₹500, ₹200, ₹100, ₹50, ₹20 and ₹10 denominations
- Separate account-details and transaction-history panels
- Responsive layout for desktop and mobile screens

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Select **Proceed to ATM** and enter the demo PIN `1234`.
4. Try a withdrawal amount in multiples of ₹10.

No package installation or build step is required.

## Technology used

- HTML5
- CSS3
- Vanilla JavaScript

## Limitations

- Authentication is simulated in the browser and can be bypassed by inspecting the source.
- The balance and transaction history exist only in page memory and reset when the page is refreshed.
- No real cash is dispensed; the denomination breakdown is illustrative.
- There is no backend, database, encryption or real banking integration.

## License

No license has been specified. Contact the repository owner before reusing or redistributing the code.
