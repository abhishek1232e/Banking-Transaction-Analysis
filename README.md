# Day 12: Banking Transaction Analysis with MongoDB

## Database: BankingDB
Collections: customers, accounts, transactions, branches

## Queries Completed:

### Query 1: Spending by Category
- Top spending category: Investment (₹1,50,000)
- Second: Shopping (₹8,000)
- Third: Food (₹4,500)

### Query 2: Top 5 Highest Balances
- Highest balance: ₹7,50,000 (Sanjay Joshi - Current)
- Second: ₹5,00,000 (Vikram Reddy - Current)
- Total balance across top 5: ₹15,00,000+

### Query 3: Customer Transaction Summary
- Customer with highest net flow: [Your result]
- Total credits across bank: ₹[X]
- Total debits across bank: ₹[X]

### Query 4: Branch Performance
- Best performing branch: Main Branch (₹12,00,000+)
- Branch with most accounts: Main Branch (3 accounts)

### Query 5: High-Value Transactions
- Transactions above ₹50,000: 1 transaction
- Highest single transaction: ₹1,00,000 (Investment)

## Key Insights:
1. Investment category drives highest spending
2. Main Branch manages 60% of total deposits
3. Current accounts have higher avg balance than Savings
4. Only 1 high-value transaction detected (>₹50,000)
5. Premium customers have 3x higher transaction volume

## Technology:
- MongoDB Compass
- Aggregation Pipeline
- $lookup, $group, $match, $cond
- Multiple collection joins
