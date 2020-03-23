s2vt link: [https://github.com/vsubhashini/caffe/tree/recurrent/examples/s2vt](https://github.com/vsubhashini/caffe/tree/recurrent/examples/s2vt)  
s2vt coco-caption link : [https://github.com/vsubhashini/caption-eval](https://github.com/vsubhashini/caption-eval)  
coco-caption Link : [https://github.com/tylin/coco-caption](https://github.com/tylin/coco-caption)  
coco-caption Paper : [file:///home/ivcl/Downloads/1504.00325.pdf](file:///home/ivcl/Downloads/1504.00325.pdf)
# 주의할 점
- bleu.py
    - assert(gts.keys() == res.keys()) :  
AssertError 함수에 나는 조건 에러로 json 으로 변환되는 keys 는 imageid를 나타내며,
gts(predicted.json) 과 res(references.json)에는 각각 같은 imageid가 있어야한다. 