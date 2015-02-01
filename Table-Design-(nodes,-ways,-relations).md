    +-------------------------------------------------------------------------+--------+
    |                             Key                                         |        |
    +----------------------------+----------------------------------+---------+        |
    |                            |            Column                |  Time   |  Value |
    |      Row ID                +---------+-----------+------------+  stamp  |        |
    |                            |  Family | Qualifier | Visibility |         |        |
    +----------------------------+---------+-----------+------------+---------+--------+


# RowID

The row ID native type is a signed java long.  The value in this table is a hashed (murmur3a, 128bit, int 1 for the seed) representation of this value.   


# Column
## Family
The column family consists of 1 byte indicating the type of item (nodes, ways, relation)
The value here is the UTF-8 serialization of the ASCII characters:
* n
  * nodes
* o
  * node tags
* w
  * ways
* x
  * way tags
* r
  * relations
* s
  * relation tags

since the character set is restricted to lower ascii characters the encoding should never exceed one byte
Locality groups will be enabled for each of these values 

## Qualifier

### Nodes
The column qualifier consists of the UTF-8 encoded bytes for the following values
* id
  * The unique ID for the node
* lat
  * Lattitude
* lon
  * longitude
* ver
  * version of the change
* ts
  * timestamp (in GMT) 
* cs
  * changeset
* ut
  * users id text
* uid
  * users id
* vis
  * osm visibility value

### Node tags
* TAGKEY
  * the tag name


### Ways
* id
  * way id
* ref
  * way referenced (nodes) - avro serialized
* ver
  * version of the change
* ts
  * timestamp (in GMT) 
* cs
  * changeset
* ut
  * users id text
* uid
  * users id
* vis
  * osm visibility value

### Way Tags
* TAGKEY
  * tag names for way tags

### Relations
* id
  * relation id
* ver
  * version of the change
* ts
  * timestamp (in GMT) 
* cs
  * changeset
* ut
  * users id text
* uid
  * users id
* vis
  * osm visibility value
* ref
  * avro serialized object with the following members
    * nodes = long[]
    * ways  = long[]
    * relations = long[]

### Relation tags
* TAGKEY
  * Tag names for relations
