Smart Transaction Risk Detector

 Problem Overview

This program analyzes a list of transaction amounts entered by the user. It classifies each transaction into categories and detects spending patterns to determine the overall risk level (Low, Moderate, or High).



Algorithm / Steps

1. Take transaction amounts as input in a single line separated by spaces.
2. Convert the input string into a list of integers using loops.
3. Classify each transaction into:

   * Normal (1–500)
   * Large (501–2000)
   * High Risk (>2000)
   * Invalid (≤0)
4. Store categorized transactions in a dictionary.
5. Calculate:

   * Total transaction value
   * Number of transactions
6. Detect patterns:

   * Frequent Transactions (>5 transactions)
   * Large Spending (total > 5000)
   * Suspicious Pattern (≥3 high-risk transactions)
7. Assign final risk level:

   * High Risk → if suspicious pattern
   * Moderate Risk → if frequent or large spending
   * Low Risk → otherwise
8. Display the final report.



Logic Used

* Used loops to process input and classify transactions.
* Used conditional statements to categorize values.
* Used a dictionary to store categorized transactions.
* Used a tuple to store summary (count and total).
* Used list comprehension to filter valid transactions.
* Invalid transactions (≤0) were excluded from total calculation.



 Sample Test Cases

Test Case 1

Input:

100 250 700 1500 3000 4000

Output:

Transaction Report
Normal: [100, 250]
Large: [700, 1500]
High Risk: [3000, 4000]
Invalid: []
Total transaction value: 9550
Number of transactions: 6
Summary: (6, 9550)
Valid transactions: [100, 250, 700, 1500, 3000, 4000]
Final Risk Classification: Moderate Risk


Test Case 2

Input:

-50 0 200 800 2500 3000 4000

Output:

Transaction Report
Normal: [200]
Large: [800]
High Risk: [2500, 3000, 4000]
Invalid: [-50, 0]
Total transaction value: 10500
Number of transactions: 7
Summary: (7, 10500)
Valid transactions: [200, 800, 2500, 3000, 4000]
Final Risk Classification: High Risk

Learning Outcome

* Learned how to process input manually using loops.
* Understood how to use lists, dictionaries, and tuples together.
* Improved logical thinking by applying conditions to detect patterns.
* Got an idea of how real-world systems detect risky transactions.

Personalization

* Treated transactions ≤ 0 as invalid and excluded them from total calculation.
* Used manual parsing instead of built-in functions to better understand the logic.

