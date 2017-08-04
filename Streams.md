# Intro

In the `Xenon` language, streams are the most basic unit of data. In fact, everything is a stream. Streams allow data and values to be easily manipulated and changed very quickly.

## Structure

The structure of `Streams` can be described very similarly to a doubly linked list. Every value or object in `Xenon` has a respective next or previous value. A single is when an object has no next or previous value.

```
# single
NULL <- (1) -> NULL

# stream
NULL <- (1) - (55) - (22) -> NULL
```

Streams allow for very fast iteration, appending, removal, and insertion. Additionally, streams are dynamically typed, they can incorporate any type of data or value among their nodes.

### Implementation

Streams in `Xenon` are implemented via a base handle called `XenObject_HANDLE` which allows c structures used as objects to share a common base structure.

For example, here is the definition of the base `XenObject`

```
#define XenObject_HANDLE XenType type; \
        struct XenObject * next; \
        struct XenObject * prev;

struct XenObject
{
    XenObject_HANDLE
};
```

This means any object in Xenon, as long as it builds on this base handle, can be linked into streams and handled dynamically.