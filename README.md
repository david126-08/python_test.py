# python_test.py
code 
[python_test.py](https://github.com/user-attachments/files/22242660/python_test.py)



city_name = "lagos"        #variable ad data types
str
population = 15000000      
int
coordinates = (6.5244, 3.3792)    
tuple
is_capital = False        
bool
area = 1000 #km
population_Density = population / area      
print(f"city: {city_name}, Type: {type(city_name)}")
print(f"population: {population},Type:{type(population)} ")
print(f"coordinates:{coordinates},Type:{type(coordinates)}")
print(f"is_capital:{is_capital}, Type: {type(is_capital)}")
print(f"population Density:{population_Density} people per km\u00B2:") 

cities = ["Lagos", "Abuja", "Kano", "Ibadan", "port Harcourt"]       #list and basic operation
cities.append("benin city")
cities.insert(2, "kaduna")
cities.remove("Kano")
cities.sort()
print(cities)


city_data ={                     #dictionaries
    "Lagos": {"population": 15000000, "region": "Southwest"},
    "Abuja": {"population": 3000000, "region": "North Central"},
    "Kano": {"population": 4000000, "region": "Northwest"}
}
city_data["Enugu"] = "population", 722000, "region", "Southeast"
city_data["Lagos"] = "population", 16000000, "region", "Southeast"
for city in city_data.keys():
    print(city)

print(city_data["Abuja"])


for numbers in "1 2 3 4 5 6 7 8 9 10":        #for loops
    print(numbers)
for letters in "PYTHON":
    print(letters)


num = 10                           #while loops
while num >= 1:
    print(num)
    num -= 1

num = 1001
while num % 17 != 0:
    num += 1
    print(num)


def classify_tempreture(temp):                   #conditional statement
    if temp > 30:
        return "Hot"
    elif temp >= 20 and temp<= 30: 
        return "warm"
    elif temp >= 10 and temp<= 19:
        return "cool"
    elif temp < 10: 
        return "cold"

print(classify_tempreture(35))
print(classify_tempreture(25))
print(classify_tempreture(15))
print(classify_tempreture(5))


def calculate_distance(x1, y1, x2, y2):          # basic function
    distance = (((x2-x1)**2) + ((y2-y1)**2))**(1/2)
    return distance
print(calculate_distance(0, 0, 3, 4))



def greet_user(name, greeting="Hello"):  #part b
    return f"{greeting}, {name}!"
print(greet_user("john"))
print(greet_user("mary", "Hi"))


def analyze_numbers(numbers):      # part c
    minimum = min(numbers)
    maximum = max(numbers)
    average = sum(numbers) /len(numbers)
    return minimum, maximum, average
result = analyze_numbers([10, 25, 30, 15, 40])             
print("maximum:", result[1])
print("Average:", result[2])



location = "lagos, nigeria, west africa"  #strings
print(location.upper())
places = location.split(",")
print(places)
if "nigeria" in location:
    print("yes, 'nigeria' is in the location")
else:
    print("no, 'nigeria' is not in the location")
new_location = location.replace("west africa", "western africa")
print(new_location)
print(location.count("a"))


numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]  #list comprehenions        #47
squares = [n**2 for n in numbers]
print(squares)
evens = [n for n in numbers if n % 2 ==0]
print(evens)
greater_than = [n for n in numbers if n > 5]
print(greater_than)

try:
    num1 = float(input("Enter the first number: "))
    num2 = float(input("Enter the second number "))
    result = num1 / num2
    print("Result of division:", result)
except ValueError :
    print("Error: Please enter a valid number .")

except ZeroDivisionError :
    print("Error: Cannot divide by zero. ")
finally:
    print("Calculation completed")
  

















    



