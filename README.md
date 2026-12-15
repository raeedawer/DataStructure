# Data structures in Java

The example in [Main.java](src/main/java/Home/Main.java) puts strings and numbers in the same hash table. The interesting part is what happens when two different values land in the same bucket.

## Following a collision

[HashTable](src/main/java/Home/HashTable/HashTable.java) converts each value to a string, takes its first character and computes the remainder modulo 28. Each occupied bucket holds a linked list.

~~~java
import Home.HashTable.HashTable;

HashTable<String> table = new HashTable<>();
table.add("Map");
table.add("Mouse");
table.add("Keyboard");
table.printAll("M");
~~~

The last call prints `Map` and `Mouse` in insertion order. The argument selects a bucket, so the lookup works even though the example never inserts the string `M`. Choose a populated bucket when calling `printAll`.

## Other structures

- [LinkedList](src/main/java/Home/LinkedList/LinkedList.java) keeps a head and a tail. Appending links the old tail to a new node. Calling `delete()` advances the head by one node.
- [BinaryTree](src/main/java/Home/Trees/BinaryTree.java) inserts integers recursively. Larger values go right and equal or smaller values go left. Traversal and deletion are incomplete. Avoid calling `printAll()` on a nonempty tree because its loop never advances.

## Run the example

The [Maven build](pom.xml) targets Java 18. Import it as a Maven project, select a compatible JDK and run `Home.Main`. The entry point starts Spring Boot before printing the example buckets.
