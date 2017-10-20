| MODEL          | Language Pair | Epochs  | Steps | newstest2014 BLUE | newstest2015 BLUE | Pre-trained model | Config file |
|:--------------:|:-------------:|:-------:|:----: |:----------------: |:----------------: | :----------------:| :----------------:| 
| nmt_one        | De->En        |    7    |103614 | 23.25             | 24.67             | [Download](https://drive.google.com/file/d/0B8NYpqxq57n7SDBuMW1Xa25iREU/view?usp=sharing) | [here](https://github.com/NVIDIA/OpenSeq2Seq/blob/master/example_configs/nmt_one.json)  |
| open_nmt_692-like  | De->En    |   13    | 208923|  20.20            | 18.68             | [Download](https://drive.google.com/file/d/0B8NYpqxq57n7RDdfS083bV9CUU0/view?usp=sharing) | [here](https://github.com/NVIDIA/OpenSeq2Seq/blob/master/example_configs/open_nmt_692-like.json) |
| gnmt_like      | De->En        |  ~13    | 320040|  26.04            | 27.77             | [Download](https://drive.google.com/file/d/0B8NYpqxq57n7ZmViMzlTb0YtZGM/view?usp=sharing) | [here](https://github.com/NVIDIA/OpenSeq2Seq/blob/master/example_configs/gnmt_like.json) |


Train longer (and/or using more GPUs) to get better results.