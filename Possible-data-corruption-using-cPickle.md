Classification
--------------------------

* **Affected Components** : cPickle

* **Operating System** : Linux

* **Python Versions** : 2.6.x, 2.7.x

* **Reproducible** : Yes


Source code 
--------------------------

```python
import os
import cPickle as pickle
import sys
import traceback

random_string = os.urandom(int(2147483648))
print ("STRING-LENGTH-1=%r") % (len(random_string))

fout = open('test.pickle', 'wb')

try:
    pickle.dump(random_string, fout)
except Exception as e:
    print "###### ERROR-WRITE ######"
    print sys.exc_info()[0]
    raise

fout.close()

fin = open('test.pickle', 'rb')
try:
    random_string2 = pickle.load(fin)
except Exception as e:
    print "###### ERROR-READ ######"
    print sys.exc_info()[0]
    raise

print ("STRING-LENGTH-2=%r") % (len(random_string2))
print random_string == random_string2

sys.exit(0)
```


Steps to Produce/Reproduce
--------------------------

To reproduce the problem copy the `source code` in a file and execute the script using the following command syntax:

```python
$ python -OOBRtt test.py
```

Alternatively you can open python in interactive mode:

```python
$ python -OOBRtt <press enter>
```
Then copy the lines of code into the interpreter.  


Description
-----------

Executing the code using an object within the 32bit limit does not generate error.

pickle on  ```debian 7 x64```

LIMIT = 2147483648 -1 = 2147483647 (32bit integer object)

TEST WITH STRING SIZE "2147483647"


Code output:

```
STRING-LENGTH-1=2147483647
STRING-LENGTH-2=2147483647
True
```

But if we use an object bigger than a 32bit object we have an unexpected error.

```
STRING-LENGTH-1=2147483648
###### ERROR-WRITE ######
<type 'exceptions.SystemError'>
Traceback (most recent call last):
  File "test.py", line 18, in <module>
    pickle.dump(random_string, fout)
SystemError: error return without exception set
```

First problem is that there was an error inside the C library of ```cPickle``` and there wan nothing in the code to intercept it therefore has been reported by the operating system, meaning that an error could also lead in particular conditions to system error or to Overflows putting the security of the whole system at risk.

Then the fact that there is an unexpected error means that if an object is created and dumped to disk, then read again by ```cPickle```, there is a strong possibility that the data stream will be truncated without warning at a size compatible with 32bit systems ***even in 64bit systems*** leading to significant data corruption.


Workaround
-----------


We are not aware on any **easy** solution other than trying to avoid using ```'cPickle'``` in cases like the one examined.



Secure Implementation
-----------


##### WORK IN PROGRESS


References
-----------

[Python pickle][01]
[01]:https://docs.python.org/2/library/pickle.html

