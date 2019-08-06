```python3
class A:
    def __init__(self, a):
       self.a = a
             
 a = A(1)
 b = a 
 a is b
True
 c = A(2)
 a is c
False
 a is A(1)
False
```