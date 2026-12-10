# Week 14: Course Summary

> What did I learn from this course? The whole flow, from compiler => gate

## Overview of the Whole Flow

```
┌──────────────────────────────┐
│ 1. OS + Compiler             │  Software: high-level language → assembly / machine code
├──────────────────────────────┤
│ 2. VM (Virtual Machine)      │  An abstract execution environment
├──────────────────────────────┤
│ 3. Machine                   │  Real CPU + Memory + Disk + IO
├──────────────────────────────┤
│ 4. Register + Memory + ALU   │  The CPU's datapath and arithmetic unit
├──────────────────────────────┤
│ 5. Gates                     │  AND / OR / NOT / NAND ... logic gates
└──────────────────────────────┘
   Top-down is "translation"; bottom-up is "abstraction"
```

## 1. OS + Compiler

- **Compiler**: translates a high-level language (e.g. C) through lexical analysis, parsing, semantic analysis, intermediate code generation, and optimization, and finally emits assembly or machine code.
- **OS**: manages processes, memory, the file system, and IO so that many programs can safely share one machine.
- Question answered: **How does a program get translated into instructions a machine can execute, and who manages those programs?**

## 2. VM: Virtual Machine

- A virtual machine abstracts the hardware into a uniform execution environment (e.g. a stack machine or bytecode VM).
- Benefits: portability, isolation, and easier language implementation (compile to VM instructions instead of CPU-specific machine code).
- Question answered: **How can an "imaginary machine" separate the language from the real hardware?**

## 3. Machine: Real CPU + Memory + Disk + IO

- A real machine consists of a CPU, memory, disk, and IO devices.
- Instructions are fetched from memory and decoded and executed by the CPU; data flows between memory, disk, and IO.
- Question answered: **How do VM instructions finally run on physical hardware?**

## 4. Register + Memory + ALU

- **Register**: the fastest storage inside the CPU.
- **Memory**: holds programs and data.
- **ALU**: performs arithmetic, logic, and comparison operations.
- One instruction cycle: `Fetch → Decode → Execute → Write back`.
- Question answered: **How does the CPU complete an instruction step by step internally?**

## 5. Gates

- All computation is ultimately built from logic gates: `NAND`, `AND`, `OR`, `NOT`, `XOR`.
- Gates form adders → ALU; flip-flops form registers → memory.
- Question answered: **How do circuits implement computation and memory using 0s and 1s?**

## Example: `a = b + c` Going All the Way Down

| Layer | What happens |
|-------|--------------|
| Compiler | Translates `a = b + c` into `LOAD b; LOAD c; ADD; STORE a` |
| VM | On a stack machine: push b, push c, execute add, pop into a |
| Machine | The CPU fetches instructions from memory and reads/writes data |
| Register / ALU | Loads b and c into registers, the ALU adds them, the result is written back |
| Gates | The adder is built from XOR, AND, and OR gates, adding bit by bit with carry |

## What I Learned

1. **Layered abstraction**: each layer only needs to know the interface of the layer below it, which is what makes building complex systems possible.
2. **Translation and execution**: from a high-level language down to logic gates is a chain of translations, ending in circuits that execute.
3. **Nothing is magic**: a computer is just a compiler, OS, VM, CPU, and gates stacked layer by layer.
4. *(Add your own takeaways, assignments, and project experience here)*

## References

- Course notes and assignments (add links)
- Related project repos (add links)
