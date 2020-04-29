## The Persistor Object Interface

Create an object implementing this interface to store information about previously-analyzed items and information collated for reports in a data store other than the built-in SQLite one.

Your object _must_ implement all methods defined in this reference.

All methods should handle exceptions that can be anticipated, and return the specified "empty" return value if they occur. Serious exceptions indicating bugs in the code or similar can be let through.

Your implementation can inherit from the class `cbc_binary_toolkit.state.manager.BasePersistor`, to ensure that the protocol is properly implemented.

### set_checkpoint method

`def set_checkpoint(self, binary_hash, engine_name, checkpoint_name, checkpoint_time=None):`

This method is called by the toolkit multiple times per item analyzed, per analysis engine used, to record its progress through the analysis process.  Each time it is called for any given item and analysis engine name, a different "checkpoint name" is recorded.  The special checkpoint name of "DONE" is used to indicate that an item has completed analysis.

Implementations may choose to store a complete history of checkpoints, or they may choose to store only the most recent checkpoint for any given combination of item and analysis engine name.

**Parameters:**

* `binary_hash` (type: `str`) - The hash value of the item being analyzed.
* `engine_name` (type: `str`) - The name of the analysis engine being run on the particular item.
* `checkpoint_name` (type: `str`) - The name of the associated checkpoint that has been reached.  The special checkpoint name of "DONE" is used to indicate that an item has completed analysis.
* `checkpoint_time` (type: `str', optional) - The date and time value to be saved as "when" the specified checkpoint was reached.  This parameter is not normally used, except in test code.  If it is specified, it should be a string value representing a date and time in ISO 8601 format.  If it is not specified (if it is `None`), the current date and time should be used.

**Returns:** Nothing.

### get_previous_hashes method

`def get_previous_hashes(self, engine_name):`

This method is called by the toolkit once during processing of a batch of items, as part of the process of deduplicating the hash values and only analyzing those that haven't already been analyzed.  It should return a list of all the hashes with history saved in the data store that have previously completed analysis, corresponding to a checkpoint of "DONE" having been set with `set_checkpoint`.

If implementations store the history of multiple checkpoints per item and analysis engine name, only the _most recent_ of those checkpoints should be considered for the purposes of whether the item hash is returned by this method.

**Parameters:**

* `engine_name` (type: `str`) - The name of the analysis engine being run on the batch of items.

**Returns:**

(type: `list`) A list of all the item hashes, as string values, that have been marked as previously completed for the specified engine name.  This list _must_ be returned in _sorted order._ If no such item hashes exist, or if a runtime exception is handled, the empty list must be returned.

### get_unfinished_hashes method

`def get_unfinished_hashes(self, engine_name):`

This method is called by the toolkit when started in "restart" mode, to identify which items were in the middle of being processed in a previous run and resume processing those items.  It should return a list of all the hashes with history saved in the data store that have previously _not_ completed analysis, corresponding to a checkpoint value other than "DONE" having been set with `set_checkpoint`.

If implementations store the history of multiple checkpoints per item and analysis engine name, only the _most recent_ of those checkpoints should be considered for the purposes of whether the item hash is returned by this method.

**Parameters:**

* `engine_name` (type: `str`) - The name of the analysis engine being run on the batch of items.

**Returns:**

(type: `list`) A list of all the item hashes that have been previously registered with the data store, but have _not_ been marked as completed.  The list is in the form of tuples of two string elements, the first of those being the actual hash value, and the second of those being the name of the most-recently-recorded checkpoint for that hash value. If no such item hashes exist, or if a runtime exception is handled, the empty list must be returned.

### prune method

`def prune(self, timestamp):`

This method is called by the toolkit when asked to clear the database.  It erases all entries from the data store with a timestamp older than a specified value.

**Parameters:**

* `timestamp` (type: `str`) - The timestamp acting as the base time for this operation, specified in ISO 8601 format.  All item hash/engine name/checkpoint records with timestamps previous to this one shall be erased from the data store by this method.

**Returns:** Nothing

### add_report_item method

`def add_report_item(self, severity, engine_name, data):`

### get_current_report_items method

`def get_current_report_items(self, severity, engine_name):`

### clear_report_items method

`def clear_report_items(self, severity, engine_name):`

