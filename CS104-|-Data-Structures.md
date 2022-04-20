# ⛓️ Linked list

## ⭕ Node struct
```c++
template <typename T>
struct NODE {
    T key;
    NODE* pNext;
};
```

## ✨ Create node
Initialize a new node
```c++
template <typename T>
NODE* createNode(T key) {
    NODE* pNew = new NODE();
    
    pNew->key = key;
    pNew->pNext = NULL;
    
    return pNew;
}
```

## ➕ Add node after
Add a node after `pTarget` node
```c++
template <typename T>
void addNodeAfter(NODE* &pTarget, T key) {
    NODE* pNew = CreateNode(key);

    pNew->pNext = pTarget->pNext;
    pTarget->pNext = pNew;
}
```

## ➖ Delete node after
Delete the node after `pTarget` node
```c++
void delNodeAfter(NODE* &pTarget) {
    if (pTarget->pNext != NULL) {
        NODE* pToDel = pTarget->pNext;
        pTarget->pNext = pToDel->pNext;
        delete pToDel;
    }
}
```

---
---

# 🌱 Binary Search Tree

## ⭕ Node

### ➕ Add
```c++
template <typename T>
bool addNode(Node*& pRoot, T key) {
    if (pRoot == NULL) {
        Node *pNew= newNode(key);
        pRoot = pNew;
        
        return true;
    }
    
    if (key < pRoot->key)
        return addNode(pRoot->left, key);
    
    else if (key > pRoot->key)
        return addNode(pRoot->right, key);
    
    else
        return false;
}
```

### ➖ Delete
```c++
template <typename T>
void delNode(NODE* &pRoot, T key) {
    if (key < pRoot->key) {
        delNode(pRoot->pLeft, key);
    }
    
    else if (key > pRoot->key) {
        delNode(pRoot->pRight, key);
    }
    
    else {
        if (pRoot->pLeft == NULL) {
            NODE* pTemp = pRoot;
            pRoot = pRoot->pRight;
            delete pTemp;
        }
        
        else if (pRoot->pRight == NULL) {
            NODE* pTemp = pRoot;
            pRoot = pRoot->pLeft;
            delete pTemp;
        }
        
        else {
            // Min. of right subtree
            NODE* pTemp = pRoot->pRight;
            
            while(pTemp->pLeft != NULL)
            {
                pTemp = pTemp->pLeft;
            }
            
            pRoot->key = pTemp->key;
            delNode(pRoot->pRight, pTemp->key);
        }
    }
}
```

### 🔎 Find
```c++
template <typename T>
NODE* findNode(NODE *pRoot, T key) {
    if (pRoot == NULL) return NULL;
    if (pRoot->key == key) return pRoot;
    if (k < pRoot->key) return searchData(pRoot->pLeft, key);
    else return searchData(pRoot->pRight, key);
}
```

## 🌲 Tree

### 🔃 Rotate
```c++
void rotateLeft(NODE* &pivot) {
	NODE *target = pivot->pRight;

	pivot->pRight = target->pLeft;
	target->pLeft = pivot;
	pivot = target;
}
```

### 📏 Height
```c++
int treeHeight(NODE* pRoot) {
	if (pRoot == NULL) return 0;
	else return ( max(height(pRoot->pLeft), height(pRoot->pRight)) + 1 );
}
```

### 👟 Traverse
For in- and post-order, shift the `cout` line
```c++
// Pre-order
void NLR(NODE* pRoot) {
    if (pRoot == NULL) return;
    std::cout << pRoot->key << " ";
    NLR(pRoot->pLeft);
    NLR(pRoot->pRight);
}
```

---
---

# 📊 Sort algorithms

## 🐆 Speed

**Sample**: 10.000 random integer numbers ranged from `-5000` to `11000`. Use the same array for every test.

- **Interchange Sort**: &emsp;0.307814
- **Selection Sort**: &emsp;&emsp; 0.112652
- **Heapsort**: &emsp;&emsp;&emsp;&emsp;&nbsp; 0.002074
- **Quicksort**: &emsp;&emsp;&emsp;&emsp; 0.001728
- **Merge Sort**: &emsp;&emsp;&emsp;&nbsp; 0.001638

## 🔁🔁 Exchange sort
Compare 2 neighboring elements and swap them if needed.
```c++
template <typename T>
void exchangeSort(T a[], int n) {
    for (int i = 0; i < (n - 1); i++) {
        for (int j = (i + 1); j < n; j++) {
            if (a[i] > a[j]) {
                swap(a[i], a[j]);
            }
        }
    }
}
```

## ⏩🔁 Selection sort
Find the smallest element in sub-partition and swap them in front.

[Visualized](https://upload.wikimedia.org/wikipedia/commons/9/94/Selection-Sort-Animation.gif).

```c++
template <typename T>
void selectionSort(T a[], int n) {
    for (int i = 0; i < n - 1; i++) {
        int min = i;
        
        for (int j = i + 1; j < n; j++) {
            if (a[j] < a[min])
                min = j;
        }
        
        swap(a[i], a[min]);
    }
}
```

## 👟🌱 Heapsort
Use heap tree
```c++
template <typename T>
void heapify(T a[], int n, int m) {
    int l = 2 * m + 1;
    int r = 2 * m + 2;

    int max = m;

    if (l < n && a[l] > a[max]) max = l;
    if (r < n && a[r] > a[max]) max = r;

    if(max != m) {
        swap(a[m], a[max]);
        heapify(a, n, max);
    }
}

template <typename T>
void heapSort(T a[], int n) {
    for (int i = n / 2 - 1; i >= 0; i--)
        heapify(a, n, i);

    for (int i = n - 1; i >= 0; i--) {
        swap(a[0], a[i]);
        heapify(a, i, 0);
    }
}
```

## 📍🔛 Quicksort
Pick a pivot (first or last of partition) and shift it until its neighbouring elements satisfied sorting condition. Repeat for sub-partitions until each s-p have 2 (or 3) elements.

[Visualized](https://en.wikipedia.org/wiki/File:Quicksort-diagram.svg) for tail pivot.

```c++
template <typename T>
int qsPartition(T arr[], int start, int end)
{
 
    int pivot = arr[start];
 
    int count = 0;
    for (int i = start + 1; i <= end; i++) {
        if (arr[i] <= pivot)
            count++;
    }
 
    // Giving pivot element its correct position
    int pivotIndex = start + count;
    swap1(arr[pivotIndex], arr[start]);
 
    // Sorting left and right parts of the pivot element
    int i = start, j = end;
 
    while (i < pivotIndex && j > pivotIndex) {
        while (arr[i] <= pivot) {
            i++;
        }
        
        while (arr[j] > pivot) {
            j--;
        }
        
        if (i < pivotIndex && j > pivotIndex) {
            swap1(arr[i++], arr[j--]);
        }
    }
    
    return pivotIndex;
}

template <typename T>
void quickSort(T arr[], int start, int end)
{
    if (start >= end)
        return;
 
    int p = qsPartition(arr, start, end);
 
    quickSort(arr, start, p - 1);
    quickSort(arr, p + 1, end);
}
```

## ✂️🩹 Merge sort
Split partition into 2-element partitions and swap them if needed. Merge the sub-partitions into a new, sorted patition.

[Visualized](https://en.wikipedia.org/wiki/File:Merge-sort-example-300px.gif).

```c++
template <typename T>
void merger(T a[], int n, int l, int m, int r) {
    T tmp_l[n],
      tmp_r[n];
    int x = 0,
        y = 0;
    
    for (int i = l; i <= m; i++)
        tmp_l[x++] = a[i];
    for (int i = m + 1; i <= r; i++)
        tmp_r[y++] = a[i];
    
    int i = 0,
        j = 0,
        k = l;
    
    while (i < x && j < y) {
        if (tmp_l[i] <= tmp_r[j])
            a[k++] = tmp_l[i++];
        else
            a[k++] = tmp_r[j++];
    }
    while (i < x)
        a[k++] = tmp_l[i++];
    while (j < y)
        a[k++] = tmp_r[j++];
}

template <typename T>
void mergeSort(T a[], int n, int l, int r) {
    if (l >= r) return;
    
    int m = (l + r) / 2;
    mergeSort(a, n, l, m);           // Left sub-partition
    mergeSort(a, n, m + 1, r);       // Right sub-partition

    merger(a, n, l, m, r);
}
```

---
---

# ✡️ Graph

## 🧱 Structs
```c++
#define MAX_VERTEX 100
#define MAX_EDGE 100
#define INT_MAX 2147483647

struct Graph {
    int NumOfVertex;
    int Data[MAX_VERTEX][MAX_VERTEX];
};

struct Edge {
    int x, y, w;
};
```

## 🔢 Calculation
```c++
int totalWeight(Edge e[], int n) {
    int totalWeight = 0;
    
    for (int i = 0; i < n; i++) {
        totalWeight += e[i].w;
    }
    
    return totalWeight;
}


int totalEdges(Edge e[], int n) {
    #define N n
    
    int edges = 0;
    bool counted[N][N];
    
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            counted[i][j] = false;
        }
    }
    
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (e[i].w != 0 && !counted[i][j] && e[i].x == e[j].x && e[i].y == e[j].y) {
                edges++;
                counted[i][j] = true;
                counted[j][i] = true;
            }
        }
    }
    
    return edges;
}
```

## 🔎 Prim
1. Go to each vertex sequentially
2. Add the edge with smallest weight that connect to an un-visited vertex
3. Mark current vertex as visited
4. Loop until `n_ST = (VERTICES - 1)`

```c++
void prim(Graph g) {
    #define VERTICES g.NumOfVertex
    
    int n_ST = 0;
    Edge ST[MAX_EDGE];
    
    bool visited[VERTICES];
    
    for (int i = 0; i < VERTICES; i++) {
        visited[i] = false;
    }
    
    visited[0] = true;
    
    
    while (n_ST < (VERTICES - 1)) {
        int min = INT_MAX;
        int vtx_i = 0;                  //Visited
        int vtx_j = 0;                  //Un-visited
        
        //Check all visited vertices that connect to un-visited vertices
        for (int i = 0; i < VERTICES; i++) {
            if (visited[i]) {
                for (int j = 0; j < VERTICES; j++) {
                    if (visited[j] == false && g.Data[i][j] < min && g.Data[i][j] > 0) {
                        min = g.Data[i][j];
                        vtx_i = i;
                        vtx_j = j;
                    }
                }
            }
        }
        
        ST[n_ST].x = vtx_i;
        ST[n_ST].y = vtx_j;
        ST[n_ST].w = min;
        
        n_ST++;
        visited[vtx_j] = true;
    }
    
    
    std::cout << "[Prim] MST:\n";
    for (int i = 0; i < n_ST; i++) {
        std::cout << ST[i].x + 1 << " " << ST[i].y + 1 << " " << ST[i].w << "\n";
    }
    
    std::cout << "MST weight: " << totalWeight(ST, n_ST) << "\n";
}
```

## 📊 Kruskal
1. Sort all edges by weight in incrementing order
2. Add sorted edges sequentially so that they don't create a cycle within the MST
3. Loop until `n_ST = (VERTICES - 1)`

```c++
void kruskalAlgorithm(Graph g) {
    #define VERTICES g.NumOfVertex
    
    int n_ST = 0;
    Edge ST[MAX_EDGE];
    Edge graphEdges[MAX_EDGE];
    
    bool visited[VERTICES][VERTICES];
    
    for (int i = 0; i < VERTICES; i++) {
        for (int j = 0; j < VERTICES; j++) {
            visited[i][j] = 0;
        }
    }
    
    //Add all edges to graphEdges
    int n = 0;
    for (int i = 0; i < g.NumOfVertex; i++) {
        for (int j = 0; j < g.NumOfVertex; j++) {
            if (g.Data[i][j] > 0) {
                graphEdges[n].x = i;
                graphEdges[n].y = j;
                graphEdges[n].w = g.Data[i][j];
                n++;
            }
        }
    }
    
    //Sort edges by weight, incrementally
    for (int i = 0; i < (n - 1); i++) {
        for (int j = i + 1; j < n; j++) {
            if (graphEdges[i].w > graphEdges[j].w) {
                Edge temp = graphEdges[i];
                graphEdges[i] = graphEdges[j];
                graphEdges[j] = temp;
            }
        }
    }
    
    
    int edges = totalEdges(graphEdges, VERTICES);
    
    //edges*2 since each edge is added twice, (i,j) and (j,i)
    for (int i = 0; i < edges*2; i++) {
        if (n_ST >= g.NumOfVertex - 1) break;
        
        bool valid = true;
        
        if (graphEdges[i].w == 0) {
            valid = false;
        }
        
        else if (visited[graphEdges[i].x][graphEdges[i].y] == true) {
            valid = false;
        }
        
        else if (graphEdges[i].w == INT_MAX) {
            valid = false;
        }
        
        else {
            //Check if graph create cycle (2 about-to-be-connected vertices connect to the same third vertice)
            for (int j = 0; j < VERTICES; j++) {
                if (visited[graphEdges[i].x][j] == visited[graphEdges[i].y][j] && visited[graphEdges[i].x][j] != 0) {
                    valid = false;
                    break;
                }
            }
        }
        
        
        if (valid) {
            ST[n_ST].x = graphEdges[i].x;
            ST[n_ST].y = graphEdges[i].y;
            ST[n_ST].w = graphEdges[i].w;
            n_ST++;
            
            visited[graphEdges[i].x][graphEdges[i].y] = true;
            visited[graphEdges[i].y][graphEdges[i].x] = true;
        }
    }
    
    
    std::cout << "[Kruskal] MST:\n";
    for (int i = 0; i < n_ST; i++) {
        std::cout << ST[i].x + 1 << " " << ST[i].y + 1 << " " << ST[i].w << "\n";
    }
    
    std::cout << "MST weight: " << totalWeight(ST, n_ST) << "\n";
}
```