# Python-61
 Python program to find the average of 10 numbers using while loop
count = 0
total = 0.0

while count < 10:
    number = float(input("Enter a real number: "))
    total = total + number
    count = count + 1

avg = total / 10
print("Average is:", avg)

Output:
Enter a real number: 2
Enter a real number: 4
Enter a real number: 6
Enter a real number: 8
Enter a real number: 10
Enter a real number: 12
Enter a real number: 14
Enter a real number: 16
Enter a real number: 18
Enter a real number: 20
Average is: 11.0
