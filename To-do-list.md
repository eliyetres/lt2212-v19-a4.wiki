# To-do list
 1. __Tokenize the text__
	1. Read line by line (encode as utf8)
	2. Regex, remove punctuation
	3. Lowercase 
	4. Split on space
	5. Compare the English and French sentences, cut the longest to the same length as the short one.
	6. Save sentences in list of lists

2. __Split data into train and test sets__
	1. Split 80/20

3. __Create trigrams__
	1. Create n-grams for the words of each language(?).
	2. Use < start > padding tags.
	
4. __One hot encoding (vectorization)__
	1. One-hot encode words, use build in function.
	2. Both English and French needs to be encoded.
	3. Don't forget tags

5. __Feed forward neural network__
	1. Use PyTorch
	2. Change weights manually 
	3. Build or own softmax function (not allowed to use torch.nn layer classes)
	4. Use Adam optimizer

6. __Train__
	1. Write a script for training the…                    
		1. Language model. The model is trained from English to French. 
		2. Translation model. We should try to predict from French to English.
        2. We need to go through every word in the vocab and find the one that maximizes the output and put that in the n-gram.
	3. *BONUS*:
		1. Add a command-line option during training that pushes everything over to the GPU once training starts. 
7. __Test__
	1. Have no idea what to do here yet

8. __Write report__
	1. README.md
            1. Document on how to run the scripts.
            2. Document experiments in training and testing, including experiments with changing the layer size of the FFNN models and other parameters.
            3. *BONUS*:  Document your observations as to the performance of changing to GPU.
    2. CONTRIBUTION.md
        1. Describe team member contributions at a general/high level.