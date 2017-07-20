# General Information

IonDB has its native interface written in C, called the dictionary level interface. In this layer you will have almost full control and access over the dictionary, but at the cost of some syntactic sugar and increased verbosity in syntax. This layer is only suggested for use if you are an experienced developer who needs access to some of the experimental or unexposed features of IonDB.

If you simply want to store some data, consider using the [[Basic User Interface]] of IonDB instead.

If you're looking for complete API documentation, you can find them [on this page](http://iondb.org/).

## Full Example

Written in Arduino compliant wiring.

```c
#include "src/dictionary/dictionary.h"
#include "src/dictionary/skip_list/skip_list_handler.h"

void setup() {
    // Declare the dictionary and handler structs
    ion_dictionary_handler_t    handler;
    ion_dictionary_t            dictionary;
    
    // Initialize handler
    sldict_init(&handler);
    
    dictionary_create(&handler, &dictionary, -1, key_type_numeric_signed, sizeof(int), 60, 10);
    
    ion_key_t   keys			= IONIZE(42, int);
    ion_value_t value			= (ion_value_t) "Hello IonDB";
    
    dictionary_insert(&dictionary, key, value);
    
    ion_value_t returned_value	= (ion_value_t) malloc(60); // Derived from the value size
    dictionary_get(&dictionary, key, returned_value);
    printf("Returned %s\n", returned_value);

    // Clean up resources
    free(returned_value);
    dictionary_delete_dictionary(&dictionary);
}

void loop() {}
```


# The Dictionary Interface

These inclusions are necessary for usage of IonDB at the dictionary level.

```c
#include <SD.h> // If using file based implementations
#include "src/dictionary/dictionary.h"
```

Then include some (or all) necessary implementation handlers that you will use:

```c
#include "src/dictionary/skip_list/skip_list_handler.h"
#include "src/dictionary/open_address_hash/open_address_hash_dictionary_handler.h"
#include "src/dictionary/open_address_file_hash/open_address_file_hash_dictionary_handler.h"
#include "src/dictionary/flat_file/flat_file_dictionary_handler.h"
#include "src/dictionary/bpp_tree/bpp_tree_handler.h"
```

Initialize a dictionary (Shown here, a skiplist):

```c
// Declare the dictionary and handler structs
ion_dictionary_handler_t    handler;
ion_dictionary_t            dictionary;

// Initialize handler
sldict_init(&handler);

// Create dictionary: Given handler, dictionary, dictionary ID, key type, key size, value size, dict size
dictionary_create(&handler, &dictionary, -1, key_type_numeric_signed, sizeof(int), 60, 10);
```

When you are done with a dictionary, you may destroy it in order to free and remove all data that a dictionary has written:

```c
dictionary_delete_dictionary(&dictionary);
```

#### Implementation handler methods

|Implementation         |Handler Method |
|----------  	        |-------------- |
|Skiplist               | sldict_init   |
|Open Address Hash      | oadict_init   |
|Open Address File Hash | oafdict_init  |
|Flat File              | ffdict_init   |
|B+ Tree                | bpptree_init  |

#### Dictionary size meanings

|Implementation         |Dictionary Size            |
|---------- 	        |----------           		|
|Skiplist               | Skiplist maximum height. Recommended height is `14`.   |
|Open Address Hash      | Maximum Number of records. Set it to the upper bound of how many records you expect. |
|Open Address File Hash | Maximum Number of records. Set it to the upper bound of how many records you expect. |
|Flat File              | Number of records buffered in memory. Higher means better performance at the cost of increased (but constant) memory usage.     |
|B+ Tree                | Not used.                  |

### Keys and values

Keys and values are agnostic of any specific type, but keys are constrained by a broad category. The value type may be dynamic and different on a per-record basis, but you must be careful to resolve the type yourself. The category of the key is fixed on a per-dictionary basis. Two macros are provided to bridge the gap between IonDB keys and concrete keys.

Note that keys and values are of a fixed size, which is set on dictionary creation. Think carefully about the domain of the data being stored and pick appropriate sizes. We recommend using `sizeof` directives in these choices to avoid painful platform differences in the future.

```c
/* Key creation */

// Suppose the key is an int
int my_key		= 64;
ion_key_t key 	= IONIZE(my_key, int); // A prepared key that is ionized

// Inline is fine too:
ion_key_t key 	= IONIZE(64, int);

// Any type is supported
unsigned long long 	my_key 	= 2147483648ull;
ion_key_t 			key 	= IONIZE(my_key, unsigned long long);

/* Key retrieval */

// Retrieve an int from a key by neutralizing it
int my_key = NEUTRALIZE(key, int);

//Retrieve unsigned long long from a key
unsigned long long my_key = NEUTRALIZE(key, unsigned long long);
```

#### Ionization functions
| Function | Type |
|-------|----|
| `IONIZE(key, atype)` | `IONIZE :: atype -> ion_key_t` |
| `NEUTRALIZE(atype, key)` | `NEUTRALIZE :: ion_key_t -> atype` |

#### Key categories

* key_type_numeric_signed
* key_type_numeric_unsigned
* key_type_char_array (String)

### File based implementations

An SD shield and a FAT formatted SD card is required in order to utilize the file based implementations of IonDB. The Arduino ethernet shield is recommended. The following initialization boilerplate is required when working with file based implementations:

```c
// Use pin 10 if using an Uno, pin 53 if Mega
pinMode(10, OUTPUT);
// Change depending on what SD shield is used. 4 is given for the Ethernet Shield
SD.begin(4);
```

## Basic Usage

### Insert

```c
ion_key_t 	key 	= IONIZE(some_key, int);
ion_value_t value 	= some_value;
dictionary_insert(&dictionary, key, value);
```

### Get

```c
ion_key_t 	key 		= IONIZE(some_key, int);
ion_value_t my_value 	= malloc(value_size); // Create buffer to hold returned value
dictionary_get(&dictionary, key, my_value);
// Process data
// ...
free(my_value);
```

### Update

```c
ion_key_t 	key 		= IONIZE(some_key, int);
ion_value_t my_value 	= new_value;
dictionary_update(&dictionary, key, my_value); // If there are duplicates, this updates all of them
```

### Delete

```c
ion_key_t key = IONIZE(some_key, int);
dictionary_delete(&dictionary, key); // If there are duplicates, this deletes all of them
```

## Cursors

There are three types of cursors provided. These cursors provide iterators that traverse through the dictionary.

> **Note:** Not all implementations currently support the full set of cursors. Please refer to [[IonDB Limitations and Known Bugs]] for more information.

#### Cursor types

* Equality (Iterate all duplicate records stored at one key)
* Range (Query for a range, such as all keys between 10 and 50)
* All Records (Returns all records stored in a dictionary)

```c
// First step to a cursor query is to initialize the predicate. How this is done depends on the type of query.
// For the equality query, we're asking for all records with an exact match to the given key to be returned.
ion_predicate_t predicate;
dictionary_build_predicate(&predicate, predicate_equality, IONIZE(key, int));

// Once we have the predicate, now we call the find operation to set-up the cursor. Note that we pass in the cursor
// uninitialized on purpose, since find will handle the construction of the cursor.
ion_dict_cursor_t *cursor = NULL;
dictionary_find(&dictionary, &predicate, &cursor);

// Now allocate space in preparation for retrieving records.
ion_record_t ion_record;
ion_record.key		= malloc(key_size);
ion_record.value	= malloc(value_size);


// Start iteration through the cursor. We keep iterating as long as the cursor is either initialized
// ("one-before" the first record) or active (in the process of iteration). Each time we call "next" on the cursor,
// A new record is returned by writing into the given ion_record.
ion_cursor_status_t cursor_status;
while ((cursor_status = cursor->next(cursor, &ion_record)) == cs_cursor_active || cursor_status == cs_cursor_initialized) {
	// Show the record retrieved
	printf("\tKey: %d, Value: %s\n", NEUTRALIZE(ion_record.key, int), (char *) ion_record.value);
}

// Clean-up everything by removing the cursor. Also free the ion_record space we allocated.
cursor->destroy(&cursor);
free(ion_record.key);
free(ion_record.value);
```

## Ion Master Table

The master table is a dictionary manager for IonDB. This enables the functionality to persist a dictionary to disk, with the option of re-activating it at a later time. Dictionary persistence works even between device restarts or storage transplants from one device to another. This is accomplished by assigning a unique ID to each dictionary. The master table sits on top of the dictionary layer and replaces some of the calls with master table-specific functions.

> **Note:** The master table requires a capable disk storage solution to be attached.

> Not all implementations currently support usage through the master table. Please refer to [[IonDB Limitations and Known Bugs]] for more information.

To prevent conflicting behavior, the master table must be explicitly flagged for compilation via a macro signal in the [kv_system.h](https://github.com/iondbproject/iondb/blob/master/src/kv_system.h) file, called `ION_USING_MASTER_TABLE`. This is either set to `1` to enable compilation, or `0` to remove it.

The master table uses the following includes:

```c
#include "src/dictionary/ion_master_table.h"
```

To initialize the master table, first call:

```c
ion_init_master_table();
```

Before powering down the device, make sure the contents of the master table are properly written by calling:

```c
ion_close_master_table();
```

To properly close all dictionaries currently being tracked by the master table as well as closing the master table call:

```c
ion_close_all_master_table();
```

//All dictionaries must already be closed or must have been closed previously (but may now be open) for this function to perform properly

Dictionary creation is instead done through a master table function:

```c
// Assume handler was properly set up earlier
ion_master_table_create_dictionary(&handler, &dictionary, key_type, key_size, value_size, -1);
```

From here, things operate the same as any other dictionary. You should keep track of the ID assigned to the dictionary, as you will need it in order to bring back the dictionary from storage. This can be accessed through the `dictionary.instance->id` attribute.

To persist a dictionary to disk, use the close function:

```c
ion_close_dictionary(&dictionary);
```

And then to bring it back, use the open function:

```c
// The handler does not need to be initialized, as the dictionary type can be found through the dictionary ID
// The dictionary needs to be allocated space, but doesn't need to be created through dictionary_create or similar
ion_open_dictionary(&handler, &dictionary, my_dictionary_id);
```

Dictionary deletion must be done through the master table using the dictionary's ID (in order to properly delete a closed dictionary) or using the dictionary instance in order to properly un-track it:

```c
ion_delete_dictionary(&dictionary, my_dictionary_id);
```

Once you are finished with the master table, you can delete the master table metadata from disk using the following:

```c
ion_delete_master_table();
```

#### A detailed, compilable example of master table usage, error handling, and also cursor queries can be found in [master_table_example.c](https://github.com/iondbproject/iondb/blob/master/examples/master_table_example.c).