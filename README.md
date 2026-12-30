# VaultIQ

A personal finance dashboard: keep all your accounts in one place and see how your savings change over time.

**[Open the live version](https://vaultiqqq.netlify.app)**. The interface is in Ukrainian.

## What's inside

- accounts and balances in one view
- snapshots of your balance over time, shown as charts
- exchange rates from the National Bank of Ukraine
- sign-in with Google or email, with data synced between devices
- a demo mode that keeps everything in your browser

## Built with

HTML, JavaScript, Tailwind CSS, Chart.js, Firebase (Auth and Realtime Database) and Netlify for hosting.

## Run it yourself

Open the folder with a local server (for example Live Server in VS Code). Without a config file the app starts in demo mode.

To use your own cloud storage, create a Firebase project, copy `config.example.js` to `config.js` and fill in your values. `config.js` is ignored by git.
