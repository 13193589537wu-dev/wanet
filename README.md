#### 介绍
deep learning
###

### Data Resources
The data are available at https://pan.baidu.com/s/1GHf_GYWWyPy2Fjv3p4xX5A?pwd=1353. 

### Training
#### 1 gpus
bash tools/dist_train.sh configs/wanet/Wanet.py 1
#### 4 gpus
bash tools/dist_train.sh configs/wanet/Wanet.py 4
### Testing 
python tools/test.py configs/wanet/Wanet.py /path/to/... --eval mIoU

