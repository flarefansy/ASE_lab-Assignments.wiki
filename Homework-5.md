Implement Text classification with CNN model to train a new dataset into 10 different classes.

Dataset downloaded from a set group of THUCTC. We only applied 10 classes among them and each classes include 6,500 samples.
•	cnew.train.txt: training set (50,000 items).
•	cnew.val.txt: validation set (5,000 items).
•	cnew.test.txt: testing set (10,000 items).

Pre-conditioning dataset, data/cnew_loader.py is the program pre-treat the three sets of data.
•	Read_file(): read the txt files.
•	Build_vocab(): Build the vocabulary sheet.
•	Read_vocab(): Read the sheet above, transform into dictionary: {word: id}.
•	Read_category(): Transform into dictionary: {class: id}.
•	To_words(): Transform data represented by id into words.
•	Process_file(): Transform words into a fixed length id.
•	Batch_iter(): For CNN training batch size.    

Classify all samples into 10 different classes, including “Sport, Finance, Real estate, Living, Education, Technology, Fashion, Politics, Game, Entertainment”.

Spilt dataset into training, validation and test sets. Fill in the CNN machine, including an embedding layer, a convolution layer, a max pooling layer and a full connection layer, applying drop-out method. Relu activation function with full connection layer and a softmax as classifier at last to compare prediction value and labels in dataset. Loss function is cross entropy and adam optimizer for adjusting weights.