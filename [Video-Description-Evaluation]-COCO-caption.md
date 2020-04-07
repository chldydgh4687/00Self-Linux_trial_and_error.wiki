### coco-caption Link : [https://github.com/tylin/coco-caption](https://github.com/tylin/coco-caption)  
### coco-caption Paper : [https://arxiv.org/pdf/1504.00325.pdf](https://arxiv.org/pdf/1504.00325.pdf)

---
requirements
```
$apt-get update
$apt-get install python-tk
$apt install default-jre
```
---
### Captioning을 평가하는 기준

- BLEU
- METEOR
- ROUGE-L
- CIDEr

---

### 평가식의 PARAMETER
- I(i) : 프레임
- C : candidate caption 예측된 caption
- S : reference caption 답안 caption
- n-gram : a set of one or more ordered words 하나 혹은 더 많이 배열된 단어들의 세트, 여기서는 1~4까지의 단어들로 만들어진다.
---

### BLEU  
- 배열되는 단어(n-grame)들의 유사도에 대한 지표 길이가 길어지는 문장의 비교가 결과가 좋지않다.
- However, at a senetence-level the n-gram matches for higher n rarely occur. AS a reuslts, BLEU performs poorly when comparing individual sentences.  
### ROUGE-L
- 양 캡션 문장에 중복되있는 단어들을 기반으로 측정된 점수
### METEOR
- 문장간의 1:1 의 일치성의 목적으로 단어들의 할당의 발생함으로써 생기는 점수 지표.  
### CIDEr
-The CIDEr metric measures consensus in image captions by performing a Term Frequency Inverse Document Frequency(TF-IDF) weighting for each n-gram.
- 가중치를 통해서 단어 정보의 의미성을 판단. 이는 후보 캡셔과 답안 캡션들 사이의 코사인 평균의 유사성을 사용하여 나오는 cost 이다.

---

s2vt link: [https://github.com/vsubhashini/caffe/tree/recurrent/examples/s2vt](https://github.com/vsubhashini/caffe/tree/recurrent/examples/s2vt)  
s2vt coco-caption link : [https://github.com/vsubhashini/caption-eval](https://github.com/vsubhashini/caption-eval)  
# 주의할 점
- bleu.py
    - assert(gts.keys() == res.keys()) :  
AssertError 함수에 나는 조건 에러로 json 으로 변환되는 keys 는 imageid를 나타내며,
gts(predicted.json) 과 res(references.json)에는 각각 같은 imageid가 있어야한다. 
---
### s2vt_paper(vgg)  
![](https://raw.githubusercontent.com/chldydgh4687/Video-captioning/master/wiki/S2VT/s2vt_paper.png)
### vgg  
![](https://raw.githubusercontent.com/chldydgh4687/Video-captioning/master/wiki/S2VT/s2vt.png)
### Downloaded_v4  
![](https://raw.githubusercontent.com/chldydgh4687/Video-captioning/master/wiki/S2VT/v4.png)
### extracted_v4  (iter 10000)
![](https://raw.githubusercontent.com/chldydgh4687/Video-captioning/master/wiki/S2VT/ev4.png)
### extracted_v4_trial1 (iter 10000)
- CIDEr : 64.7
- bleu_4: 40.7
- bleu_3: 51.5
- bleu_2: 62.0
- bleu_1: 75.2
- Rouge_L: 66.9
- METEOR : 30.9
### extracted_v4_trial2 (iter 10000)
- CIDEr : 69.1
- bleu_4: 41.7
- bleu_3: 52.5
- bleu_2: 62.9
- bleu_1: 76.5
- Rouge_L: 67.4
- METEOR : 31.5

