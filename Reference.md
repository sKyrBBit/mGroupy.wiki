[next](https://github.com/sKyrBBit/mGroupy/wiki/Lexical-Analyzer)
# Contents
| Chapter | Clause | Title |
|:-:|:-:|:-:|
| 0 | - | Reference |
| 0 | 0 | [Introduction](https://github.com/sKyrBBit/mGroupy/wiki/Reference#introduction) |
| 0 | 1 | [Policy](https://github.com/sKyrBBit/mGroupy/wiki/Reference#policy)
| 0 | 2 | Notation |
| 1 | - | [Lexical Analyzer](https://github.com/sKyrBBit/mGroupy/wiki/Lexical-Analyzer) |
| 2 | - | [Parser](https://github.com/sKyrBBit/mGroupy/wiki/Parser) |
| 3 | - | LLVM |
| 4 | - | Data |
# Introduction
This is the primary reference for the mGroupy programming language. It provides three kinds of material:

- Chapters that informally describe each language construct and their use.
- Chapters that informally describe the memory model, concurrency model, runtime services, linkage model and debugging facilities.
- Appendix chapters providing rationale and references to languages that influenced the design.
> Warning: This is incomplete.
> Documenting everything takes a
> while. See the GitHub issues
> for what is not documented in
> this.
# Policy
`simple and friendly`
## simple
## friendly
# Naming Rules
| kind | case |
|:-:|:-:|
| ClassName | CamelCase |
| others | snake_case |
# Specification
we put links for you who want to know details
- static namespace  
`{ number := 100 }`  
- lambda expression  
`[1 2 3].map x->x*x`  
- group  
`List list := [1 2 3]`  
`Array array := [1 2 3]`  
- objective  
- functional  
- low-level  
# Lifetime
# Ownership