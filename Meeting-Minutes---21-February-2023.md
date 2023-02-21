Thanks to everyone who joined our nearly 2 hour meeting today.  There were 12-15 people in attendance (I can produce the details if compelled).

We made the following decisions, which are of course not final in any sense, but will be reflected in the latest proposal once I have time to update it, and is the basis of the implementation work that Hui and I are doing.

## MPI handles should be incomplete struct pointers

This guarantees type safety.  Compilers will notice if users pass MPI_Comm instead of MPI_Group, for example.  Some users and the Open-MPI developers have made this a high priority.  A corollary to this is that the name of the struct becomes part of the ABI.

For example, we will specify:
```
typedef struct MPI_ABI_Comm * MPI_Comm;
```
and all of this will become part of the ABI.  Rust, for example, needs to know the struct name.

## MPI predefined handle constants should be constant integer expressions

...and not addresses to a named location in the implementation.  While the debate was heated, the poll was unanimous in favor of this choice.

For example, this means that we have:
```
#define MPI_INT (MPI_Datatype)0x3;
```
This is legal in C and C++, and relies on implementation defined behavior that is already assumed in MPI (e.g. `MPI_IN_PLACE`) and known to work everywhere.

The reasons for this decision are:

a. Using link-time constant addresses as constant initializers is not completely portable.  For example, it does not work on Windows, and Open-MPI does not support Windows because of this.

b. We can do efficient encoding of predefined handles if they are integer values.  More on this below...

c. Compile-time constants will make it easier to standardize a Fortran ABI that uses the exact same handle values as C so there is zero overhead from Fortran (F08/F18).  Fortran does not allow link-time resolution of initializer expressions, which implies overhead for implementations that do not have compile-time constants for the C handle constants (e.g. Open-MPI).

d. It makes it easier to define/use predefined handle constants from binary, which was raised as a use case from a tool perspective (e.g. Dynist and Papi).

The arguments against this decision were:

e. We will need to state and reserve the integer values used for this. In practice, this is portable because of the zero page, but is otherwise implementable because implementations can just verify that allocated handles do not conflict with the predefined ones.

## `MPI_<HANDLE>_NULL` should not be 0 (i.e. `NULL`)

The arguments in favor of this were:

f. It makes it clear when uninitialized handles are used, as this will always be erroneous.

g. `MPI_COMM_NULL` has a name and is thus not the same thing as NULL would imply.

The arguments in against this decision were:

h. Zero initialization is common and some consider it convenient to have this cause handles to be automatically initialized to `MPI_<HANDLE>_NULL`.

## Predefined handle encoding

We will attempt to Huffman encode predefined handles into a unique set of values, rather than have each set of handles be a sequence of integers.

Arguments in favor:

i. Unique numbers for every handle help debugging.

j. We can encode useful information in handles, especially for datatypes, which allows optimizations similar to what MPICH does today.

Arguments against:

k. A sequence of integers means that a translation layer can use an array to translate from application handles to implementation handles

## Non-decision on symbol visibility

We discussed but made no decision about symbol visibility.  We will address this later.

## Future Business

In the next meeting, to be scheduled later, I will propose values for a bunch of constants and we can argue about them.  In cases where MPICH and Open-MPI today agree, I will propose that we use those values.  Most of this activity will happen on GitHub and the meeting will be to argue about any controversies.