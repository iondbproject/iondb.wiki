IonDB is still under heavy development, and there are a few important known issues that should be kept in mind.

# General Issues

* Implementation specific documentation is either heavily missing or incorrect.
* The Arduino IDE complains about the redefinitions of `fread`, `frwrite`, and related. This is due to intentional interception of these functions.

# Master Table Issues

* Only the B+ Tree currently supports `open` and `close` behavior, and thus is the only structure that will properly function with the master table.

# Dictionary API Issues

* Only the B+ Tree currently supports the All Records cursor query.
* The C++ based interface `cpp_wrapper` does not support pointer types for keys and values.

# Flatfile Issues

* All cursor queries (`equality`, `range`, `all_records`) do not function for the `flat_file` implementation.

***

Anything that is listed in this document is a known flaw or bug and is actively being worked on, unless explicitly mentioned otherwise.