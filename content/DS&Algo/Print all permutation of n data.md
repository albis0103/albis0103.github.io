```c
void perm(char[] list, int i, int n)
{
	int j, temp;
	if (i == n) // recursion 終止條件
	{
		for(j = 1; j <= n; j++)
			printf("%c", list[j]);// 列印當時整個list內容
	} else {
		for(j = i; j < n; j++){
			SWAP(list[i], list[j]); // list[j] 當 head
			perm(list, i+1, n);
			SWAP(list[i], list[j]);
		}
	}
}
```