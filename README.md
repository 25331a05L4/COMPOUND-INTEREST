

p = float(input("Enter Principal amount: "))
t = float(input("Enter Time: "))
r = float(input("Enter Rate of interest: "))

ci = p * (1 + r / 100) ** t - p

print("Compound Interest:", ci)
