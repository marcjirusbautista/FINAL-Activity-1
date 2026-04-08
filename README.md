# FINAL-Activity-1

#Part 1: Identify & Create (Warm-up)

# 1. Tuple
fruits = ("banana", "pineapple", "mango", "grapes", "watermelon")

# 2. List
tasks = ["wake up", "eat breakfast", "jogging", "study", "sleep"]

# 3. Set
numbers = {1, 2, 3, 4, 5,6,7,8,9,10}

# 4. Dictionary
student = {"name": "Marc", "age": 19, "course": "BSIT"}
---------------------------------------------
Part 2: Manipulation Challenge

#List Tasks:

tasks.append("exercise")

tasks.remove("study")

tasks.sort()

print(tasks)

#Tuple Tasks:

fruits[0] = "banana"
#explain: this will be error because tuple is immutable

#Set Tasks:

numbers.add(5)

numbers.remove(2)

new_set = {1, 2, 2, 3, 3, 4}
print(new_set)

print(numbers)

#Dictionary Tasks:

student["grade"] = "V"

student["age"] = 19

print(student.keys())
print(student.values())
