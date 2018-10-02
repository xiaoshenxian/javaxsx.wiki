Welcome to the javaxsx wiki!

// TODO:

# Release note

## r0.0.9

1. Add the HttpRequesterClient class to implement an HTTP requester connection pool client.
2. Add the ArrayUtil class to support some operations to high dimensional arrays.
3. Modified the Strings class for some Chinese language unicode block issues.
4. Modified the NumBytes class to support little-endian format. Some methods' parameter lists are modified.
5. Modified the file reading classes in the com.eroelf.javaxsx.util.io package to fit the Closeable interface better. Note that they did NOT implement the Closeable interface since the close method need not to be called explicitly.

