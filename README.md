# Password-strength-checker-python-code
A Python program that checks the strength of the password 
     FEATURES
     
     1.Checks for uppercase and lowercase letters
     2.checks if the password contains digits
     3.Checks if the password contains special characters
     4.Analyses the strength of the password
##CODE
```python
password=input("enter password") #accepts password as input from the user
has_upper = False
has_lower = False
has_digit = False
has_special = False
score=0
for char in password:
    if char.isupper(): #checks if the password has uppercase letters
        has_upper=True   
    if char.islower(): #checks if the password has lower case letters
        has_lower=True  
    if char.isdigit(): #checks if the password contains digits
        has_digit=True    
    if char in "#$%&@": #checks if the password contains special characters
        has_special=True 
#password strength analyzer
# score +1 is added if the above conditions are satisfied       
if has_upper:
   score+=1
if has_lower:
     score+=1
if has_digit:
    score+=1
if has_special:
     score+=1
#predicts the strength based on the score              
if score<2:
    print("password is weak") 
elif score<=3:
      print("password is medium") 
else:
    print("Password is strong")       ```
