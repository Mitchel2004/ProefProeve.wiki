# Code Conventions

## File Names

The file names start with a prefix of the file type, followed by the file name in `PascalCase`.
Optionally a variant number can be added for different variants of a file.

`[Prefix]_[FileName](_[Optional Variant Number])`

|Prefix|File Type|
|-----:|:--------|
|AC|Actor Component|
|AF|Actor Foliage|
|B|Blackboard|
|BP|Blueprint|
|BPFLib|Blueprint Function Library|
|BPI|Blueprint Interface|
|BPMLib|Blueprint Macro Library|
|BT|Behavior Tree|
|BTTask|Behavior Tree Task|
|E|Enumeration|
|EQ|Environment Query|
|IA|Input Action|
|IMC|Input Mapping Context|
|L|Level|
|M|Material|
|MF|Material Function|
|MI|Material Instance|
|NE|Niagara Emitter|
|NS|Niagara System|
|PPM|Post Process Material|
|S|Structure|
|SPR|Sprite|
|WAV|Sound Wave|
|SC|Sound Cue|
|SKM|Skeletal Mesh|
|SM|Static Mesh|
|SMF|Static Mesh Foliage|
|T|Texture|
|WBP|Widget Blueprint|

Textures follow an extra set of rules:

`T_[FileName]_[Suffix])`

|Suffix|Texture Type|
|-----:|:-----|
|BC|Base Color|
|N|Normal|
|ORM|Oclussion Rougness Metallic|
|A|Alpha|

---

## Variables & Function Names

### Variables

Variable names must be in PascalCase and have a clear meaning with a small amount of words. Booleans should also have a yes/no prefix, such as `Can`, `Is` or `Has`.

Try to categorize variables as much as possible, especially public variables. Categories can also be nested.

Example:

![Variables](https://github.com/user-attachments/assets/595181e3-0659-4c4d-a56f-ce930c946a94)

![Category](https://github.com/user-attachments/assets/37911b7b-df15-4db1-882d-6ee56b15266f)

### Function Names

Function names must also be in PascalCase and have a name that describes what it does.

Replicated functions are prefixed with either `Multicast_`, `Server_` or `Client_` based on the replication settings.

---

## Blueprints

Try to keep the `Exec` node lines as straight as possible.
<br/>
Position new events and functions underneath each other. Related events and functions may be placed next to each other if that is more convenient.

---

## Comments

Every block of code needs to be commented with information about what the code does and/or why a specific thing is done.
They are also colored based on their properties.

|Description|Example|
|:----------|:-----:|
|Built-in comments by Unreal Engine are dark colored.|![UE Comment](https://github.com/user-attachments/assets/4e2e4cb4-c947-4f1f-8da5-e3cb7a4325fe)|
|Normal comments are white.|![Comment](https://github.com/user-attachments/assets/efb5a593-0c6a-4231-af1c-28b547e747dc)|
|Comments around blocks of code that are multicast replicated are magenta.|![Multicast](https://github.com/user-attachments/assets/cdef311b-1d3e-4ca3-82ef-de0d926b4fc6)|
|Comments around blocks of code that are replicated on the server are blue.|![Server](https://github.com/user-attachments/assets/530f6928-9a00-45fb-ba7a-a5b164c92c05)|
|Comments around blocks of code that are replicated on the owning client are cyan.|![Owning Client](https://github.com/user-attachments/assets/7196d888-fd40-4146-ab2d-157a8085ab65)|
|Temporary blocks of code used for debugging, testing, etc. get yellow comments.|![Temporary](https://github.com/user-attachments/assets/ed9613fb-26c7-4199-93e3-7715f4261a92)|
|Obsolete blocks of code that are pending deletion have red comments.|![Pending Deletion](https://github.com/user-attachments/assets/e52dc658-ec62-4d5e-aa50-dd11b1a397ab)|