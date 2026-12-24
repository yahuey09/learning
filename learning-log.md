# My Learning Log

## 24 Nov 2026
- Ran my first Python program and pushed it to GitHub.
- Learnt that spaces and capital letters matter in the terminal.
## 26 Nov 2026
- Downloaded a bank churn dataset (10,000 customers) and opened it in Excel.
- Learnt that row 1 is the header, so the last row number minus 1 = number of customers.
## 8 Dec 2026 
- Learnt SUM, AVERAGE, MIN, MAX and COUNT, and that formulas always start with =.
- Churn rate = customers who left/ total customers.
- Learnt that a small sample can mislead: the first 10 customers showed 40%, but all 10,000 showed 20%.
## 11 Dec 2026
- Turned my data into an Excel Table, and learnt to sort and filter it.
- Used COUNTIF and COUNTIFS to find that 99.5% of customers who complained left the bank.
- Learnt that two things happening together doesn't prove one caused the other.
## 15 Dec 2026
- Learnt IF formulas: =IF(question, answer if yes, answer if no).
- Used a nested IF to label customers as Young, Middle or Senior.
- Used COUNTIFS to find that 44.65% of senior customers left, more than twice the overall rate of 20.38%.
- Learnt that a link between two things doesn't prove one causes the other.
## 18 Dec 2026
- Learnt that IF formulas answer yes-or-no questions, and COUNTIFS counts rows that match several conditions.
- Found that senior customers left at more than twice the rate of everyone else.
## 20 Dec 2026
- COUNTIF counts cells that match one condition. COUNTIFS count cells that match several conditions at once.
- Used COUNTIF to count customers in each country: France 5,014, Germany 2,509, Spain 2,477, which adds up to 10,000.
- Germany has the highest churn rate at 32.44%, about double France (16.17%) and Spain (16.67%).
- Checked my work: 811 + 814 + 413 = 2,038, the same total as before.
## 20 Dec 2026
- Counted customers by country and found Germany's churn rate (32.44%) was about double France's and Spain's.
- Checked my work: the churn counts by country added up to the total of 2,038 leavers.
- Used AVERAGEIFS to find that customers who left had a higher average balance (€91,109) than those who stayed (€72,743).
- Learnt to check units: money should show €, and a plain whole number may mean I summed the wrong column.
## 21 Dec 2026
- Learned that `$` locks a cell so it stays put when copied. For example, `$U$19` always points to the total of 10,000.
- Used it to work out each country's share of customers: France 50.14%, Germany 25.09%, Spain 24.77%. The three add up to 100%.
- Learned XLOOKUP. It searches for a value in one column and returns the matching value from another.
- Used it to look up customer 15634602 and found that they are from France. I changed the ID and checked the result against the data.
- Learned text functions: UPPER (capital letters), LEN (counts characters), LEFT (takes the first letters) and `&` (joins text together).
- Joined each customer's surname and country into one sentence, such as "Hargrave lives in France."
## 24 Dec 2026
- Dates with TODAY, YEAR and DATEDIF. DATEDIF counts full years between two dates.
- Made a practice copy of the churn data, checked for duplicate customer IDs, and added a Country drop-down list.

