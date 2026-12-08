# Experiment-No.-3-Program-to-Implement-Banker-s-Algorithm-

## Aim

To write and execute a Python program to implement the Banker's Algorithm for deadlock avoidance and determine whether the system is in a safe state by finding a safe sequence of process execution.

## Algorithm

1. Start.
2. Read the number of processes (`n`) and the number of resource types (`m`).
3. Input the following:
   - Allocation Matrix
   - Maximum Need Matrix
   - Available Resources Vector
4. Calculate the Need Matrix using:

   `Need = Maximum - Allocation`

5. Initialize:
   - `Work = Available`
   - `Finish[i] = False` for all processes.
6. Search for a process `Pi` such that:
   - `Finish[i] == False`
   - `Need[i] <= Work`
7. If such a process is found:
   - Add the process to the Safe Sequence.
   - Update:
     - `Work = Work + Allocation[i]`
     - `Finish[i] = True`
8. Repeat Steps 6 and 7 until all processes are marked as finished or no suitable process is found.
9. If all processes are finished:
   - Display the Safe Sequence.
   - Print "System is in a Safe State."
10. Otherwise:
    - Print "System is in an Unsafe State."
11. Stop.

## Procedure for Executing the Python Program

1. Open a Python programming environment (Python IDLE, VS Code, or PyCharm).
2. Create a new Python source file.
3. Type or paste the Banker's Algorithm program into the editor.
4. Save the file with the `.py` extension (e.g., `bankers.py`).
5. Run the program.
6. Enter the number of processes and resource types.
7. Input the Allocation Matrix, Maximum Matrix, and Available Resource Vector.
8. Observe the Need Matrix, Safe Sequence, and system state (Safe or Unsafe) displayed on the screen.

## Program

```python
# Program to implement Banker's Algorithm

n = int(input("Enter number of processes: "))
m = int(input("Enter number of resources: "))

print("\nEnter Available resources:")
available = list(map(int, input().split()))

print("\nEnter Max matrix:")
max_matrix = []

for i in range(n):
    row = list(map(int, input(f"P{i}: ").split()))
    max_matrix.append(row)

print("\nEnter Allocation matrix:")
allocation = []

for i in range(n):
    row = list(map(int, input(f"P{i}: ").split()))
    allocation.append(row)

need = []

for i in range(n):
    row = []
    for j in range(m):
        row.append(max_matrix[i][j] - allocation[i][j])
    need.append(row)

print("\nNeed Matrix:")

for row in need:
    print(row)

work = available.copy()
finish = [False] * n
safe_sequence = []

while len(safe_sequence) < n:
    found = False

    for i in range(n):
        if not finish[i]:
            if all(need[i][j] <= work[j] for j in range(m)):
                for j in range(m):
                    work[j] += allocation[i][j]

                finish[i] = True
                safe_sequence.append(i)
                found = True

    if not found:
        break

if len(safe_sequence) == n:
    print("\nSystem is in a SAFE state.")
    print("Safe Sequence:", end=" ")

    for i in safe_sequence:
        print(f"P{i}", end=" ")

    print()
else:
    print("\nSystem is in an UNSAFE state.")
```

## Output

**Sample Input:**

```text
Enter number of processes: 5
Enter number of resources: 3

Enter Available resources:
3 3 2

Enter Max matrix:
P0: 7 5 3
P1: 3 2 2
P2: 9 0 2
P3: 2 2 2
P4: 4 3 3

Enter Allocation matrix:
P0: 0 1 0
P1: 2 0 0
P2: 3 0 2
P3: 2 1 1
P4: 0 0 2
```

**Expected Output:**

<img width="565" height="828" alt="image" src="https://github.com/user-attachments/assets/974cf244-86ab-4ca0-a2b6-de90a203a882" />


## Result

Thus, the Python program to implement the Banker's Algorithm was executed successfully, and the system state was determined. The safe sequence was obtained, confirming that the system is in a Safe State.
