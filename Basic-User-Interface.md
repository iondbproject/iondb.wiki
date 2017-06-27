This is a quickstart guide on how to use the basic functionality of IonDB. If you would like more details on the behaviour of IonDB, check out the [[Dictionary Level Interface]] page for a lower level API and explanation.

# Getting Started

Use the entry header to grab everything required for IonDB:

```c
#include <SD.h> // Make sure you have this if you're using a disk based storage back-end!
#include <IonDB.h>
```

Dictionaries are the bread and butter of IonDB. You can think of it like a `Map` in Java, or a `dict` in Python. To create a dictionary, we instantiate an object and give it some information:

```c
Dictionary<int, int> *my_dictionary = new SkipList<int, int>(-1, key_type_numeric_signed, sizeof(int), sizeof(int), 7);
```

The `<int, int>` is formatted as `<key, value>`, and represents what information we want to store in the dictionary. `SkipList` here refers to a specific implementation you'd like to use - this controls how IonDB internally stores the data. There are several implementations you can choose from, each with their own pros and cons, summarized in the table below.

> **Note:** The types you give for the key and value have some limitations, see [[IonDB Limitations and Known Bugs]] for more information.

|Implementation         | File Based? |		Speed       | Memory Usage | Devices Supported |       Comments |
|----------  	        |-------------- | ---------|   ---------------| ----------------- | ------------------|
|Skiplist               | no   |           fastest	|     highest  | Uno* or higher   | No support for saving to disk. *Can be difficult to get any decent usage before running out of RAM. |
|Open Address Hash      | no   |           fast    |      high        | Uno or higher |      Fixed size on creation.   |       
|Open Address File Hash | yes  |          medium-fast   |      low         | Uno or higher (with SD shield) |  Fixed size on creation. |
|B+ Tree                | yes  |          medium |   high*       | Mega2560 or higher (with SD shield) |  Only supports `sizeof(int)` sized keys. *High initial memory cost, but no additional memory overhead for each record stored. |
|Flat File              | yes   |         medium       |     lowest     | Uno or higher (with SD shield) | The most robust implementation in IonDB. Strongly recommended if you need a disk based solution.  |

In general, choose the Skiplist if you are just doing data crunching and require something fast and temporary, and can afford the memory overhead. For larger datasets, use the Flat File in order to minimize your memory usage. If you know that the size of your dataset is small or bounded, and you need speed - use the Open Address File Hash. The B+ Tree has some significant restrictions to it, and is not recommended unless you are absolutely sure it is the appropriate choice for you.

#### The basic operations supported are demonstrated [in this example file](https://github.com/iondbproject/iondb/blob/master/examples/BasicUsage/BasicUsage.ino).

The error codes returned by `last_status` can be found in the [kv_system.h](https://github.com/iondbproject/iondb/blob/master/src/key_value/kv_system.h) file.