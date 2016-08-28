
# DefaultHashMap
This is the Java implementation of the [Python defaultdict](https://docs.python.org/3.6/library/collections.html#collections.defaultdict).

`DefaultHashMap` is a subclass of `HashMap` that overrides
only the method `HashMap#get(Object)`. This class accepts as argument
an instance factory. If a certain key is missing in the map,
the class produces a default instance and returns it as a value.

The remaining functionality is the same as for the `HashMap` class.

## Example
A simple example on how to use {@link DefaultHashMap}:
```java
DefaultHashMap<Integer, List<String>> map = new DefaultHashMap(() -> new ArrayList<>());
map.get(11).add("first");
```