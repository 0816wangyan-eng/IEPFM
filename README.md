#### Item-enhanced Preference Modeling with Mixture-of-Expert Network for Multi-Behavior Recommendation

This is an implementation of IPMME on Python 3

The Pytorch version is available in *requirements.txt*



#### Getting Started

First, run the data\_process.py file in data/xxx to collate the data set.

you can run Tmall dataset with:

`python3 main.py --data\\\_name tmall`

The optimal hyperparameters for the model are shown in the table below:

|Dataset|num\_experts|ssl\_tau| ssl\_reg |reg\_weight|lr| scale |layer|
|:-:|:-:|:-:|:--------:|:-:|:-:|:-----:|:-:|
|Tmall|18|1.0|   0.01   |1e-3|3e-4| 0.001 |2|
|Taobao|22|0.9|   0.1    |1e-3|3e-4|  0.1  |3|
|Yelp|10|0.6|   0.1    |1e-3|3e-4|   1   |2|



