# ShiftLedger

**What it is:** a one-page web app that shows an Instacart (or any delivery) driver what a shift really paid per hour, once the cost of driving is taken off.

**The challenge:** delivery apps show drivers their gross pay, but not their real hourly take-home. In Ontario, the minimum-pay guarantee for platform workers only covers time on an assignment, so the time between orders and the cost of the car are left for the driver to work out. Most drivers never do.

**What it does:**
1. **Log a shift:** date, start and end time, orders, pay, tips and kilometres driven.
2. **Weekly net per hour:** pay and tips minus vehicle cost (km × cost per km), divided by hours worked, shown for each shift and each week.
3. **CSV export:** downloads a report of every shift with earnings, mileage and vehicle cost, ready to open in Excel at tax time.

**How to run it:** download `index.html` and double-click it. It opens in your web browser. Nothing to install.

---

## Details

- **Built with:** HTML, CSS and plain JavaScript in a single file. No frameworks, no server.
- **Where the data goes:** shifts are saved in your browser's localStorage, so they stay on your computer and are still there next time you open the page (in the same browser).
- **Vehicle cost per km:** defaults to $0.73, the Canada Revenue Agency's 2026 per-km allowance rate, which covers fuel, maintenance, insurance and depreciation. Change it on the page to your own figure.
- **Overnight shifts** (for example 21:30 to 01:00) are counted correctly.
- **No passwords or keys:** the app has no accounts and connects to nothing.

## Screenshots

![Log a shift](screenshots/1-log-shift-form.png)
![Weekly net per hour](screenshots/2-weekly-net-per-hour.png)
![CSV export opened in a spreadsheet](screenshots/3-csv-export.png)
