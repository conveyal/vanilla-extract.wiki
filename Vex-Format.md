## Grammar 

1. A **vexfile** is a gzipped stream of **bytes**. 
1. It contains a **header** then a series of **blocks**, followed by the _number of blocks_ as a **vuint**.
1. The **header** consists of the six **bytes** _VEXFMT_.
1. Each **block** begins with an **element_type** as a **vuint**, followed by a series of N **elements**, followed by a _zero_ then the _number of elements_, both as **vuints**.
1. The **element_type** is a numeric code from zero to three, meaning _node_, _way_, _relation_, or _end_ respectively.
1. All **elements** within a **block** are of the same type, which is either **node** or **way** or **relation**. 
1. The final **block** in the **vexfile** always contains zero **elements** and has the **element_type** _end_.
1. All **elements** begin with a **common** segment, which consists of an **id_delta** and a **list** of **tags**.
1. An **id_delta** is the difference between this **element**'s OSM ID and that of the previous **element** in the same **block** as a **vsint**.
1. An **id_delta** may not be _zero_; this allows us to spot the end of a series of **elements**.
1. A **list** is a **vuint** giving the number of things, followed by those things (which are all of the same kind).
1. A **tag** is one **string** for a key and one **string** for a value.
1. A **string** is a **list** of **bytes** representing characters in the UTF-8 encoding.
1. A **node** is a **common** segment followed by a **coordinate_delta**.
1. A **coordinate_delta** is the difference in **fixed_angle** latitude as a **vsint** relative to any previous one appearing in this **block**, followed by the same construct for the longitude.
1. A **fixed_angle** is the integer portion of an angle in decimal degrees multiplied by _10^6_. 
1. A **way** is a **common** segment followed by a **list** of **reference_deltas** for its nodes.
1. A **reference_delta** is the difference between an OSM ID being referenced and that of the previous such reference in the same **block**, expressed as a **vsint**.
1. **Reference_deltas** and **id_deltas** are independent of one another.
1. A **relation** is a **common** segment followed by a **list** of **members**.
1. A **member** is an OSM ID reference as an absolute vuint, followed by its **element_type** as a **vuint**, followed by **string** for its _role_.
1. A **vuint** is a variable-byte encoded unsigned 64-bit integer, as used in Protocol Buffers.
1. a **vsint** is a variable-byte zigzag-encoded signed 64-bit integer, as used in Protocol Buffers.

Terms in **bold** are nonterminals and those in _italics_ are terminals or variables (some liberty taken for readability).

We can write and read **strings**, **vuints**, **vsints**, and raw **bytes** using the functions provided in the Protobuf libraries. In Java this includes the CodedOutputStream, which can wrap a GzipOutputStream and produce VEX output with very simple code: the above set of production rules define a format that can be consumed entirely left-to-right by a recursive descent parser.

## Size Experiments

_NOTE_ that some size reduction is due to loss of metadata. Be careful to compare only files that do not have any metadata.
 
Conversion of Netherlands PBF file to VEX in Java:
- Duration 5 minutes for round-trip through MapDB
- 941M PBF / 620M VEX format
- About 35% reduction in size relative to PBF
- 3 minutes 20 seconds to convert directly without MapDB

Conversion of New York State PBF file to VEX in Java: 
- 130M PBF / 72M VEX
- 30 sec to write VEX file out of MapDB (not including loading PBF into MapDB)
- 45% reduction in size relative to PBF
- 27 sec to convert directly via a PBF Parser with no MapDB

Conversion of Portland Oregon PBF file to VEX in Java:
- 16MB PBF / 11MB VEX
- 10 sec to read PBF into MapDB, 4 sec to write VEX out from MapDB
- About 31% reduction in size relative to PBF
- 4 sec to convert directly from PBF to VEX without using MapDB

New York size increased to 77MB when I output the nodes along ways attempting to assist delta compression. The order of the nodes and ways also matters, and by using a MapDB TreeMap we output them in order of increasing ID.

## Speed Experiments

Using the crude implementation already in VEX, the native format writing speed appears to be about twice as fast as PBF.

With VEx "primed" (i.e. an extract was already performed so most releavent pages are in memory) we output the whole state of Oregon.
- 14 sec to PBF (using protobuf-c generated encoding functions)
- 2.2 sec to VEX + 4.1 sec to gzip the stream = 6.3 sec (using custom code calling low-level protobuf-c functions)
- 55% speedup
- 100MB for Oregon PBF / 58MB for Oregon VEX (42% reduction)

The gzip work could conceivably be pipelined using a second thread, or you could just let the web server do it (transfer-encoding). LZMAed VEX (using xz) is much slower and only very slightly smaller, not worth the slowdown. Write to the given OutputStream in another thread: http://stackoverflow.com/a/12532222
