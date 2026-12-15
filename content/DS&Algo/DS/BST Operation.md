### Search x
```algo
int search(*root, int x)
{
	if (!root) return 0;
	else
		if (root -> data == x)
			return 1;
		else if (root -> data < x)
			return search(root -> right, x);
		else return search(root -> left, x);
}
```

### Insert x
```algo
Node insert(*root, intx x)
{
	if (!root) return new Node(x);
	else if (root -> data < x)
		root -> right =  insert(root -> right, x);
	else root -> left =  insert(root -> left, x);
}
```

### Delete x
先 search x 分成下列 case: 
- leaf: 直接刪
- degree - 1：刪 x ，將 x 父點 指向 x child
- degree -2 ：用 x 左子數最大 or 右子數最小取代 x，go to (1) or (2)
```algo
Node delete(*root, x)
{
	// 1. search x
	if (!root) return null;
	if (root -> data < x)
		root -> right = delete(root->right, x);
	else if (root -> data > x) 
		root -> left = delete(root->left, x);
	else // find x
	{
		if (!root -> left && !root -> right) // case: leaf
			free(root);
			return null;
		else if (!root -> left || !root -> right) // case: degree - 1
			Node *temp;
			if (!root->left)
				temp = root->left;
			else temp = root->right;
			free(root);
			return temp;
		else // case: degree - 2 , used max node in right
			temp = findMin(root -> right);
			root -> data = temp -> data;
			root -> right = delete(root -> right, temp -> data);	
	}
	return root;
}
```