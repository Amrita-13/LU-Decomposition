# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
```

1. Start the program.
2. Import the `os` and `numpy` libraries.
3. Set the OpenBLAS thread count to 1.
4. Import the `lu` function from the `scipy.linalg` library.
5. Get the input matrix A from the user.
6. Apply the LU decomposition function to matrix A.
7. Obtain the three matrices P, L and U, where:
   - P represents the permutation matrix.
   - L represents the lower triangular matrix.
   - U represents the upper triangular matrix.
8. Display the lower triangular matrix L.
9. Display the upper triangular matrix U.
10. Stop the program.

```
## Program:
(i) To find the L and U matrix
```
/*
Program to find the L and U matrix.
Developed by: Amrita B S
RegisterNumber:212225100002
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A = np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)
*/
```
(ii) To find the LU Decomposition of a matrix
```
/*
Program to find the LU Decomposition of a matrix.
Developed by: Amrita B S
RegisterNumber:212225100002
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu_factor, lu_solve
A = np.array(eval(input()))
b = np.array(eval(input()))
lu, piv = lu_factor(A)
X = lu_solve((lu , piv),b)
print(X)
*/
```

## Output:
<img width="1243" height="872" alt="image" src="https://github.com/user-attachments/assets/e52519f5-57c5-4d14-92ae-22def2f3d3f4" />
<img width="1327" height="847" alt="image" src="https://github.com/user-attachments/assets/28c24dd2-2c15-468e-b7b2-06ef7590e06e" />


## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.

