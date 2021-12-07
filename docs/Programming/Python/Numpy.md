---
date updated: '2021-10-14T21:38:07+02:00'

---

# Arrays

Due to everything in python being object and being able to do this:

```python
list = [ True, 99, 'hello', 5.1, b"8"]
```

normal arrays in python are very slow and shit so we use numpy Arrays

```python
import numpy as np
```

## Create Arrays

### From List

```python
A = np.array([7, 8, 9, 10,])
# array([ 7,  8,  9, 10]
B = np.array([
    [1.1, 1.2, 1.3],
    [1.4, 1.5, 1.6],
])
# array([[1.1, 1.2, 1.3],
#       [1.4, 1.5, 1.6]])
```

### Random

```python
np.random.seed(0)  # seed for reproducibility

x1 = np.random.randint(10, size=6)  # One-dimensional array
x2 = np.random.randint(10, size=(3, 4))  # Two-dimensional array
x3 = np.random.randint(10, size=(3, 4, 5))  # Three-dimensional array
```

### Other

```python
np.linspace(0, 9, 12) # start, end, number of elements
# array([0.        , 0.81818182, 1.63636364, 2.45454545, 3.27272727,
#       4.09090909, 4.90909091, 5.72727273, 6.54545455, 7.36363636,
#       8.18181818, 9.        ])

np.arange(0, 1, 0.05) # start, end (exlusive), stepsize
# array([0.  , 0.05, 0.1 , 0.15, 0.2 , 0.25, 0.3 , 0.35, 0.4 , 0.45, 0.5 ,
#       0.55, 0.6 , 0.65, 0.7 , 0.75, 0.8 , 0.85, 0.9 , 0.95])

np.ones(6) # just out of ones
```

### With specified datatype

```python
np.arange(0, 1, 0.05, dtype="int8")
```

## Attributes

```python
x1 = np.random.randint(10, size=6)  # One-dimensional array
x2 = np.random.randint(10, size=(3, 4))  # Two-dimensional array
x3 = np.random.randint(10, size=(3, 4, 5))  # Three-dimensional array

x2.shape
# (3, 4), amount of elements in each dimension

x3.ndim
# 3, amount of dimensions

x3.size
# 60, amount of elements
```

### Memory

```python
x2.itemsize # Length of one array element in bytes
x2.nbytes # Length of array in bytes
```

## Data Access

```python
x2[0, :] # First row
x2[:,0] # First column
x2[:2] # First 2 rows
x2[:, 1:3] # second and third column
```

## Calculate

`numpy` uses vectorised fucntions, so called  `ufuncs` (_universal functions_) to make calculations faster. They include:

- arithmetische Operationen (`+, -, *, /, //, **, %`)
- Logarithmus und Exponentialfunktion
- Trigonometrische Funktionen
- Aggregation (`min`, `max`, `sum`, `std`, ..)

```python
print(x2)
# array([[3, 5, 2, 4],
#       [7, 6, 8, 8],
#       [1, 6, 7, 7]])
x2.sum()
# or 
np.sum(x2)
# equls 64

x = np.arange(4)
print("x     =", x) # [0 1 2 3]
print("x + 5 =", x + 5) # [5 6 7 8]
print("x - 5 =", x - 5) # [-5 -4 -3 -2]
print("x * 2 =", x * 2) # [0 2 4 6]
print("x / 2 =", x / 2) # [ 0.   0.5  1.   1.5]
print("x // 2 =", x // 2)  # floor division [0 0 1 1]
print("-x     = ", -x) # [ 0 -1 -2 -3]
print("x ** 2 = ", x ** 2) # [0 1 4 9]
print("x % 2  = ", x % 2) # [0 1 0 1]
```

You can also use boolean operators that produce interesting results:

```python
x = np.array([1, 2, 3, 4, 5])
x < 3 # array([ True,  True, False, False, False], dtype=bool)

# are there any values greater than 8? 
np.any(x > 8)
```

To count the number of `True` entries in a Boolean array, `np.count_nonzero` is useful:

```python
# how many values less than 6?
np.count_nonzero(x < 6) # 8
```

### Broadcasting

Numpy offers so called broadcasting so calculations with different sized Arrays can be done.
![[Pasted image 20211013205943.png]]

## Masking

A one-dimensional array filled with all the values that meet this condition is returned.

```python
print(x)
# array([[5, 0, 3, 3],
#       [7, 9, 3, 5],
#       [2, 4, 7, 6]])
x[x < 5]
# array([0, 3, 3, 3, 2, 4])
```

## Reshaping

```python
x = np.array([1, 2, 3])

# row vector via reshape
x.reshape((1, 3))

# column vector via reshape 
x.reshape((3, 1))
```

## Fancy indexing

Fancy indexing is conceptually simple: it means passing an array of indices to access multiple array elements at once.

```python
x = np.array(10)
ind = np.array(2)

x[ind] # array([0, 1, 2])
```

Also works for multiple dimensions.

```python
x = np.arange(12).reshape((3, 4))
row = np.array([0, 1, 2])
col = np.array([2, 1, 3])
x[row, col] # array([ 2,  5, 11])
```

You can combine fancy and simple indices.

```python
x = np.arange(12).reshape((3, 4))
x[2, [2, 0, 1]] # array([10,  8,  9])
```
