# Control Flow Obfuscation
Aidsfuscator's control flow obfuscation falls under 2 transformers - Control flow flattening and Control flow shuffling.
***

## Control flow flattening
### Exclusion key: `controlFlowFlatten`

Simple. Control flow flattening flattens a Control flow graph. This transformation is what's supposed to hold up most of your obfuscation. It squeezes the original control flow into a few switch statements to make it harder to both read the code and track where the control flow goes. This transformer alone isn't that much stronger.

### Transformers that improve control flow flattening:
- Salting (Method and Class)
- Flow Ints
- Control Flow Shuffling

### Before:
<img width="665" height="255" alt="image" src="https://github.com/user-attachments/assets/aa7a14cb-bbe0-4f94-bbf4-16514fe9158a" />

### After:
<img width="708" height="1081" alt="image" src="https://github.com/user-attachments/assets/4072986d-19f5-42b1-a2fe-c1aed7232a62" />

## Control Flow Shuffling
### Exclusion key: `controlFlowShuffle`

Control flow shuffling alone is very very useless. It should only be used alongside Control flow flattening and will probably get turned into a setting in control flow flattening in the future. This reorders code blocks in the bytecode to be floating around randomly. When used with control flow flattening, blocks get put into a random order and they now have to get every obfuscated value related to flow obfuscation to deobfuscate the flow.

### Transformers that improve control flow shuffling:
- Control flow flattening
### Before:
<img width="427" height="844" alt="image" src="https://github.com/user-attachments/assets/b4096720-6204-4b57-bd60-26d7817c23b3" />

### After:
<img width="453" height="878" alt="image" src="https://github.com/user-attachments/assets/54fd98e3-dc6d-4267-8d60-16da61525e84" />
