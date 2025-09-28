# pandas
import pandas as pd 
import numpy as np

# series 
a=[4,26,89,53]
b=(5,8,32,56,45)
ser1=pd.Series(a)# series made from list
ser2=pd.Series(b)#seies made from tuple 
print(ser1)
print(ser2)
c={"a":10,"b":'ball',"c":'cat','d':45,'e':'eye'}
ser3=pd.Series(c)
print(ser3)

ser1[1:3]
ser3=['b':'e']

mylist=[["rahul","V",12],["sanjay","IX",20],["aysha","VI",13],["nisarg","X",80]]
df=DataFrame(mylist,columns=['name','class','roll'])
df
df['name']
df[['name',"class"]]
