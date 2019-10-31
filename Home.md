# Notes for Computer Architecture

# Classes of Computers 
* Personal computers 
* Server computers 
* Supercomputers
* Embedded computers 
* GPUs
* Personal Mobile Device (PMD) 
* Cloud computing 

# Performance
* Algorithm
> number of operations 
* Programming language, compiler, architecture 
>  number of machine instructions 
* Processor and memory system 
> Determine how fast instructions are executed 
* I/O system (including OS) 
> Determines how fast I/O operations are executed

# Design Rules

1. Design for **Moore’s Law**
2. Use **abstraction** to simplify design
3. Make the **common case fast** 
4. Performance via **parallelism**
5. Performance via **pipelining** 
6. Performance via **prediction**
7. **Hierarchy** of memories
8. **Dependability** via redundancy


***

# Components of a Computer

## Input / Output 
User-interface devices 
> Display, keyboard, mouse
Storage devices
> Hard disk, CD/DVD, flash 
Network adapters 
> For communicating with other computers

#  Processor (CPU)
## ALU ╲_╱  ⍄  ⌲
### `Unidad Aritmético Lógica `


# Memory


***

# Response Time and Throughput
### Response time
How long it takes to do a task 
### Throughput
Total work done per unit time 
> tasks/transactions/... per hour 

How are response time and throughput affected by 
Replacing the processor with a faster version? 
Adding more processors? 

### Relative Performance
`Performance = 1/Execution Time`
"Computer X is n times faster than Y"
```python
 n =
 = Performance(Computer_X) / Performance(Computer_Y)  
 = Execution_Time(Computer_Y) / Execution_Time(Computer_X)
```
```python
'''
Example: time taken to run a program 
10s on A
15s on B 
'''
Execution_Time_A = 10
Execution_Time_B = 15
n = Execution_Time_B / Execution_Time_A
# n = 1.5
print(" So A is ", n, " times faster than B")
```
```python
Execution_Time = CPU_Time + Elapsed_Time
CPU_Time = CPU_Clock_Cycles * Clock_Cycle_Time 
CPU_Time = CPU_Clock_Cycles / Clock_Rate
CPU_Clock_Cycles = Instruction_Count * Cycles_Per_Instruction
CPU_Time = Instruction_Count * Cycles_Per_Instruction * Clock_Cycle_Time
CPU_Time = Instruction_Count * Cycles_Per_Instruction / Clock_Rate
CPU_Time = ( Instructions / Program) * (Clock_Cycles / Instruction) * (Seconds / Clock_Cycle)

```

