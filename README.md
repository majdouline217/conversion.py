# conversion.py
choix = input("Sens (1: C -> F/K, 2: F -> C/K) : ").strip()

try:
    val = float(input("Température : "))
except ValueError:
    print("Erreur : valeur invalide.")
    exit()

if choix == "2":
    c = (val - 32) * 5 / 9
    f = val
else:
    c = val
    f = c * 9 / 5 + 32

k = c + 273.15
print(f"{c}°C = {f}°F = {k}K")
