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

## C++ Compliant Ion Master Table

The master table is a dictionary manager for IonDB, which is now fully compliant with IonDB's C++ Wrapper.

> For a full description of the master table please refer to [[Dictionary Level Interface]] for more information.

To create a Master Table object, first call:

```c
MasterTable *master_table = new MasterTable();
```

To initialize the master table, call:

```c
master_table->initializeMasterTable();
```

Dictionaries can be created using the master table by calling:

```c
//Data type to initialize Key and Value type of dictionary being created
int type = 0;

Dictionary<int, int> *dictionary = master_table->initializeDictionary(key_type_numeric_signed, type, type, sizeof(int), sizeof(int), 14, dictionary_type_skip_list_t);
```

#### Dictionary type categories

* dictionary_type_bpp_tree_t
* dictionary_type_flat_file_t
* dictionary_type_linear_hash_t
* dictionary_type_open_address_hash_t
* dictionary_type_open_address_file_hash_t
* dictionary_type_skip_list_t

From here, things operate the same as any other dictionary. You should keep track of the ID assigned to the dictionary, as you will need it in order to bring back the dictionary from storage. This can be accessed through the `dictionary.instance->id` attribute.

After creating the dictionary instance through the master table, full dictionary functionality is available.

Before powering down the device, make sure the contents of the master table are properly written by calling:

```c
master_table->closeMasterTable();
```

To properly close all dictionaries currently being tracked by the master table as well as closing the master table call:

```c
master_table->closeAllMasterTable();
```

//All dictionaries must already be closed or must have been closed previously (but may now be open) for this function to perform properly

To persist a dictionary to disk, use the close function:

```c
master_table->closeDictionary(dictionary);
```

And then to bring it back, use the open function:

```c
master_table->openDictionary(dictionary, my_dictionary_id);
```

Dictionary deletion must be done through the master table using the dictionary instance in order to properly un-track it:

```c
master_table->deleteDictionary(dictionary);
```

Once you are finished with the master table, you can delete the master table metadata from disk using the following:

```c
delete master_table;
```

#### A detailed, compilable example of master table usage through the C++ Wrapper can be found in [CppWrapperExample.cpp](https://github.com/iondbproject/iondb/blob/master/examples/CppWrapper/CppWrapperExample.cpp).