An index file serves as a boundary for directories. When a directory contains an index file, code outside that directory can only access the exported items from the index file and cannot access anything else.

An index file in a directory with a CamelCase directory must expose a single default export.

An index file in a directory with a lower case directory may expose both the default or named exports.

Exporting both default and named exports from any file is prohibited. A file  (index or not)  may either expose a default export or a set of named exports.