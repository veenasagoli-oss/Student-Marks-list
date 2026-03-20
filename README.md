#mini project 1
#student marks Grade or Calculator


name = input("enter student name: ")
m1 = int(input("enter marks 1: "))
m2 = int(input("enter marks 2: "))
m3 = int(input("enter marks 3: "))


total = m1 + m2 + m3
avg = total / 3
print("name:", name)
print("total:", total)
print("average:", avg)

if avg >= 75:
	print("Grade:  A")
elif avg >= 50:
	print("Grade:  B")
else :
	print("Grade:  C")
