Welcome to the Lessons wiki!

# Basics

## For

## Sorting

```
input()  # skip
ln = input() or '0'
temps = [int(s) for s in ln.split()]
temps.sort(key = lambda x: (abs(x),-x))
#print(temps, file=sys.stderr)
print(temps[0])
````
## Small Stuff

Betrag: abs()