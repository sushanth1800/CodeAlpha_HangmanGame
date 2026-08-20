# Hardcoded stock prices
stock_prices = {
    "AAPL": 180,
    "TSLA": 250,
    "MSFT": 320,
    "GOOGL": 140
}

# Dictionary to store user portfolio
portfolio = {}

# Input loop
while True:
    stock = input("Enter stock symbol (or 'done' to finish): ").upper()
    if stock == "DONE":
        break
    if stock not in stock_prices:
        print("Stock not found in price list.")
        continue
    quantity = int(input(f"Enter quantity of {stock}: "))
    portfolio[stock] = portfolio.get(stock, 0) + quantity

# Calculate total investment
total_value = 0
print("\n--- Portfolio Summary ---")
for stock, qty in portfolio.items():
    value = stock_prices[stock] * qty
    total_value += value
    print(f"{stock}: {qty} shares → ${value}")

print(f"\nTotal Investment Value: ${total_value}")

# Optional: Save to file
save_choice = input("\nSave results to file? (y/n): ").lower()
if save_choice == "y":
    with open("portfolio.csv", "w") as f:
        f.write("Stock,Quantity,Value\n")
        for stock, qty in portfolio.items():
            f.write(f"{stock},{qty},{stock_prices[stock] * qty}\n")
        f.write(f"Total,,{total_value}\n")
    print("Portfolio saved to portfolio.csv")
