[Lecture Slides](https://d18ky98rnyall9.cloudfront.net/_9e4b178fa46f2b27f7beefbc5b1d2727_14AnalysisOfAlgorithms.pdf?Expires=1534636800&Signature=dvU4WrgnJJQSuR49mk4WU-nAOMxhVgKE2ls1LeYT4nAclGEypsh~W~VRJIf6LySeadkavMddIErCZny28QQmPFGdZtQ91SniEoKHrFKs0S3tR3D60Eo24UBfaddMNlzEDPNifQ57jSNO7tnuhwjh2Wn-X8yuFbk6DTepnXmJiEo_&Key-Pair-Id=APKAJLTNE6QMUY6HBC5A)

## Observations, then make predictions
### 3-Sum problem
```java
# brute-force algorithm, O(n) = n^3

public static int count(int[] a) {
    int N = a.length;
    int count = 0;
    for (i = 0; i < N; i++) {
        for (j = i+1; j < N; j++) {
        	for (k = j + 1; k < N; k++) {
        		if (a[i] + a[j] + a[k] == 0) count++
        	}
        }
    }
}
```
doubling hypothesis: running time is about `a * N^b`, with b = lg ratio, then estimate `a` by experiments
## Mathematical Models
estimate a discrete sum with calculus:
![image](https://user-images.githubusercontent.com/26473639/43998493-94149866-9dbc-11e8-8117-36addb3368c0.png)
## Order-of-Growth Classifications
![image](https://user-images.githubusercontent.com/26473639/43998567-f2d3cbaa-9dbd-11e8-96e3-9cdc1e9a07aa.png)
```java
public static int binarySearch(int[] a, int key) {
    int lo = 0, hi = a.length-1;
    while (lo <= hi) {
    	int mid = lo + (hi - lo) / 2;
    	if (key < a[mid]) hi = mid - 1;
    	else if (key > a[mid]) lo = mid + 1;
    	else return mid;
    }
    return -1;
}
```
```
# proof
T(N) <= T(N/2) + 1
     <= T(N/4) + 1 + 1
     <= T(N/8) + 1 + 1 + 1
     ...
     <= T(N/N) + lg N = 1 + lg N
```
### N^2*logN algorithm for 3-Sum problem
1. sort array[N], NlogN
2. binary search for each a[i], a[j] pair

 
