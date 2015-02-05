## Grammar 

1. A **vexfile** is a gzipped stream of **bytes**. 
2. It contains a **header** then a series of **blocks**, followed by the _number of blocks_ as a **vuint**.
3. The **header** consists of the six **bytes** _VEXFMT_.
4. Each **block** begins with an **element_type** as a **vuint**, followed by a series of N **elements**, followed by a _zero_ then the _number of elements_, both as **vuints**.
5. The **element_type** is a numeric code from zero to three, meaning _node_, _way_, _relation_, or _end_ respectively.
6. All **elements** within a **block** are of the same type, which is either **node** or **way** or **relation**. 
7. The final **block** in the **vexfile** always contains zero **elements** and has the **block_type** _end_.
8. All **elements** begin with a **common** segment, which consists of an **id_delta** and a **list** of **tags**.
9. An **id_delta** is the difference between this **element**'s OSM ID and that of the previous **element** in the same **block** as a **vsint**.
1. An **id_delta** may not be _zero_; this allows us to spot the end of a series of **elements**.
1. A **list** is a **vuint** giving the number of things, followed by those things (which are all of the same kind).
1. A **tag** is one **string** for a key and one **string** for a value.
1. A **string** is a **list** of **bytes** representing characters in the UTF-8 encoding.
1. A **node** is a **common** segment followed by a **coordinate_delta**.
1. A **coordinate_delta** is the difference in **fixed_angle** latitude as a **vsint** relative to any previous one appearing in this **block**, followed by the same construct for the longitude.
1. A **fixed_angle** is the integer portion of an angle in decimal degrees multiplied by _10^6_. 
2. A **way** is a **common** segment followed by a **list** of **reference_deltas** for its nodes.
2. A **reference_delta** is the difference between an OSM ID being referenced and that of the previous such reference in the same **block**, expressed as a **vsint**.
3. **Reference_deltas** and **id_deltas** are independent of one another.
1. A **relation** is a **common** segment followed by a **list** of **members**.
1. A **member** is an OSM ID reference as an absolute vuint, followed by its **element_type** as a **vuint**, followed by **string** for its _role_.


Terms in **bold** are nonterminals and those in _italics_ are terminals or variables (some liberty taken for readability).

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
