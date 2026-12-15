```algo
inToPost(val formular <string>)
{
	createStack(stack);
	set postFix is null String; // postFix = ''
	looper = 0;
	loop(looper < sizeof(formular))
	{
		token = formula[looper];
		
		//case: open or close parenthesis "()"
		if (token is open parenthesis)
			pushStack(stack, token);
		else if (token is close parenthesis)
			popStack(stack, token);
			loop (token not open parenthesis)
				concatenate token to postFix // postFix += token
				popStack(stack, token);
				
		//case: operator
		else if (token is opearator)
			Test priority of token to stack.top
			stackTop(stack, topToken)
			loop (not emptyStack(stack)
				AND priority(token) <= priority(topToken))
				{
					popStack(stack, tokenOut)
					concatenate tokenOut to postFix
					stackTop(stack, topToken)
				}
			pushStack(stack, token)
			
		else // case: character or operand
			concatenate token to postFix
		looper++
	}
	loop(not emptyStack(stack))
		popStack(stack)
		concatenate token to postFix
	return postFix
}
```