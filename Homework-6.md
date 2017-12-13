I.	Introduction

In this task, we adopted CNN, RNN and LSTM machine on a dataset applied by THUCTC (THU Chinese text classification). Consider the original dataset includes around 740,000 papers, so we only trained 10 classes and 6,500 items from each classes, for saving time of training process, and divided it into training set (5,000 items from each classes), validation set  (500 items from each) and testing set (1,000 items from each). We evaluated each machine performance based on time consuming during training process and the overall & each classes accuracy rate during testing processing to lead us the conclusion about performance of each machine we built.

II.	Objectives

•	Implement the RNN machine with CNews dataset.
•	Implement the LSTM machine with CNews dataset.
•	Compare the results between CNN, RNN and LSTM on this dataset, giving the conclusion based on the rate of accuracy, time consumption and model stability.

III.	Approaches

In this task, we will learn and practice RNN and LSTM model on data analysis. Same as CNN, the basic RNN also has three layers, input layer, hidden layer and output layer. But the difference, consider RNN has memorial ability, which is from its circuit structure, hidden layer can be connected to the next hidden layer (next RNN cell), and apply the information from last cell for the next one. In this way, RNN model is able to memory the data from the 1st RNN cell to Nth cell. However, it will cost the vanishing gradient problem. After the transmission between each cells, the sense of data from last one to next will be discreased gradually, so consider a long distance transmission, the data from 1st cell to 64th cell will be vanished. To solve this problem, we can apply LSTM model, an advanced version of RNN. The difference between LSTM and RNN is we add a “forget gate” for each cells to forget some information selectively to order to find the most useful data for each cells. 

IV.	Workflow

The workflow of RNN is quiet similar as we applied CNN in our last task, and its structure as followed.
•	Embedding  layer: compress words into vectors
•	2 layer of RNN cells (no pooling layer): extract the important features from each vectors we obtain, due to the order of text, multi-layers RNN structure can have a good performance due to its sequence ability.
•	2 full connection layers: compress the feature we extracted into small amount features for next processing.
•	Softmax layer: compress the features into labels and compare with our targets.
LSTM structure is really close to RNN, except:
•	2 LSTM layers after embedding: multi-layer of LSTM can optional decide if the content from last cell should abandon or not.

V.	Datasets

As we mentioned, datasets spilt into three sets: 
•	cnews.train.txt: Training set includes 5,000 items from each classes, totally 50,000 items.
•	cnews.val.txt: Validation set includes 500 items from each classes, totally 5,000 items.
•	Cnew.test.txt: Testing set includes 1,000 items from each classes, totally 10,000 items.
Classify to 10 classes, sports, finance, real estates, livings, educations, technology, fashion, politics, games and entertainment.  DATA/cnews_loader.py as the methods for data initialization, then we can obtain data as followed,
Data	Shape	Data	Shape
x_train	[50000, 600]	y_train	[50000, 10]
x_val	[5000, 600]	y_val	[5000, 10]
x_test	[10000, 600]	y_test	[10000, 10]

VI.	Parameters

CNN Configuration	RNN Configuration	LSTM Configuration
embedding_dim = 64
seq_length = 600
num_classes = 10
num_filters = 256
kernel_size = 5
vocab_size = 5000
hidden_dim = 128
dropout_keep_prob = 0.5
learning_rate = 1e-3
batch_size = 64
num_epochs = 10
	embedding_dim = 64      
seq_length = 600        
num_classes = 10        
vocab_size = 5000      
num_layers= 1           
hidden_dim = 64       
rnn = 'basic'           
dropout_keep_prob = 0.2 
learning_rate = 1e-3    
batch_size = 128         
num_epochs = 10    
	embedding_dim = 64      
seq_length = 600        
num_classes = 10        
vocab_size = 5000      
num_layers= 1           
hidden_dim = 64       
rnn = 'lstm'           
dropout_keep_prob = 0.2 
learning_rate = 1e-3    
batch_size = 128         
num_epochs = 10    



VII.	Evaluations

Best training result:
	Training set	Validation set	Testing set
	Loss	Accuracy	Iteration	Time	Loss	Accuracy	Iteration	Time	Loss	Accuracy	Iteration	Time
CNN	0.028	98.44%	2,500	1:14:04	0.19	95.08%	Nan	Nan	0.14	96.13%	Nan	Nan
RNN	0.54	85.16%	1,400	0:20:39	0.87	77.20%	Nan	Nan	0.68	80.64%	Nan	Nan
LSTM	0.4	85.16%	1,400	1:00:56	0.7	82.18%	Nan	Nan	0.52	85.01%	Nan	Nan

According to the results we trained, it is clearly shown that CNN model has the best training result, loss of each sets can converge to the lowest among these 3 models, and in the training set only 0.028, still remain over 95% on the rest sets. Its average time consumption 2.96 mins per 1,000 iterations is higher than RNN, which only 1.43 mins per 1,000, however, much lower than LSTM model, which is more than 5 mins. Compare with RNN and LSTM, they have some performance on training phase, however, obvious different on the rest sets and LSTM has 5% accuracy higher than RNN on each. 












The trend of loss and accuracy on tensorboard also shown us the same conclusion. Ciel line represents CNN’s loss and accuracy, which purple is LSTM and dark blue is RNN. However, our training result cannot prove the drawbacks of RNN and LSTM models, the probability of this performance is much worse than CNN due to the hype-parameters adjustments, on some certain datasets LSTM can have quiet similar accuracy as CNN model.

VIII.	Conclusions

In this task, we learnt and practice 3 models on text classification and the training results shown us, CNN has better performance compare with another 2 models, however, the benefits of RNN and LSTM is the application of multi-cells and theoretically can lead us good performance with some time sequence problems, and text relatives issue exactly in this area. 
And another interesting fact should be noticed, on training different classes, models have different performance. Sports and real estate always have higher accuracy of prediction than the rest classes, even on RNN and LSTM. And livings class has the worst accuracy on 3 models training processing, the possible reasons is about the specialist of words from each classes, livings word has universal characteristic.
