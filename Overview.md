# Aidsfuscator

Aidsfuscator is a free Java bytecode obfuscator that aims to be the best in the space of open-source Java bytecode obfuscators. Aidsfuscator's transformers currently consist of:
- Trimming
- Member renaming (classes, methods and fields)
- Stripping (local variable names and line number names)
- Dead code removal
- Control Flow Flattening with block shuffling
- String encryption
- Integer encryption
- Control-flow based integer obfuscation
- Salting (through parameters and using fields with class initialization order (anti-static analysis measure))
- Reference obfuscation via `invokedynamic` calls 
- `.class` file hash integrity checking

