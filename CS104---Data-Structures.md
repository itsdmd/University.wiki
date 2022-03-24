# Linked list

## Node struct
```c++
template <typename T>
struct NODE {
    T key;
    
    NODE* pNext;
};
```

## Create node
Initialize a new node
```c++
template <typename T>
NODE* CreateNode(T inp) {
    NODE* pNew = new NODE();
    pNew->data = inp;
    pNew->pNext = NULL;
    return pNew;
}
```

## Add node after
Add a node after `pTarget` node
```c++
template <typename T>
void AddNodeAfter(NODE* &pTarget, T key) {
    NODE* pNew = CreateNode(key);

    pNew->pNext = pTarget->pNext;
    pTarget->pNext = pNew;
}
```

## Delete node after
Delete the node after `pTarget` node
```c++
void DelNodeAfter(NODE* &pTarget) {
    if (pTarget->pNext != NULL) {
        NODE* pToDel = pTarget->pNext;
        pTarget->pNext = pToDel->pNext;
        delete pToDel;
    }
}
```