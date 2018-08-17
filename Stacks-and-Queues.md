[Lecture Slides](https://d18ky98rnyall9.cloudfront.net/_3293220668bef735d367a188452c32dc_13StacksAndQueues.pdf?Expires=1534636800&Signature=j0hARZZpp4JE0sKDwbnNgD9daR2nOn7EMIg5gIyT2TBdecLkdBgSDk9NcUrsbxPfe-pcb5I-aPT1yvAy-FGT2~ju36tFlIONRfW0-JJ4vULIE5OZ6eKFd5xwS-DtCUNhfBg3QcLfP563RtMMF3h2LjtjLEg-S22cD3Yf04K0vJQ_&Key-Pair-Id=APKAJLTNE6QMUY6HBC5A)

### stack: LIFO / queue: FIFO
```java
public class LinkedStackOfStrings {
    private Node first = null;
    # an inner class
    private class Node {
        String item;
        Node next;
    }
    public boolean isEmpty() {
        return first == null;
    }
    public void push(String item) {
        Node oldfirst = first;
        first = new Node();
        first.item = item;
        first.next = oldfirst;
    }
    public String pop() {
        String item = first.item;
        first = first.next;
        return item;
    }
}
```
