# Python-Class-Task

"""
=====================================================
        PYTHON ASSIGNMENT - 10 QUESTIONS
=====================================================
"""

print("<=====================================>")

print("QUESTION 1 - Student Profile System")

print("<====================================>")

name = input("Enter your name: ")

age = input("Enter your age: ")

city = input("Enter your city: ")

course = input("Enter your course: ")

total_marks = input("Enter total marks: ")

obtained_marks = input("Enter obtained marks: ")

total_marks = int(total_marks)

obtained_marks = int(obtained_marks)

percentage = (obtained_marks / total_marks) * 100

print("Name :", name)

print("Age :", age)

print("City :", city)

print("Course :", course)

print("Percentage :", percentage, "%")

print("\n Data type")

print("Type of name:", type(name))

print("Type of age:", type(age))

print("Type of city:", type(city))

print("Type of course:", type(course))

print("Type of total_marks:", type(total_marks))

print("Type of obtained_marks:", type(obtained_marks))

print("Type of percentage:", type(percentage))


print("<=====================================>")

print("Question 2 — Username Generator")

print("<====================================>")

first_name = input("Enter your first name: ")

last_name = input("Enter your last name: ")

birth_year = input("Enter your birth year: ")

username = first_name + last_name + birth_year

username = username.lower()

length = len(username)

first_character = username[0]

last_character = username[-1]

print("Username :", username)

print("Length :", length)

print("First Character :", first_character)

print("Last Character :", last_character)


print("<=====================================>")

print("Question 3 — Smart Calculator")

print("<====================================>")

num1 = int(input("Enter first number: "))

num2 = int(input("Enter second number: "))

addition = num1 + num2

subtraction = num1 - num2

multiplication = num1 * num2

division = num1 / num2

modulus = num1 % num2

power = num1 ** num2

print("Addition :", addition)

print("Subtraction :", subtraction)

print("Multiplication :", multiplication)

print("Division :", division)

print("Modulus :", modulus)

print("Power :", power)


print("<=====================================>")

print("Question 4 — String Analyzer")

print("<====================================>")

sentence = input("Enter a sentence: ")

uppercase = sentence.upper()

lowercase = sentence.lower()

capitalized = sentence.capitalize()

count_a = sentence.count('a')

replaced = sentence.replace("World", "Python")

reverse = sentence[::-1]

print("Uppercase :", uppercase)

print("Lowercase :", lowercase)

print("Capitalized :", capitalized)

print("Count of a :", count_a)

print("Replaced :", replaced)

print("Reverse :", reverse)


print("<=====================================>")

print("Question 5 — Email Checker System")

print("<====================================>")

email = input("Enter your email: ")

valid_gmail = email.endswith("@gmail.com")

at_position = email.find("@")

username_email = email[:at_position]

email_length = len(email)

print("Valid Gmail :", valid_gmail)

print("Username :", username_email)

print("Length :", email_length)


print("<=====================================>")

print("Question 6 — Shopping Bill Generator")

print("<====================================>")

product_name = input("Enter product name: ")

product_price = float(input("Enter product price: "))

quantity = int(input("Enter quantity: "))

total_bill = product_price * quantity

discount = (total_bill * 10) / 100

final_bill = total_bill - discount

print("Product :", product_name)

print("Quantity :", quantity)

print("Total Bill :", total_bill)

print("Discount :", discount)

print("Final Bill :", final_bill)


print("<=====================================>")

print("Question 7 — Mini Bio Data Card")
print("<====================================>")


bio_name = input("Enter your name: ")

bio_age = input("Enter your age: ")

bio_city = input("Enter your city: ")

bio_course = input("Enter your course: ")

bio_data = "Name :\t" + bio_name + "\n" + "Age :\t" + bio_age + "\n" + "City :\t" + bio_city + "\n" + "Course :\t" + bio_course

print(bio_data)


print("<=====================================>")

print("Question 8 — Password Strength Checker")

print("<====================================>")

password = input("Enter your password: ")

password_length = len(password)

contains_at = "@" in password

first_3_characters = password[:3]

last_3_characters = password[-3:]

print("Password Length :", password_length)

print("Contains @ :", contains_at)

print("First 3 Characters :", first_3_characters)

print("Last 3 Characters :", last_3_characters)


print("<=====================================>")

print("Question 9 — Movie Ticket System")

print("<====================================>")

movie_name = input("Enter movie name: ")

ticket_price = float(input("Enter ticket price: "))

ticket_quantity = int(input("Enter number of tickets: "))

total_amount = ticket_price * ticket_quantity

print("Movie :", movie_name)
print("Tickets :", ticket_quantity)
print("Total Amount :", total_amount)


print("<=====================================>")

print("Question 10 — Online Food Order System")

print("<====================================>")

customer_name = input("Enter customer name: ")

food_item = input("Enter food item: ").capitalize()

food_price = float(input("Enter price: "))

food_quantity = int(input("Enter quantity: "))

food_bill = food_price * food_quantity

delivery_charges = (food_bill * 5) / 100

food_total_bill = food_bill + delivery_charges

print("Customer :", customer_name)

print("Food Item :", food_item)

print("Quantity :", food_quantity)

print("Delivery Charges :", delivery_charges)

print("Total Bill :", food_total_bill)
