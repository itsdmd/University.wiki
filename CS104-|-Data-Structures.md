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

## ➕ Insert node
```c++
template <typename T>
bool insertNode(Node*& pRoot, T key) {
    if (pRoot == NULL) {
        Node *pNew= newNode(key);
        pRoot = pNew;
        
        return true;
    }
    
    if (key < pRoot->key)
        return insertNode(pRoot->left, key);
    
    else if (key > pRoot->key)
        return insertNode(pRoot->right, key);
    
    else
        return false;
}
```

## ➖ Delete node
```c++
template <typename T>
void deleteNode(NODE* &pRoot, T key) {
    if (key < pRoot->key) {
        deleteNode(pRoot->pLeft, key);
    }
    
    else if (key > pRoot->key) {
        deleteNode(pRoot->pRight, key);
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
            deleteNode(pRoot->pRight, pTemp->key);
        }
    }
}
```

## 🔎 Find node
```c++
template <typename T>
NODE* findNode(NODE *pRoot, T key) {
    if (pRoot == NULL) return NULL;
    if (pRoot->key == key) return pRoot;
    if (k < pRoot->key) return searchData(pRoot->pLeft, key);
    else return searchData(pRoot->pRight, key);
}
```

## 🔄 Rotate tree
```c++
void rotateLeft(NODE* &pivot) {
	NODE *target = pivot->pRight;

	pivot->pRight = target->pLeft;
	target->pLeft = pivot;
	pivot = target;
}
```

## 📏 Tree height
```c++
int treeHeight(NODE* pRoot) {
	if (pRoot == NULL) return 0;
	else return ( max(height(pRoot->pLeft), height(pRoot->pRight)) + 1 );
}
```

## 👟 Tree traverse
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