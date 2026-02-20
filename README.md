Count Number of Nodes in a Singly Linked List (C)

This project demonstrates how to create and count nodes in a Singly Linked List using C programming language.

The program manually creates three linked list nodes using dynamic memory allocation and then traverses the list to count the total number of nodes.

📌 Description

In this program:

A Node structure is defined.

Three nodes are created using malloc().

The nodes are linked together.

The linked list is traversed.

The total number of nodes is counted and displayed.

This example helps in understanding linked list traversal and counting logic.

🧠 What is a Singly Linked List?

A Singly Linked List is a linear data structure where:

Each element (node) contains:

data

A pointer to the next node

The last node points to NULL.

Structure Used:
struct Node {
    int data;
    struct Node *next;
};
📂 Program Flow

Declare a pointer head.

Allocate memory for three nodes using malloc().

Link the nodes together.

Traverse the list using a temporary pointer.

Increment the counter until reaching NULL.

Print total node count.

🔁 Traversal Logic
temp = head;
while(temp != NULL) {
    count++;
    temp = temp->next;
}

Each iteration moves to the next node until the end of the list.

▶️ Sample Output
Total nodes = 3
⚙️ How to Compile and Run
1️⃣ Compile
gcc count_nodes.c -o count_nodes
2️⃣ Run
./count_nodes
⏱️ Time & Space Complexity

Time Complexity: O(n)
(Each node is visited once)

Space Complexity: O(n)
(Memory allocated for nodes)

Where:

n = Number of nodes in the linked list

📚 Concepts Covered

Singly Linked List

Dynamic Memory Allocation (malloc)

Pointer Traversal

Node Counting

⚠️ Limitations

Data values are not initialized.

Memory is not freed using free() (can be improved).

Nodes are created manually (not user input based).

👨‍💻 Author

Ritik Chauhan

If you want, I can also provide:

Dynamic node creation using user input

Full linked list operations (Insert, Delete, Display)

Version with proper memory deallocation (free())
