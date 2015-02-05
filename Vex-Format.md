## Grammar 

1. A **vexfile** is a gzipped stream of **bytes**. 
2. It contains a **header** then a series of **blocks**, followed by the number of blocks as a **vuint**.
3. The **header** consists of the six **bytes** _VEXFMT_.
4. Each **block** begins with a **blocktype** as a **vuint**, followed by N **elements**, followed by the number of elements as a **vuint**.
5. The **blocktype** is a numeric code for _node_ (0), _way_ (1), _relation_ (2), or _end_ (3).
6. All **elements** within a **block** are of the same type, which is either **node** or **way** or **relation**. 
7. The final *block* in the *vexfile* shall always contain zero *elements* and have the *blocktype* END.
8. All **elements** begin with a **common** segment.
9. A **common** segment is the difference between this **element**'s OSM ID and that of the previous **element** in the same **block** as a **vuint**.
1. A *list* is _vuint_ giving the number of things, followed by those things concatenated.
1. A string is a *list* of _bytes_ in the UTF-8 encoding.


For strings, varints, and raw bytes we can just use the Protobuf libraries.
In Java you have CodedOutputStream.

_VEXSTREAM_ ::= _HEADER_ _BLOCK_* *n_blocks*

_BLOCKTYPE_ ::= _NODE_ | _WAY_ | _RELATION_ | _END_

_BLOCK_ ::= _BLOCKTYPE_ _ENTITY_* *n_entities*

_NODE_* | _WAY_* | _RELATION_*

_NODE_ ::= 0

_WAY_ ::= 1

_RELATION_ ::= 2

_END_ ::= 3

The above set of production rules is an LR grammar. It can be consumed entirely left-to-right.
