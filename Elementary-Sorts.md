[Lecture Slides](https://d18ky98rnyall9.cloudfront.net/_f03960834ff947e41e6b16e8431ab227_21ElementarySorts.pdf?Expires=1539129600&Signature=QmYbMOLrzH1CsqZ2CCBwq~I-lbkdpYxjUm2od5dQQ~4JHzlmqdgBTk1xskFwBvWPsmdNoOk07ZgASXTs-mJn3bS9nTAQXchlHEyTZUdUwX-Y8-lnAppkjjun~l87zOjuI64zQUwKXM~pH9Ay2HLQCDQskibr7~JmtuAAmIoMerQ_&Key-Pair-Id=APKAJLTNE6QMUY6HBC5A)

### selection sort
```java
public class Selection {
    public static void sort(Comparable[] a) {
        int N = a.length;
        for (int i = 0; i < N; i++) {
            int min = i;
            for (int j = i+1; j < N; j++)
            	if (less(a[j], a[min])) min = j;
            exch(a, i, min);
        }
    }
    private static boolean less(Comparable v, Comparable w) {
    	return v.compareTo(w) < 0;
    }
    private static boolean exch(Comparable[] a, int i, int j) {
    	Comparable swap = a[i];
    	a[i] = a[j];
    	a[j] = swap;
    }
}
```
O(N) = (N– 1) + (N– 2) + ... + 1 + 0 ~ N^2 / 2 compares and N exchanges

### insertion sort
```java
public class Insertion {
    public static void sort(Comparable[] a) {
        int N = a.length;
        for (int i = 0; i < N; i++) {
            for (int j = i; j > 0; j--)
            	if (less(a[j], a[j-1])) exch(a, j, j-1);
                else break;
        }
    }
    private static boolean less(Comparable v, Comparable w) {
    	return v.compareTo(w) < 0;
    }
    private static boolean exch(Comparable[] a, int i, int j) {
    	Comparable swap = a[i];
    	a[i] = a[j];
    	a[j] = swap;
    }
}
```
~ 1/4 N^2 compares and ~ 1/4 N^2 exchanges
* best case: ascending order array, N-1 compares, 0 exchanges
* worst case: descending order array, ~ 1/2 N^2 compares, ~ 1/2 N^2 exchanges
* partially-sorted array: number of inversion is <= cN; linear time <= number of exchanges equals the number of inversions 

### shell sort
```java
public class Shell {
    public static void sort(Comparable[] a) {
        int N = a.length;
        int h = 1;
        while (h < N/3) h = 3*h + 1;
        
        while (h >= 1) {
            for (int i = h; i < N; i++) {
                for (int j = i; j >= h && less(a[j], a[j-h]); j -= h)
            	    exch(a, j, j-h);
            }
            h = h/3;
        }
    }
    private static boolean less(Comparable v, Comparable w) {
    	return v.compareTo(w) < 0;
    }
    private static boolean exch(Comparable[] a, int i, int j) {
    	Comparable swap = a[i];
    	a[i] = a[j];
    	a[j] = swap;
    }
}
```
~ 2.5 NlogN