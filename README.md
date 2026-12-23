# Currency-Converter 

# Currency Converter

print("===== CURRENCY CONVERTER =====")

print("1. INR to USD")
print("2. USD to INR")
print("3. INR to EUR")
print("4. EUR to INR")

choice = int(input("Enter your choice (1-4): "))

amount = float(input("Enter amount: "))

if choice == 1:
    result = amount / 83
    print("Converted Amount:", round(result, 2), "USD")

elif choice == 2:
    result = amount * 83
    print("Converted Amount:", round(result, 2), "INR")

elif choice == 3:
    result = amount / 90
    print("Converted Amount:", round(result, 2), "EUR")

elif choice == 4:
    result = amount * 90
    print("Converted Amount:", round(result, 2), "INR")

else:
    print("Invalid choice!")

