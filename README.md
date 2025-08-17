# Finding-the-value-of-pi-
this problem is listed in chapter 1 Python Programming And Numerical Methods: A Guide For Engineers And Scientists — Python Numerical Methods
import math
sum=0
base_number=4
second_base=396
for i in range(0,1):
    number=4*i
    fact=math.factorial(i)
    result=math.pow(second_base, number)
    sum+=((2*math.sqrt(2))/9801)*((1103+(26930*i)*4*math.factorial(i))/(math.pow(fact,4)*result))
  pi=1/sum
  print(pi)
  print(math.pi)
