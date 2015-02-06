## Rationale

The PBF format appeared at the end of 2010 as a compact binary alternative to the voluminous XML representation of OpenStreetMap data. It was a major step forward, reducing the size of files by half or more and making OSM processing much less resource-intensive. Despite my appreciation for the benefits of the PBF format, having now written several pieces of software that consume and produce it, I have come to the conclusion that PBF is significantly more complicated than necessary to realize its compactness and speed objectives.

While working on Vanilla Extract I created a very simple debug output format -- a concise textual representation of OSM data. On a hunch I applied a couple of the most effective tricks from PBF (delta compression and variable-byte zigzag encoding), piped it through gzip, and was pleasantly surprised to discover output that was consistently smaller than PBF, despite the simplicity of the code that produced it.

## Difficulties with PBF

1. PBF has a multi-level structure. Optionally compressed Blobs contain PrimitiveBlocks, which containing PrimitiveGroups, which finally contain lists of OSM entities. While breaking the file into blocks is reasonable, this layering strikes me as unnecessarily complex.

2. There is heavy use of parallel arrays to avoid Protobuf adding integer "tags" to each stored field. This need to circumvent the natural mapping of one Protobuf message to each OSM entity (i.e. one Protobuf type to each OSM entity type) is a sign that Protobuf is not an ideal fit for OSM data when maximum compactness is desired.

3. String tables are used to elide highly repetitive strings such as tag keys. But because PBF blocks are usually gzipped, these string tables are redundant: gzip compression amounts to building a very efficient lookup table for all data in the stream, strings or otherwise.

4. Encoding and decoding the PBF format requires quite a bit of additional code beyond that generated from its Protobuf specifications, leaving some doubt as to whether Protobuf is a good match for OSM data at all. 

## The most effective elements of PBF

The aspect of Protobuf that PBF benefits from the most is the variable-byte zigzag encoding of integers, which PBF applies to delta-coded fixed-precision coordinates. This technique in isolation yields a _better_ compression rate than PBF when coupled to a general purpose compression library like gzip. Interestingly, even storing the delta-coded values as fixed-width integers yields output roughly the same size as PBF; gzip is quite effective at eliding all the empty space and repeated small numbers.

In conclusion, we can achieve compression ratios and processing speeds significantly better than those of PBF with file formats that are much simpler to implement. The unnecessary complexity and resource intensiveness of producing and consuming the current OSM formats may have a negative effect on the development of OSM infrastructure components. Therefore I encourage the OSM community to consider the possibility of a much simpler binary format.


## Vex Format Grammar 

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

Loading the entire planet.pbf on dev.opentripplanner.org to an SSD:
- 26GB PBF loaded into MapDB in just under 2 hours
- Wrote out VEX in 1 hour 17 minutes, size 17GB (but metadata was stripped)

New York size increased to 77MB when I output the nodes along ways attempting to assist delta compression. The order of the nodes and ways also matters, and by using a MapDB TreeMap we output them in order of increasing ID.

## Speed Experiments

Using the crude implementation already in VEX, the native format writing speed appears to be about twice as fast as PBF.

With VEx "primed" (i.e. an extract was already performed so most releavent pages are in memory) we output the whole state of Oregon.
- 14 sec to PBF (using protobuf-c generated encoding functions)
- 2.2 sec to VEX + 4.1 sec to gzip the stream = 6.3 sec (using custom code calling low-level protobuf-c functions)
- 55% speedup
- 100MB for Oregon PBF / 58MB for Oregon VEX (42% reduction)

The gzip work could conceivably be pipelined using a second thread, or you could just let the web server do it (transfer-encoding). LZMAed VEX (using xz) is much slower and only very slightly smaller, not worth the slowdown. Write to the given OutputStream in another thread: http://stackoverflow.com/a/12532222