[Lecture Slides](https://d18ky98rnyall9.cloudfront.net/_3293220668bef735d367a188452c32dc_13StacksAndQueues.pdf?Expires=1534636800&Signature=j0hARZZpp4JE0sKDwbnNgD9daR2nOn7EMIg5gIyT2TBdecLkdBgSDk9NcUrsbxPfe-pcb5I-aPT1yvAy-FGT2~ju36tFlIONRfW0-JJ4vULIE5OZ6eKFd5xwS-DtCUNhfBg3QcLfP563RtMMF3h2LjtjLEg-S22cD3Yf04K0vJQ_&Key-Pair-Id=APKAJLTNE6QMUY6HBC5A)

### stack: LIFO
```java
## linked list implementation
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
```java
## array implementation
public class FixedCapacityStackOfStrings {
    private String[] s;
    private int N = 0;

    public FixedCapacityStackOfStrings(int capacity) {
        s = new String[capacity];
    }
    public boolean isEmpty() {
        return N == 0;
    }
    public void push(String item) {
        s[N++] = item;
    }
    public String pop() {
        String item = s[--N];
        s[N] = null;    ### avoid loitering
        return item;
    }
}
```
### Resizing Arrays
* growing array:
```java
public ResizingArrayStackOfStrings() {
    public void push(String item) {
        if (N = s.length) resize(2 * s.length);
        s[N++] = item;
    }
    private void resize(int capacity) {
        String[] copy = new String[capacity];
        for (int i  = 0; i < N; i++)
            copy[i] = s[i];
        s = copy;
    }
}
```
Time: N + (2+4+8+..+N) ~ 3N
* shrinking array:
```java
public String pop() {
    String item = s[--N];
    if (N > 0 && N == s.length/4) resize(s.length/2);
    return item;
}
```
Array is between 25% and 100% full.
* array stack: individual operation fast, but unstable, every operation takes constant amortized time.
* linked list stack: assure every operation works, extra time and space to deal with the links.
### queue: FIFO
```java
## Linked List implementation
public class LinkedQueueOfStrings {
    private Node first, last;

    private class Node {
	String item;
	Node next;
    }
    public boolean isEmpty() {
	return first == null;
    }
    public void enqueue(String item) {
	Node oldlast = last;
	last = new Node();
	last.item = item;
	last.next = null;
	if (isEmpty()) first = last;
	else oldlast.next = last;
    }
    public String dequeue() {
	String item = first.item;
	first = first.next;
	if (isEmpty()) last = null;
	return item;
    }
}
```
```java
## array implementation
public class FixedCapacityQueueOfStrings {
	private String[] s;
	private int head;
	private int tail;

	public FixedCapacityQueueOfStrings(int capacity) {
		s = new String[capacity]
		head = -1;
		tail = -1;
	}
	public boolean isEmpty() {
		return (head == -1 && tail == -1);
	}
	public void enqueue(String item) {
		if ((tail+1)%capacity == head) {
			throw new IllegalStateException("Queue is full");
		}
		else if (isEmpty()) {
			head++;
			tail++;
			s[tail] = item;
		}
		else {
			tail = (tail+1)%capacity;
			s[tail] = item;
		}
	}
	public String dequeue() {
		String item = null;
		if (isEmpty()) throw new IllegalStateException("Queue is empty");
		else if (head == tail) {
			item = s[head];
			head = -1;
			tail = -1;
		}
		else {
			item = s[head];
			head = (head+1)%capacity;
		}
		return item;
	}
}
```

### Generics
when defining public class, instead of `LinkedStackOfStrings`, use `Stack<Item>`, and replace all `String` with `Item`, `Item` could be Integer, String, etc.

### Iterators
```java
## interface
public interface Iterable<Item> {
    Iterator<Item> iterator();
}
public interface Iterator<Item> {
    boolean hasNext();
    Item next();
}
```
```java
## client implementation
for (String s: stack) StdOut.println(s)
## when implement Iterable when define class, above is equivalent to
Iterator<String> i = stack.iterator();
while (i.hasNext()) {
    String s = i.next();
    StdOut.println(s);
}
```
```java
## how to define
import java.util.Iterator;
### linked list
public class Stack<Item> implements Iterable<Item> {
    ...

    public Iterator<Item> iterator() {
        return new ListIterator();
    }
    private class ListIterator implements Iterator<Item> {
        private Node current = first;

        public boolean hasNext() { return current != null; }
        public Item next() {
            Item item = current.item;
            current = current.next;
            return item;
        }
    }
}

### array
public class Stack<Item> implements Iterable<Item> {
    ...

    public Iterator<Item> iterator() {
        return new ReverseArrayIterator();
    }
    private class ReverseArrayIterator implements Iterator<Item> {
        private int i = N;

        public boolean hasNext() { return i > 0; }
        public Item next() { return s[--i]; }
    }
}
```
