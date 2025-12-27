# Python
Basic Python Programs for Beginners

'''PGMs IN CLASS'''
# 1) WAP to print square of an integer number.
a=int(input("Enter the no.:"))
print(a**2)

# 2) WAP to reverse the string.
r = input("Enter the string: ")
print(r[::-1])

# 3) WAP to find area of rectangle.
l = int(input("Enter the length: "))
b = int(input("Enter the breadth: "))
print(l*b)

# 4) WAP to print sum, difference, product of 3 integer number.
x = int(input("Enter the number: "))
y = int(input("Enter the number: "))
z = int(input("Enter the number: "))
print('Sum = ',x+y+z)
print('Difference = ',x-y-z)
print('Product = ',x*y*z)

# 5) WAP to print the first value of a list collection.
a = eval(input("Enter the list: "))
print(a[0])

# 6) WAP to print square of an integer number only if it is even number.
a=int(input("Enter the no.:"))
if a%2==0:
    print(a**2)
    
# 7) WAP to print the string only if it is having more than 6 characters.
c=input("Enter the String:")
if len(c)>6:
    print(c)

# 8) WAP to print  first character of a string only if the length of the string is even and more than 10 characters.
c=input("Enter the String:")
if len(c)%2==0 and len(c)>10:
    print(c[0])
    
# 9) WAP to print the cube of the integer only if it is present at 1st position of a list collection.
l=eval(input("Enter the list:"))
if type(l[0])==int:
    print(l[0]**3)
  
# 10) WAP to print last character of the string only if it is upper case character.
s=input("Enter the string:")
if 'A' <= s[-1] <= 'Z':
    print(s[-1])

'''TEST / ASSIGNMENT QUESTIONS(11-20)'''
# 11) WAP to print square of an integer number only if it is even number.
a=int(input("Enter the no.:"))
if a%2==0:
    print(a**2)

# 12) WAP to check wheather the character is vowel or not.
c=input("Enter the character: ")
if c in 'AEIOUaeiou':
    print("vowel")

# 13) WAP to print ASCII value of a character only if it is upper case.
c=input("Enter the character: ")
if 'A' <= c <= 'Z':
     print(ord(c))

# 14) WAP to print the cube of the number only if it is divisible by 9 or 6.
num = int(input("Enter a number: "))
if num % 9 == 0 or num % 6 == 0:
    print("Cube:", num ** 3)
    
# 15) WAP to check whether the given integer is 3 Digit number.
n = int(input("Enter a number: "))
if 100 <= n <= 999:
    print("It is a 3-digit number")

# 16) WAP to check whether the last digit of a given number is 5.
n = int(input("Enter a number: "))
if n % 10 == 5:                     # if int(str(n)[-1])==5:
    print("Last digit is 5")

# 17) WAP to check whether the given data is float.
d = input("Enter any data: ")
if type(d) == float:
    print("It is a float value")
    
# 18) WAP to check whether the data is single value data.
d = input("Enter data: ")
if type(d) in [int,float,complex,bool]:
    print("It is single value data")
    
# 19) WAP to check whether the given character is digit or not.
c = input("Enter a character: ")
if '0' <= c<= '9':
    print("It is a digit")
    
# 20) WAP to check whether the given integer is multiple of 3.
n = int(input("Enter a number: "))
if n % 3 == 0:
    print("It is multiple of 3")
    
'''PGMs IN CLASS'''
# 21) WAP to check whether the given integer number is even or odd.
a = int(input("Enter the no.:"))
if a%2==0:
    print("Even number")
else:
    print("Odd number")
    
# 22) WAP to check wheather the given value is Mutable or Immutable
a = eval(input("Enter the value:"))
if type(a) in [list, set, dict]:
    print("Mutable")
else:
    print("immutable")
    
# 23) WAP to print first character of a string only if the last character of the string is digit if not print the string as it is.
s = input("enter the string; ")
if '0' <= s[-1] <= '9':
    print(a[0])
else:
    print(a)

# 24) WAP to print the string as it is if it consists of a middle character if not print the reverse string.
s = input("Enter the string: ")
if len(s)%2 == 1:
    print(s)
else:
    print(s[::-1])

# 25) WAP to check wheather the last value of the tuple is a string with more than 3 characters.
t = eval(input("Enter the tuple: "))
if type(t[-1]) == str and len(t[-1]) > 3:
    print("Greater than 3")
else:
    print(t)

# 26) WAP to check wheather the required key is present in dictionary or not.
k = eval(input("Enter the key:"))
d = eval(input("Enter the Dictionary:"))
if k in d:
    print("key is present")
else:
    print("key is not present")

# 27) WAP to check wheather the entered character is special character or not.
#     (the special character statement should be in the program)
a = input("Enter the string: ")
if not('0'<=a<='9' or 'a'<=a<='z' or 'A'<=a<='Z'):
    print("Special character")
else:
    print("Not a special character")
    
# 28) WAP to check wheather the string is palindrome or not.
s=input("enter the string: ")
if s== s[::-1]:
    print("Palindrome")
else:
    print("Not a Palindrome")

# 29) WAP to check wheather the given character is upper case or lower case or digit or special character.
c = input("Enter the character:")
if 'A' <= c <= 'Z':
    print("Upper Case")
elif 'a' <= c <= 'z':
    print("Lower case")
elif '0' <= c <= '9':
    print("Digit")
else:
    print("Special character")

# 30) WAP to consider an integer input and check wheather the number is having single digit or double digit or triple digit.
n = int(input("Enter the number: "))
if 0 <= n < 10:
    print("Single Digit")
elif 9 < n < 100:
    print("Double Digit")
elif 99 < n < 1000:
    print("Triple Digit")
else:
    print("Greater than 3 digits")

# 31) WAP to find the greatest of 3 integer unique numbers.
a = int(input("Enter the Number:"))
b = int(input("Enter the Number:"))
c = int(input("Enter the Number:"))
if a > b and a > c:
    print(a,"Is greater")
elif b > a and b > c:
    print(b,"Is greater")
else:
    print(c,"Is greater")

# 32) Connsider a list input and print the first value if it is string, if the 1st value is integer print the 
#     remainder when it is divisible by 5, if it is a complex number add 2025 to it, if not print reversed list.
a = eval(input("Enter the list: "))
if type(a[0]) == str:
    print(a[0])
elif type(a[0]) == int:
    print (a[0] % 5)
elif type(a[0]) == complex:
    print (a[0] + 2025)
else:
    print (a[::-1])

# 33) Consider a character input if it is uppercase character convert it into lower case character, if it is lower 
# case character convert it into uppercase character, if it is a digit print the reminder when it is divisible by 3 
# else if it is a special character print its ASCII value.
c = input("Enter the character: ")
if 'A' <= c <= 'Z':
    print(chr(ord(c)+32))
elif 'a' <= c <= 'z':
    print(chr(ord(c)-32))
elif '0' <= c <= '9':
    print(int(c)%3)
else:
    print(ord(c))

# 34) WAP to check the given points are lying in which co-ordinates.
x = int(input("Enter the x-axis: "))
y = int(input("Enter the y-axis: "))
if x>0 and y>0:
    print("1st quardient")
elif x<0 and y>0:
    print("2nd quardient")
elif x<0 and y<0:
    print("3rd quardient")
elif x>0 and y<0:
    print("4th quardient")
elif x == 0 and y == 0:
    print("At Origin")
elif x==0:
    print("point lies on Y-Axis")
elif y==0:
    print("point lies on X-Axis")

# 35) WAP to print the square of an integer number only if it is even number present at first position of list and 
# divisible by 18.
n = eval(input("Enter the list: "))
if type(n[0]) == int:
    if n[0]%2 == 0:
        if n[0]%18 == 0:
            print(n[0] ** 2)
        else:
            print("Not divisible by 18")
    else:
        print("Not an even number")
else:
    print("First position is not number")

# 36) Consider a string input and print the string only if it is palindrome, starting with an upper case character
# and ending with vowel and having minimum 3 character.
s = input("Enter the String: ")
if s == s[::-1]:
    if 'A' <= s[0] <= 'Z':
        if s[-1] in 'AEIOUaeiou':
            if len(s) >= 3:
                print(s)
            else:
                print("Less than 3 Character")
        else:
            print("Not a vowel")
    else:
        print("Not Upper Case")
else:
    print("Not a palindrome")

# 37) Consider marks of a student in 6 subjects display the result with a message based on percentage, find 
# percentage only if a student have scored more than 35 in all the subjects.
m1 = int(input("Enter Subject1 marks: "))
m2 = int(input("Enter Subject2 marks: "))
m3 = int(input("Enter Subject3 marks: "))
m4 = int(input("Enter Subject4 marks: "))
m5 = int(input("Enter Subject5 marks: "))
m6 = int(input("Enter Subject6 marks: "))
if m1>35 and m2>35 and m3>35 and m4>35 and m5>35 and m6>35:
    p = (m1+m2+m3+m4+m5+m6)/6
    print(p)
    if p >= 90:
        print(p,"Distinction")
    elif p >= 80:
        print(p,"Outstanding")
    elif p >= 70:
        print(p,"First Class")
    elif p >= 60:
        print(p,"Second Class")
    elif p >= 50:
        print(p,"Politicion")
    elif p >= 40:
        print(p,"Business Man")
    elif p >= 35:
        print(p,"Pass")
else:
    print("Revaluation")

# 38) WAP to find the greatest of 4 integer unique number (only 2 numbers can be compared in single if condition).
a = int(input("Enter the 1st number: "))
b = int(input("Enter the 2nd number: "))
c = int(input("Enter the 3rd number: "))
d = int(input("Enter the 4th number: "))
if a>b:
    if a>c:
        if a>d:
            print(a,"is Greatest")
        else:
            print(d,"is Greatest")
    elif c>d:
        print(c,"is Greatest")
    else:
        print(d,"is Greatest")
else:
    if b>c:
        if b>d:
            print(b,"is Greatest")
        else:
            print(d,"is Greatest")
    elif c>d:
        print(c,"is Greatest") 
    else:
        print(d,"is Greatest")

# 39) WAP to check wheather the given character is vowel or consonent.
x = input("Enter the character: ")
if x in 'AEIOUaeiou':
    print("Vowel")
else:
    print("Consonent")

# 40) WAP to reverse the value only if the length of the value is even.
a = input("Enter the value: ")
if len(a)%2 == 0:
    print(a[::-1])
else:
    print("Not EVEN")

# 41) WAP to check whether the 1st digit of an integer is even or odd.
n = int(input("Enter the number: "))
x = str(n)
if int(x[0]) % 2 == 0:
    print("1st digit is EVEN")
else:
    print("1st digit is ODD")
    
# 42) WAP to check whether the given integer is palindrome or not.
n = int(input("Enter the number: "))
y = str(n)
if y == y[::-1]:
    print("Palindrome")
else:
    print("Not a Palindrome")

# 43) WAP to consider a string input and check whether ASCII value of 1st character is even or odd.
z = input("Enter the String: ")
if ord(z[0]) % 2 == 0:
    print("Even")
else:
    print("ODD")
    
# 44) Consider a list input print the value at even index only if the length is odd if the length is even print the 
# value at odd index.
x = eval(input("Enter the list: "))
if len(x) % 2 == 1:
    print(x[0::2])
else:
    print(x[1::2])

# 45) Consider two inputs check whether both the values are pointing towards same memory or not.
x = input("Enter the value: ")
y = input("Enter the value: ")
if id(x) == id(y):		# if x in y:
    print("Same memory")
else:
    print("Different memory")
    
# 46) Consider a tuple of length 2 and check whether the tuple is homogenous or heterogenous.
z = eval(input("Enter the tuple: "))
if type(z[0]) == type(z[1]):
    print("Homogenous")
else:
    print("Heterogenous")

# 47) WAP to check whether the given integer number is positive or negative or zero.
x = int(input("Enter the number: "))
if x > 0:
    print("Positive")
elif x < 0:
    print("Negative")
else:
    print("Zero")

# 48) WAP to check whether the given string is a keyword or not.
import keyword
x = input("Enter the string: ")
y = keyword.kwlist
if x in y:
    print("It's a Keyword")
else:
    print("It's not a Keyword")

# 49) WAP to print 'RADHEY' for 10 times.
i=1
while i<=10:
    print('RADHEY')
    i=i+1

# 50) WAP to print 'RCB' for 10 times.
i=1
while i<=10:
    print('RCB')
    i=i+1

# 51) WAP to print all the even numbers between the range of 0 to 10.
i=0
while i<=10:
    print(i)
    i+=2
    
# 52) WAP to print all the odd numbers between the range 0 to 10.
i=1
while i<=10:
    print(i)
    i+=2

# 53) WAP to find the sum of n natural numbers.
n = int(input("Enter the number: "))
i=1
sum=0
while i<=n:
    sum=sum+i
    i=i+1
print(sum)

# 54) WAP to print all character present in a string collection.
s = input("Enter the string: ")
i = 0
while i < len(s):
    print(s[i])
    i+=1

# 55) WAP to print all the characters present at even index of a string collection.
s = input("Enter the string: ")
i=0
while i<len(s):
    print(s[i])
    i+=2
    
# 56) WAP to print all the characters present in string collection only if it is upper case.
s = input("Enter the string: ")
i=0
while i<len(s):
    if 'A' <= s[i] <= 'Z':
        print(s[i])
    i+=1

# 57) WAP to count the number of upper case and lower case characters seperately present in a string collection.
s = input("Enter the string: ")
uc = 0
lc = 0
i=0
while i<len(s):
    if 'A' <= s[i] <= 'Z':
        uc+=1
    elif 'a' <= s[i] <= 'z':
        lc+=1
    i+=1
print('Upper case: ',uc,'Lower case: ',lc)

# 58) WAP to extract all the lower case characters present in string collection only if it is present at even index.
s = input("Enter the string: ")
e = ''
i=0
while i<len(s):
    if 'a' <= s[i] <= 'z':
        e=e+s[i]
    i+=2
print(e)

# 59) WAP to extract all the characters presnt at even index and odd index seperately from the string collection 
# WITHOUT USING SLICING
s = input("Enter the string: ")
ei = ''
oi = ''
i=0
while i<len(s):
    if i%2==0:
        ei+=s[i]
    else:
        oi+=s[i]
    i+=1
print('Even:',ei, '| Odd: ',oi)

# 60) WAP to reverse a string WITHOUT using slicing
s = input("Enter the string: ")
rev = ''
i=0
while i<len(s):
    rev=s[i]+rev
    i+=1
print(rev)

#### OR 
s = input("Enter the string: ")
rev=''
i=len(s)-1
while i>=0:
    rev=rev+s[i]
    i-=1
print(rev)

#### OR 
s = input("Enter the string: ")
rev = ''
i=-1
while i>-len(s)-1:
    rev = rev + s[i]
    i=i-1
print(rev)


# 61) WAP to check whether the given string is palindrome or not WITHOUT USING SLICING and USE WHILE LOOP.
s = input("Enter the string: ")
rev = ''
i = len(s)-1
while i>0:
    rev += s[i]
    i-=1
if rev == s:
    print("Palindrome")
else:
    print("NOT a Palindrome")

# 62) WAP to revrse an integer without typecasting and WITHOUT USING SLICING.
n = int(input("Enter the number: "))
rev=0
while n!=0:
    ld=n%10
    rev=rev*10+ld
    n=n//10
print(rev)

# 63) WAP to find the sum of all the integer present in list collection.
l=eval(input("Enter the list: "))
sum=0
i=0
while i<len(l):
    if type(l[i]) == int:
        sum=sum+l[i]
    i+=1
print(sum)

# 64) WAP to count the number of digits present in an integer number without typecasting.
n = int(input("Enter the number: "))
c=0
while n!=0:
    c=c+1
    n//=10
print(c)

# 65) WAP to remove duplicates from list collection without converting into set.
n = eval(input("Enter the list: "))
s=[]
i=0
while i<len(n):
    if n[i] not in s:
        s=s+[n[i]]
    i+=1
print(s)

# 66) WAP to extract the vowels and consonants seperately from the string collection using while loop.
s = input("Enter the string: ")
i=0
v=''
c=''
while i<len(s):
    if 'A' <= s[i] <= 'Z' or 'a' <= s[i] <= 'z':
        if s[i] in 'AEIOUaeiou':
            v=v+s[i]
        else:
            c=c+s[i]
    i+=1
print("Vowels:",v,"consonants:",c)
 
# 67) Consider a list input if 1st value of the list is integer print the reverse of the integer or if the 1st value
# of the list is string,list,tuple print the values present inside that collection only if the length of that 
# collection is even or print the values present at odd index if the length of that collection is odd, if the 1st 
# value is not an integer not a list,string or tuple print 'RCB'.
x = eval(input("Enter the list: "))
if type(x[0]) == int:
    y=0
    while x[0]!=0:
        ld=x[0]%10
        y=y*10+ld
        x[0]=x[0]//10
    print(y)
elif type(x[0]) in [str,list,tuple]:
    if len(x[0])%2==0:
        print(x[0][::2])
    else:
        print(x[0][1::2])
else:
    print('RCB')

# 68) input => st1 = '101101101'
#              st2 = '011001000'
#    output => 4.
st1 = '101101101'
st2 = '011001000'
c = 0
if len(st1) == len(st2):
    i=0
    while i< len(st1):
        if st1[i] == st2[i]:
            c=c+1
        i+=1
print(c)

# 69) WAP to find the factorial of a given number.
n = int(input("Enter the number: "))
f=1
while n!=0:
    f=f*n
    n=n-1
print(f)

###OR
n = int(input("Enter the number: "))
f=1
i=1
while i<=n:
    f=f*i
    i+=1
print(f)

# 70) input=> l=[4,3,['birthday','kumar'],'ikshu','singer'.[1,2,3]]
#     output=> [24,6,2,5,6,3]
l=[4,3,['birthday','kumar'],'ikshu','singer',[1,2,3]]
res=[]
i=0
while i<len(l):
    if type(l[i]) == int:
        import math
        f=math.factorial(l[i])
        res.append(f)
    elif type(l[i]) in [str,list,tuple,set,dict]:
        res.append(len(l[i]))
    i+=1
print(res)


# 71) WAP to print 1st 10 odd number using while loop.
c=1
i=1
while i<=10:
    print(i)
    i+=2
    c+=1

# 72) WAP to print 1st 10 natural number using while loop.
i=1
while i<=10:
    print(i)
    i+=1

# 73) WAP to print 1st 10 whole number using while loop.
i=0
while i<10:
    print(i)
    i+=1

# 74) WAP to print 1st 10 integer number and their square using while loop.
i=0
while i<=10:
    print(i,i**2)
    i+=1
    
# 75) WAP to print the series: 10,20,30,........,300.
i=0
while i<=300:
    print(i)
    i+=10

# 76) WAP to print the series: 105,98,91,.......,7.
i=105
while i>=7:
    print(i)
    i-=7

# 77) WAP to print 1st 10 natural number in reverse order using while loop.
i=10
while i>=1:
    print(i)
    i-=1

# 78)  WAP to print sum of 1st 10 natural number using while loop.
i=1
s=0
while i<=10:
    s+=i
    i+=1
print(s)

# 79) WAP to print sum of 1st 10 even number using while loop.
i=0
s=0
c=0
while c<=10:
    s+=i
    i+=2
    c+=1
print(s)

# 80) WAP to print the multiplication table of a number
num = int(input("Enter a number: "))
i=1
while i<=10:
    print(num,'X',i,'=',i*num)
    i+=1

# 81) WAP to store all the factors of an integer number.
num = int(input("Enter a number: "))
i=1
f=[]
while i<=num:
    if num%i == 0:
        f+=[i]
    i+=1
print(f)

# 82) WAP to find the sum of ASCII values of all the special character from a string collection which are present 
# at even index.
s = input("Enter a string: ")
sum = 0
i=0
while i<len(s):
    if not ('A' <= s[i] <= 'Z' or 'a' <= s[i] <= 'z' or '0' <= s[i] <= '9'):
        sum+=ord(s[i])
    i+=2
print(sum)

# 83) WAP to toggle a string. 
# I/P: 'ToMMorrOw No @ PYTHON 1 CLaSS' 
# O/P: 'tOmmORRoW nO @ python 1 clAss'
s = "ToMMorrOw No @ PYTHON 1 CLaSS"
i = 0
p=''
while i<len(s):
    if 'A' <= s[i] <= 'Z':
        p+=(chr(ord(s[i])+32))
    elif 'a' <= s[i] <= 'z':
        p+=(chr(ord(s[i])-32))
    else:
        p+=s[i]
    i+=1
print(p)


# 84) WAP to print all the upper-case character present in a string collection.
s = input("Enter the string:")
for i in s:
    if 'A' <= i <= 'Z':
        print(i)

# 85) WAP to extract all the even integer present in the list collection.
l = eval(input("Enter the list:"))
e=[]
for i in l:
    if type(i) == int:
        if i%2 == 0:
            e+=[i]
print(e)

# 86) WAP to reverse a string without slicing & using FOR loop.
s = input("Enter the string:")
rev=''
for i in s:
    rev = i+rev
print(rev)

# 87) I/P => k=[214,53,'monday','yeshas','retained','vijay','mandya',[1,2,3]]
    # O/P => [1,2,6,6,8,'j',6,2]
k = [214,53,'monday','yeshas','retained','vijay','mandya',[1,2,3]]
out = []
for i in k:
    if type(i) == int:
        r=i%3
        out.append(r)
    elif type(i) in [str,list,tuple,dict]:
        if len(i)%2 == 0:
            out.append(len(i))
        else:
            mi=len(i)//2
            mv=i[mi]
            out.append(mv)
print(out)

# 88) WAP to find the sum of ASCII values of a string collection only if the characters is special character.
s = input("Enter the string: ")
sum = 0
for i in s:
    if not ('A' <= i <= 'Z' or 'a' <= i <= 'z' or '0' <= i <= '9'):
        sum = sum + ord(i)
print(sum)

# 89) WAP to get common values present in alist collection.
l1 = eval(input("Enter the list1:"))
l2 = eval(input("Enter the list2:"))
out=[]
for i in l1:
    if i in l2:
        out.append(i)
print(out)

# 90) WAP to print all the integer items from the given heterogenous list collection.
l = eval(input("Enter the list:"))
o=[]
for i in l:
    if type(i) == int:
        o=o+[i]
print(o)

# 91) WAP to print all the mutable data types from the given tuple collection.
t = eval(input("Enter the tuple:"))
for i in t:
    if type(i) in [list,set,dict]:
        print(i)

# 92) WAP to extract all the string items from the given set collection only if the string starts with character K.
s = eval(input("Enter the set:"))
e=set()
for i in s:
    if type(i) ==str:
        if i[0] == 'k' and i[0] == 'K':
            e.add(i)
print(e)

# 93) Given a dictionary input print each and every key of the dict only if the key is string.
d = eval(input("Enter the dict:"))
for i in d:                             # for i in d.keys()
    if type(i) == str:
        print(i)

# 94) WAP to generate N natural numbers using for loop.
n = int(input("Enter the number:"))
for i in range(1,n+1,1):
    print(i)

# 95) WAP to add all the even number between the range 0 to 100.
s=0
for i in range(0,101,2):                # for i in range(101)
    s=s+i                               #   if i%2==0
print(s)

# 96) WAP to find the factorial of a given number using for loop.
n=int(input("Enter the number:"))
f=1
for i in range(1,n+1):
    f=f*i
print(f)

# 97) WAP to extract all the characters present at even index and odd index present in a string collection using
# for loop
n = input("Enter the String:")
e=''
o=''
for i in range(len(n)):
    if i%2 == 0:
        e=e+n[i]
    else:
        o=o+n[i]
print(e,o)

# 98) WAP to extract all the vowel characters present at add index of a string collection.
s = input("Enter the string:")
e=''
for i in range(len(s)):
    if s[i] in 'AEIOUaeiou' and i%2==0:
        e=e+s[i]
print(e)


# 99) I/P=> s='ABCmnpqrxyz'
#     O/P=> ['ABC','mn','pqr','xyz']
s='ABCmnpqrxyz'
out=[]
word=''
for i in range(len(s)-1):
    if ord(s[i])+1 == ord(s[i+1]):
        word+=s[i]
    else:
        word+=s[i]
        out.append(word)
        word=''
word+=s[i+1]
out.append(word)
print(out)

# 100) s = 'Manual is thumba boring'
#    out = ['Manual','is','thumba','boring']
s = 'Manual is thumba boring'
out = []
e=''
for i in s:
    if i != ' ':
        e+=i
    else:
        out.append(e)
        e=''
out.append(e)
print(out)

# 101) s = 'Python is very easy'
#    out = 'nohtyP si yrev ysae'
s = 'Python is very easy'
out = ''
e = ''
for i in s:
    if i !=' ':
        e=i+e
    else:
        out+=e+' '
        e=''
out+=e
print(out)

# 102) x = 'uta mad beda'
# out = {'uta':3,'mad':3,'beda':4}
x = 'uta mad beda'
ext=x.split()
out={}
for i in x.split():
    out[i]=len(i)
print(out)

## OTHER WAY

x = 'uta mad beda'
out={}
e =''
for i in x:
    if i!=' ':
        e+=i
    else:
        out[e]=len(e)
        e=''
out[e]=len(e)
print(out)

'''TEST / ASSIGNMENT QUESTIONS (103-118) 21/11/2025'''
1. WAP to print all the integers present in a list.
2. WAP to find the length of homogenous tuple without len().
3. WAP to extract all the even numbers present in a list.
4. WAP to remove duplicates from list
5. WAP to reverse a string without using slicing.
6. WAP to extract all the lowercase characters in a string only if the ascii value is even.
7. WAP to check whether the last digit of an integer is even or not.
8. WAP to extract all the key value pairs from the dictionary only if the keys are of string datatype and values are integers.
9. WAP to extract key value pairs from the dictionary only if both keys and values are exactly same.
10. WAP to get the following output. 
	S='power star' 
	Out=('power':'rewop', 'star': 'rats'}
11.WAP to extract all the non default values from a list.
12.WAP to check whether the list is homogenous or not.
13.WAP to replace the space by present in a string
14.WAP to count the number of occurrence of a specified character.
15. Nap to get the following output.
	S='always keep smiling'
	Out=Syawla peek gnilims'

# 103) s = 'ikshu is qt'
#     O/P= 'uhuki si tq'
s = 'ikshu is qt'
res=[]
for i in s.split():
    res.append(i[::-1])
out=' '.join(res)
print(out)

# 104) s = 'class time is up'
# O/P = 'up2 is2 time4 class5'
s = 'class time is up'
res=[]
for i in s.split()[::-1]:
    res.append(i+str(len(i)))
out=' '.join(res)
print(out)
# 105) WAP to check whether the given string has only uppercase character or having other characters also.
s = input("Enter the string: ")
for i in s:
    if not('A' <= i <= 'Z'):
        print("Other characters also present.")
        break
else:
    print("Only Uppercase")

'''OTHER WAY'''

s = input("Enter the string: ")
flag = True
for i in s:
    if not('A' <= i <= 'Z'):
        flag = False
        break
if flag == True:
    print("Only Uppercase")
else:
    print("Other characters also present.")

# 106) WAP to check whether a list consists of only even numbers.
l = eval(input("Enter the list: "))
for i in l:
    if i%2 != 0:
        print("Odd number present")
        break
else:
    print("only even number")

'''OTHER WAY'''

l = eval(input("Enter the list: "))
flag = True
for i in l:
    if i%2 != 0:
        flag = False
        break
if flag == True:
    print("only even numbers")
else:
    print("Odd numbers present")

# 107) Given a list of integers, Check all the integers are positive, assume there are no zero's in it.
l = eval(input("Enter the list: "))
for i in l:
    if i<0:
        print("not positive number")
        break
else:
    print("Positive number")

# 108) WAP to check whether the list is homogenous or heterogenous.
l = eval(input("Enter the list: "))
for i in range(0,len(l)-1):
    if type(l[i]) != type(l[i+1]):
        print("Homogenous List")
        break
else:
    print("Heterogenous List")

# 109) WAP to print numbers from 1 to 20 but skipping multiple of 5 using looping statement.
for i in range(1,21):
    if i%5 == 0:
        continue
    print(i)

# 110) WAP to print all the characters in a string except the vowels using continue.
s = input("Enter the string: ")
for i in s:
    if i in 'AEIOUaeiou':
        continue
    print(i)

# 111) I/P: a=[[10,15],[20,25],[15,30]]
# O/P: [10, 25, 20, 45, 15, 45]
a=[[10,15],[20,25],[15,30]]
out = []
for i in a:
    s=0
    for j in i:
        s=s+j
        out.append(s)
print(out)

# 112) I/P: x = [10,20,30] y = [40,50,60] O/P: [50,70,90].
x = [10,20,30]
y = [40,50,60]
out=[]
for i in x:
    for j in y:
        out.append(i+j)
        y.remove(j)
        break
print(out)

# 113) INFOSIS QUESTION
The government has decided to allot home for homeless people there are N no. of houses built for N no. of peoples to list of integers are given as input first list represents the height of each person, second list represent the capacity of each house, there are two constrains 
i) to allot the house the height must be less than or equal to Capacity of house 
ii) the allotment must be done from first person to last person.
After allotment just display how many persons are not getting houses.


h=eval(input("Enter the list: "))
c=eval(input("Enter the list: "))
for i in h:
    for j in c:
        if i <= j:
            c.remove(j)
            break
print(len(c))

# 114) x = [10,5,4,6,5,1,4,3,2] 
# O/P: [10,6,5,4,3]
x = [10,5,4,6,5,1,4,3,2] 
out = []
for i in range(0,len(x)-1):
    for j in range(i+1,len(x)):
        if x[i] <= x[j]:
            break
    else:
        out.append(x[i])
print(out)

# 115) l = [10,2,8,-20,30,1,1,2,6,2,7] 
# Target = 10 
# O/P = [[10],[2,8],[-20,30],[2,6,2],[1,1,2,6]]
l = [10,2,8,-20,30,1,1,2,6,2,7] 
target = 10
out = []
for i in range(1,len(l)):
    for j in range(0,len(l)-i+1):
        b = l[j:j+i]
        if sum(b) == target:
            out.append(b)
print(out)

# 116) s = '1011011110' if key=1 O/P=['1','0','1','1','0','1','1','1','1','0'] 
#                       if key=2 O/P=['10','01','11','10','01','11','11','11','10']
s = '1011011110'
key=int(input("Enter a number:"))
out=[]
for i in range(0,len(s)-key+1):
    x=s[i:i+key]
    out.append(x)
print(out)

# 117) a='python is eg subject' 
# O/P={}
a='python is eg subject'
out={'o': 'python', 'i': 'is', 'e': 'eg', 'ue': 'subject'}
for i in a.split():
    ext=''
    for j in i:
        if j in 'AEIOUaeiou':
            ext+=j
    out[ext]=i
print(out)

# 118) x='bcaaabbccab' O/P='b4c3a4'
x='bcaaabbccab'
ext=''
for i in range(len(x)):
    if x[i] not in ext:
        c=0
        for j in x:
            if x[i]==j:
                c+=1
        ext+=x[i]+str(c)
print(ext)

# 119) I/P=[100,200,35,40,60]  O/P=[335,235,400,395,375]
n=[100,200,35,40,60]
out=[]
s=sum(n)
for i in n:
    o=s-i
    out.append(o)
print(out)

# 120) list=['hello',18,'take',2.5,'leave',22,789] O/P=[81,22,987]
l=['hello',18,'take',2.5,'leave',22,789]
out=[]
for i in l:
    if type(i)==int:
        x=str(i)
        rev=''
        for j in x:
            rev=j+rev
        out.append(rev)
print(out)

# 121) I/P='aditii pls take leave' 
# O/P={'aditii':['iitida',4,'ali'], 'pls':['slp',0,'ps'], 'take':['ekat',2,'tk'], 'leave':['evael',3,'lae']}
s = 'aditii pls take leave'
out = {}

for i in s.split():
    rev = ''
    for j in i:
        rev = j + rev

    count = 0
    for k in i:
        if k in 'aeiouAEIOU':
            count += 1

    no_vowel = ''
    for l in i:
        if l not in 'aeiouAEIOU':
            no_vowel += l

    out[i] = [rev, count, no_vowel]

print(out)

# 122) WAP to check whether the given number is Strong number or not.
n=int(input("Enter a number:"))
s = 0
for i in str(n):
    f=1
    for j in range(1,int(i)+1):
        f=f*j
    s+=f
if s==n:
    print("Strong Number")
else:
    print("Not a Strong Number")

# 123) WAP to check whether the given number is Armstrong number or not.
num = int(input("Enter a number:"))
n = len(str(num))
s=0
for i in str(num):
    x=int(i)**n
    s+=x
if s==num:
    print("Armstrong number")
else:
    print("Not Armstrong number")

# 124) WAP to check whether the given number is Prime number or not.
num = int(input("Enter a number:"))
for i in range(2,num):
    if num%i==0:
        print("Not a Prime number")
        break
else:
    print("it's a prime number")

# 125) WAP to check whether the given number is Perfect number or not.
n = int(input("enter a number:"))
f=0
for i in range(1,n):
    if n%i==0:
        f+=i
if f==n:
    print("perfect number")
else:
    print("Not a perfect number")

# 126) WAP to check whether the given number is Spy number or not.
num=int(input("Enter a number:"))
s=0
p=1
for i in str(num):
    s+=int(i)
    p*=int(i)
if s==p:
    print("Spy number")
else:
    print("Not a spy number")


