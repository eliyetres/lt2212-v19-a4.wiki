# To-do list
	 1. Tokenize the text
		a. Read line by line (encode as utf8)
		b. Regex, remove punctuation
		c. Lowercase 
		d. Split on space
		e. Compare the English and French sentences, cut the longest to the same length as the short one.
		f. Save sentences in list of lists

	2. Split data into train and test sets
		a. Split 80/20
	
	3. Create trigrams
		a. Create n-grams for the words of each language(?).
		b. Use <start> padding tags.
		
	4. One hot encoding (vectorization)
		a. One-hot encode words, use build in function.
		b. Both English and French needs to be encoded.

	5. Feed forward neural network
		a. Use PyTorch
		b. Change weights manually 
		c. Build or own softmax function (not allowed to use torch.nn layer classes)
		d. Use Adam optimizer

	6. Train
		a. Write a script for trianing the…
			i. Translation model.
			ii. Language model.
		b. BONUS:
			i. Add a command-line option during training that pushes everything over to the GPU once training starts. 
	7. Test
		a. Have no idea what to do here yet

	8. Write report
		a. README
			i. Document on how to run the scripts.
			ii. Document experiments in training and testing, including experiments with changing the layer size of the FFNN models and other parameters.
			iii. BONUS:  Document your observations as to the performance of changing to GPU.
		b. CONTRIBUTION
			i. Describe team member contributions at a general/high level.
