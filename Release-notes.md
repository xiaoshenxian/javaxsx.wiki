# r0.1.1

1. Repaired a bug in *GroupingUtil*

# r0.1.0

1. Added *getShape* and *getComponentType* methods into *ArrayUtil* class.
2. Added *nestedContainsKeys*, *minimalN*, *deheap*, *toCollection*, and *toMap* methods into *CollectionUtil* class.
3. Added Chinese number and numerical number conversion into *Strings* class.
4. Now the *TimeLasted* class can provide time in milliseconds directly.
5. Added *Producer-Consumer* tools.
6. Added some database updating tools.
7. Updated jar dependencies related to geographic tools, which led to some package change.
8. Updated classes in *group* package to make the *updater*s store java *Date* instances for the *lastModifiedTime* field, and added logics to support unaccessible situations of this field.
9. Modified classes in the *index* package for concurrency issues and making them easier to be extended.
10. Made *FileIterator* constructors all public. Modified details of several IO iterators, including the removal of generics.
11. The *Item* class, which related to ranking and recommendation, now implements the *UpdatableByItem* class.
12. *Modeler* and *Scorer* class now are *FunctionalInterface*s.
13. Now the *InnumerableFlowHandler* interface also extends *ModelerHandler* interface and defaulted by idle.
14. *ItemFilter*s were replaced by *Predicate*s.
15. Added length checking in *Converter*.
16. Added *monitor* package.
17. Added more methods in classes of *net* package.
18. Added *KanaRomaji* class to transfer Japanese Kana to Romaji.

# r0.0.9

1. Added the HttpRequesterClient class to implement an HTTP requester connection pool client.
2. Added the ArrayUtil class to support some operations to high dimensional arrays.
3. Modified the Strings class for some Chinese language unicode block issues.
4. Modified the NumBytes class to support little-endian format. Some methods' parameter lists are modified.
5. Modified the file reading classes in the com.eroelf.javaxsx.util.io package to fit the Closeable interface better. Note that they did NOT implement the Closeable interface since the close method need not to be called explicitly.