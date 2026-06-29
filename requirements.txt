# -----------------------------------------
# CodeAlpha Python Internship
# Task 2: Stock Portfolio Tracker
# Developed by: Preethi
# -----------------------------------------

# Stock prices
stocks = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGL": 140,
    "MSFT": 330
}

total_value = 0

print("===================================")
print("    STOCK PORTFOLIO TRACKER")
print("===================================")

while True:

    stock = input("\nEnter Stock Symbol (AAPL, TSLA, GOOGL, MSFT): ").upper()

    if stock not in stocks:
        print("Invalid Stock Symbol!")
        continue

    quantity = int(input("Enter Quantity: "))

    investment = stocks[stock] * quantity

    total_value += investment

    print(f"Investment in {stock}: ${investment}")

    choice = input("\nDo you want to add another stock? (yes/no): ").lower()

    if choice != "yes":
        break

print("\n===================================")
print(f"Total Portfolio Value: ${total_value}")
print("===================================")