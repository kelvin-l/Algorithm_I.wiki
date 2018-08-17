[Lecture Slides](https://d18ky98rnyall9.cloudfront.net/_b65e7611894ba175de27bd14793f894a_15UnionFind.pdf?Expires=1534636800&Signature=FmY6lpGXXRqO28jpr96zyuZxRTbFjsxIn6x9w6TpKpIMcTDodBB3d3fix1MQBWhOzF0aJ6chsdpi4StwyW7BTopKgyj83DAbT7DYxnYUbpA4zewMoDWrP5bzE7x2jQ2XH2q5n9KAidXg~rZjZcrnBsA42MWqsFWIDMJJT~pJG0I_&Key-Pair-Id=APKAJLTNE6QMUY6HBC5A)

## Dynamic connectivity
Two functions: connection, union
Connected components: { 0 } { 1 4 5 } { 2 3 6 7 }
## Quick find
Data structure: id[ ], p and q are connected if and only if they have the same id
```java
public QuickFindUF(int N) {                          N
    id = new int[N]; 
    for (int i = 0; i < N; i++) 
        id[i] = i; 
    } 
public boolean connected(int p, int q) {             1
    return id[p] == id[q]; 
    } 
public void union(int p, int q) {                    N
    int pid = id[p]; 
    int qid = id[q]; 
    for (int i = 0; i < id.length; i++) 
        if (id[i] == pid) 
            id[i] = qid;
    }
```
N union commands on N objects takes N^2 time
## Quick union
Data structure: id[ ], id[ i ] is parent of i, root of i is id[ id[ id[ ...id[ i ]... ] ] ]
```java
public QuickUnionUF(int N) {                          N
    id = new int[N]; 
    for (int i = 0; i < N; i++) 
        id[i] = i; 
    } 
private int root(int i) {			      depth of i, max N
    while (i != id[i]) i = id[i];
	return i;
    }
public boolean connected(int p, int q) {              1
    return root[p] == root[q]; 
} 
public void union(int p, int q) {                     2N+1 -> N
    int i = root[p]; 
    int j = root[q]; 
    id[i] = j
    }
```
## weighting
 linking root of smaller tree to root of larger tree
```java
public void union(int p, int q) {                    2*lgN + constant
    int i = root[p]; 
    int j = root[q];
    if (i == j) return;
    if (sz[i] < sz[j]) {
	id[i] = j;
        sz[j] += sz[i]; }
    else {
	id[j] = i;
        sz[i] += sz[j]; }
    }
```
## Path compression
When checking the root of p, set the roots of all examined node to that root
```java
private int root(int i) {					    depth of i, max N
    while (i != id[i]) {
	id[i] = id[id[i]];
        i = id[i];
    return i;
    }
```
### M union-find operations on a set of N objects
| algorithm                      | worst-case time |
| ------------------------------ |:---------------:|
| quick-find                     | M N             | 
| quick-union                    | M N             |
| weighted QU                    | N + M logN      |
| QU + path compression          | N + M logN      |
| weighted QU + path compression | N + M lg*N      |