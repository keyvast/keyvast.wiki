# INTRODUCTION
 
KeyVast is a persistent key-value store. Internally it uses
hash trees for quick access to keys. It also features
a scripting language, KQL (Key Query Language), which
exposes and extends the features of the store.

Logically the store is composed of a system, which
has multiple databases, each of which can have
multiple datasets.

                         +----------+
                         |  System  |
                         +----------+
                        /            \
                  +----------+  +----------+
                  | Database |  | Database |
                  +----------+  +----------+
                               /            \
                         +---------+   +---------+
                         | Dataset |   | Dataset |
                         +---------+   +---------+

A dataset stores data values referenced by string keys.

                   +-----------+
                   |  Dataset  |
                   +-----------+
                  /      |      \
           +-----+    +-----+    +-----+
           | Key |    | Key |    | Key |
           +-----+    +-----+    +-----+
              |          |          |
           +-----+    +-----+    +-----+
           | Val |    | Val |    | Val |
           +-----+    +-----+    +-----+

A data value can itself be a dictionary of data values
referenced by string keys, i.e.

                   +-----------+
                   |  Dataset  |
                   +-----------+
                  /      |      \
           +-----+    +-----+    +-----+
           | Key |    | Key |    | Key |
           +-----+    +-----+    +-----+
              |          |          |
           +-----+    +-----+    +------------+
           | Val |    | Val |    | Dictionary |
           +-----+    +-----+    +------------+
                                    /       \
                                +-----+    +-----+
                                | Key |    | Key |
                                +-----+    +-----+
                                   |          |
                                +-----+    +-----+
                                | Val |    | Val |
                                +-----+    +-----+
