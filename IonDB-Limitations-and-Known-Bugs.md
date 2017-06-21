IonDB is still under heavy development, and there are a few important known issues that should be kept in mind.

# General Issues

* Implementation specific documentation is either heavily missing or incorrect.
* The Arduino IDE complains about the redefinitions of `fread`, `frwrite`, and related. This is due to intentional interception of these functions.

# Dictionary API Issues

* The C++ based interface `cpp_wrapper` does not support pointer types for keys and values.
* The C++ based `MasterTable.h` interface uses C++ based dictionaries created using the `cpp_wrapper`. These dictionaries should first be created independently, then added to the master table for full use of master table functionality.
* The B+ Tree implementation only functions with its key size set to `sizeof(int)`. It does work with string keys, but they must also fit in this size constraint. Any other size is not guaranteed to fully work.
* The B+ Tree implementation does not support closing B+ Tree dictionaries through use of the Master Table's `ion_close_master_table()`. B+ Tree dictionaries must be closed before closing the master table.

***

Anything that is listed in this document is a known flaw or bug and is actively being worked on, unless explicitly mentioned otherwise.