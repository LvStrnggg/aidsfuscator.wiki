# Data Obfuscation
Aidsfuscator splits data obfuscation into 3 parts - String encryption, Integer encryption and Flow Integer obfuscation.

## String encryption
### Exclusion key: `stringEncrypt`

This transformers turns your string constants into a decryption call using randomized decryption keys. There are multiple initializer types (code executed in the static initializer) and multiple string decryptors (what gets called when a string needs to be retrieved). String encryption uses stack trace elements, that get cached, as an anti-tamper measure against virtualization-based deobfuscation.

### List of transformers that improve string encryption:
- Control Flow Obfuscation
- Flow Integer obfuscation
- Salting (Method and Class)
- Hash Integrity

### Before:
<img width="379" height="191" alt="image" src="https://github.com/user-attachments/assets/bee8207b-e031-4016-982b-5104aee3daa7" />

### After:
<img width="893" height="1242" alt="image" src="https://github.com/user-attachments/assets/94ac0dbd-e78c-4b1c-b716-3c2d0538436d" />

## Integer encryption
### Exclusion key: `integerEncrypt`

Integer encryption encrypts all `int`, `byte`, and `short` values (not `long`, `double` or `float`) and replaces them with a decryption call. also encrypts `boolean` values if `excludeLowSignificant` is set to false in the config. Integer encryption has a few initializer types (static initializer code) and a single decryptor (the value retriever). 

### List of transformers that improve integer encryption:
- Salting (Method and Class)
- Flow integer obfuscation
- Control flow flattening
- Hash Integrity

### Before:
<img width="429" height="224" alt="image" src="https://github.com/user-attachments/assets/b43509fd-49a7-418d-af46-458510d5935b" />

### After:
<img width="1723" height="643" alt="image" src="https://github.com/user-attachments/assets/cff49fd1-fdbd-41c2-965b-97991b3558b7" />


### Flow integer obfuscation
This transformer ensures control flow integrity by obfuscating values based on the block of code they're in. This gets heavily improved with `confuseFlow` enabled (confuses some interpreters designed specifically for this by ruining merge logic) and also other transformers. 

### List of transformers that improve flow integer encryption:
- Salting (Method and Class)
- Control flow flattening
- Hash Integrity

This alone improves a lot of other transformers, so it is heavily recommended to use this alongside other transformers.

### Before:
<img width="721" height="331" alt="image" src="https://github.com/user-attachments/assets/0cf166db-f0d9-4b10-99ab-b2659882f70b" />

### After:
<img width="728" height="765" alt="image" src="https://github.com/user-attachments/assets/c078ec18-d99f-4c6b-b8f3-31a8ad2b0e80" />

# DISCLAIMER
Be smart, this is an open-source obfuscator. Do not hide extremely sensitive data behind this.