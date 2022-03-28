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
NODE* createNode(T inp) {
    NODE* pNew = new NODE();
    pNew->data = inp;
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

### 🔄 Rotate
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

# 📊 Sort algorithms

## 🐆 Speed

**Sample**: 10.000 random integer numbers ranged from `-5000` to `11000`. Use the same array for every test.

- **Interchange Sort**: &emsp;0.307814
- **Selection Sort**: &emsp;&emsp; 0.112652
- **Heapsort**: &emsp;&emsp;&emsp;&emsp;&nbsp; 0.002074
- **Quicksort**: &emsp;&emsp;&emsp;&emsp; 0.001728
- **Merge Sort**: &emsp;&emsp;&emsp;&nbsp; 0.001638

## 🔄🔄 Interchange sort
Compare 2 neighbouring elements and swap them if needed.
```c++
template <typename T>
void interchangeSort(T a[], int n) {
    for (int i = 0; i < n - 1; i++) {
        for (int j = i + 1; j < n; j++) {
            if (a[i] > a[j]) {
                swap(a[i], a[j]);
            }
        }
    }
}
```

## 🔛🔄 Selection sort
Find the smallest element in partition and swap them in front.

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
Pick a pivot (first or last of partition) and shift it until its neighbouring elements satisfied sorting condition. Repeat for sub-partitions until they have 1 element.

[Visualized](https://en.wikipedia.org/wiki/File:Quicksort-diagram.svg) for tail pivot.

```c++
// Head position pivot

template <typename T>
void quickSort(T a[], int l, int r) {
    if (l >= r) return;
    
    int pv = a[l],
        count = 0;      // Number of to-be-swapped elements
    
    for (int i = l + 1; i <= r; i++) {
        if (a[i] <= pv)
            count++;
    }
    
    // Init pivot index
    int pv_idx = l + count;
    swap(a[pv_idx], a[l]);
    
    
    int i = l, j = r;

    while (i < pv_idx && pv_idx < j) {
        while (a[i] <= pv)
            i++;

        while (a[j] > pv) j--;

        if (i < pv_idx && j > pv_idx)
            swap(a[i++], a[j--]);
    }
 
    quickSort(a, l, pv_idx - 1);
    quickSort(a, pv_idx + 1, r);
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