# Name Obfuscation
Name obfuscation in aidsfuscator splits into 4 parts - Class name obfuscation, method name obfuscation, field name obfuscation and local variable name clearing.

## Class name obfuscation
### Exclusion key: `renameClass`

Renames all classes to short names to both save file size and confuse the attacker. Not affected by `aggressiveOverload`.

### Before:
<img width="304" height="599" alt="image" src="https://github.com/user-attachments/assets/21516a89-7b16-476c-adb0-98e6e7120447" />

### After: 
<img width="178" height="398" alt="image" src="https://github.com/user-attachments/assets/63ed0432-31b6-48b7-a30a-bc93aee21f07" />

## Field name obfuscation
### Exclusion key: `renameField`

Obfuscates all field names in classes to short names to both save file size and confuse the attacker. The `aggressiveOverload` setting lets you choose how naming will be exploited. If set to false, regular renaming gets applied. If set to true, fields with different descriptors will have "name collisions" that are invalid in regular Java, but valid in Java bytecode. Will confuse some attackers and some decompilers freak out.

### Before:
<img width="441" height="146" alt="image" src="https://github.com/user-attachments/assets/8ba90118-a4fd-4f07-be16-524005be1c35" />

### After:
<img width="372" height="190" alt="image" src="https://github.com/user-attachments/assets/014d7ad0-4198-4240-bfcf-25afffa3876a" />

## Method name obfuscation
### Exclusion key: `renameMethod`

Obfuscates all method names in classes to short names to both save file size and confuse the attacker. The `aggressiveOverload` setting lets you choose how renaming will be executed. If set to false, different names will be used for each method. If set to true, where possible, a "colliidng" name will be used to confuse attackers and some decompilers.

### Before:
<img width="228" height="251" alt="image" src="https://github.com/user-attachments/assets/ebabb8d3-db28-40c4-a6d6-f86038ed7884" />

### After:
<img width="173" height="255" alt="image" src="https://github.com/user-attachments/assets/74996445-05f6-40f6-950a-a3416d39cf07" />

## Local variable name removal
### Exclusion key: `localNames`

Clears the LocalVariableTable attribute in methods to make code analysis via variable names harder for attackers. 

### Before:
<img width="428" height="112" alt="image" src="https://github.com/user-attachments/assets/01228c95-083a-45a1-be74-bc093408b2c4" />

### After:
(`i` got auto-name-resolved by CFR)
<br>
<img width="405" height="108" alt="image" src="https://github.com/user-attachments/assets/64482ac3-b3b8-4056-b817-38bcddcb53a1" />

</br>
