### Abstract
- 해당 논문은 Video to Text 로 video description 혹은 video-captioning 이라는 기술의 명칭으로 불린다. 데이터셋으로는 과적합을 피하기 위한 다양성을 통하여, 유트브 영상에 대한 (MSVD)데이터셋등등으로 구성되어있다.   
- 위 논문의 기술의 데이터셋은 미리 뽑아져있는 단어와 자막을 text파일로 포맷팅하여, 'vid154':'youtube_id_초1_초2' 로 이루어진 Url 파일과 'vid154' : ['자막1','자막2'....] 로 이루어진 정답이 주어진 text 파일이 있다. 
- 위처럼 이루어진 train_text 파일을 통하여, 초1,초2 의 ffmpeg 의 portion of video 를 통하여 부분을 다운받아서 Extract_Feature.py 의 VGG16모델을 통하여, 각 프레임의 feature들을 .npy 벡터로 저장한다.
- 트레이닝과 테스트 방식은 뽑아낸 Feature 들은 RNN 인 TOP LSTM LAYER을 통하여 Video frame sequence의 역할로 비디오 프레임에 해당하는 feature들을 the next layer에서의 <pad>의해서 hidden representation 를 통해 영상 프레임을 잇는다. 3.1.(2) 위 과정이 끝날 경우 ( 프레임이 없는 경우 ), <BOS>란 시작 태그가 주어지며, 인코딩에서 했던 사슬을 PARAMETER θ(세타) 식과 (5)에 해당하는 softmax 함수에 의하여, <EOS> 가 토큰을 받을 때까지 벡터에 해당하는 단어를 병합한다. (decoding_stage)    
---  
### S2VT Architecture
![](https://raw.githubusercontent.com/chldydgh4687/LinuxGuide/master/wiki/S2VT/Arch_S2VT.png)
![](https://github.com/chldydgh4687/LinuxGuide/blob/master/wiki/S2VT/S2VT.png?raw=true)
---
### Paper : [https://vsubhashini.github.io/s2vt.html](https://vsubhashini.github.io/s2vt.html)
### Paper_git : [https://github.com/vsubhashini/caffe/tree/recurrent/examples/s2vt](https://github.com/vsubhashini/caffe/tree/recurrent/examples/s2vt)
### Paper_home : [https://vsubhashini.github.io/s2vt.html](https://vsubhashini.github.io/s2vt.html)

---

### How to use Technology of the Paper 
1. caffe를 설치한다.
2. Paper_git 구버전 caffe의 브런치를 clone 한다.
```
git clone -b recurrent --single-branch https://github.com/vsubhashini/caffe.git
```
3. 해당 clone된 caffe의 s2vt 풀더를 원래 home 풀더에 설치된 caffe를 설치한 풀더의 examples풀더로 넣는다.
4. ./get_s2vt.sh(val.txt, caffemodel다운) , ./download_data.sh(미리 feature가 뽑힌 data.txt) 이용하여 다운로드 하지 말고(명령어로는 완벽히 다운이 안되는 문제가 있음), 수동으로 paper_home 링크에서 [MSVD Data: Pre-processed MSVD Video Data](https://www.dropbox.com/sh/whatkfg5mr4dr63/AACKCO3LwSsHK4_GOmHn4oyYa?dl=0) 의 파일을 모두 받는다.
5. vgg.caffemodel 은 snapshots으로 옮긴다., yt_*.txt들은 data 풀더를 생성하여 넣는다.
6. paper_home에서 [PROCESSED_DATA](https://www.dropbox.com/sh/4ecwl7zdha60xqo/AAC_TAsR7SkEYhkSdAFKcBlMa?dl=0) 곳에서 학습과 coco 평가를 할 정답 파일. sents_test_lc_nopunc.txt , sents_train_lc_nopunc.txt, sents_val_lc_nopunc.txt 파일들을 data 풀더에 다운받는다.
7. 이 후 해당 s2vt 경로에서 다음 명령어를 실행시켜서, yt_train, yt_val 로 미리 뽑아진 벡터 .txt 파일을 caffe 네트워크의 인풋이 되는 hdf5 data로 변환해준다.(풀더가 생기지 않는 오류가 있을 수 있다.no directory 이 생기는 경우 풀더를 생성해준다.)
```
python framefc7_stream_text_to_hdf5_data.py
```
8. 이제 트레이닝을 한다. s2vt.prototxt 로 가서 hdf5 변환할 때 초기값에 따라 32 16 으로 되는데, 본인은 16으로 되어서 다음 밑의 코드에서 hdf5_data_param 경로와 layer dim 사이즈 중에 첫 input을 16으로 했다.
```
name: "s2vt"
layer {
  name: "data"
  type: "HDF5Data"
  top: "cont_sentence"
  top: "input_sentence"
  top: "target_sentence"
  top: "stage_indicator"
  top: "frame_fc7"
  include { phase: TRAIN }
  hdf5_data_param {
    source: "./hdf5/buffer_16_s2vt_80/train_batches/hdf5_chunk_list.txt"
    batch_size: 80
  }
}
layer {
  name: "data"
  type: "HDF5Data"
  top: "cont_sentence"
  top: "input_sentence"
  top: "target_sentence"
  top: "stage_indicator"
  top: "frame_fc7"
  include {
    phase: TEST
    stage: "test-on-train"
  }
  hdf5_data_param {
    source: "./hdf5/buffer_16_s2vt_80/train_batches/hdf5_chunk_list.txt"
    batch_size: 80
  }
}bottom: "stage_indicator"
layer {
  name: "data"
  type: "HDF5Data"
  top: "cont_sentence"
  top: "input_sentence"
  top: "target_sentence"
  top: "stage_indicator"
  top: "frame_fc7"
  include {
    phase: TEST
    stage: "test-on-val"
  }
  hdf5_data_param {
    source: "./hdf5/buffer_16_s2vt_80/valid_batches/hdf5_chunk_list.txt"
    batch_size: 80
  }
}
layer {
  name: "reshape_stg_indicator" # from 80 32 to 80 32 1 to concat
  type: "Reshape"
  bottom: "stage_indicator"
  top: "stage_indicator_3axis"
  reshape_param {
    shape {
      dim: 80
      dim: 16
      dim: 1
    }
  }
}
```
9. caffe는 다음과 같은 명령어로 학습을 시킨다. (본인의 caffe는 home에 설치)
```
$~(caffe를 설치한 경로)/build/tools/caffe train --solver ./s2vt_solver.prototxt
$~/caffe/build/tools/caffe train --solver ./s2vt_solver.prototxt
```

10. TEST 는 Run the captioner에 써져있는 것처럼
```
python s2vt_captioner.py -m (5번 과정에서 나온 .caffemodel의 filename)
```
- val 데이터에 대한 예측을 진행
```
$python s2vt_captioner.py -m s2vt_solver_iter_25000
```
- test 데이터에 대한 예측을 진행
```
$python s2vt_captioner.py -m s2vt_solver_iter_25000 -t
```
11. 결과 .txt는 results에 다음과 같이 예측 문장을 가진 test.s2vt_solver_iter_25000_beam_size_1.txt 파일이 생성
```
(일부 내용)
beam_size_1	vid1781	A small bear is walking on the ground.
beam_size_1	vid1921	A man is talking on the road.
beam_size_1	vid1750	The boys are playing.
beam_size_1	vid1528	A man is playing a guitar.
beam_size_1	vid1529	A man is talking on a street.
beam_size_1	vid1522	A man is taking a long board.
beam_size_1	vid1523	A man is riding a bicycle.
beam_size_1	vid1520	A man is playing with a room.
beam_size_1	vid1521	A man is playing with his hands.
beam_size_1	vid1526	A man is playing.
beam_size_1	vid1527	A man is playing a guitar.
beam_size_1	vid1524	A man is playing a guitar.
beam_size_1	vid1525	A small bear is sitting on the floor.
beam_size_1	vid1319	A man is running.
beam_size_1	vid1318	A man is sitting on a street.
beam_size_1	vid1311	A cat is playing with a toy.
beam_size_1	vid1310	A dog is eating.
beam_size_1	vid1313	The people are dancing.
beam_size_1	vid1312	A band is performing on a stage.
beam_size_1	vid1315	The man is doing the something.
beam_size_1	vid1314	A line of a race race.
beam_size_1	vid1317	A man is exercising.
beam_size_1	vid1316	A man is playing a card with his hand.
beam_size_1	vid1510	A woman is cracking open eggs.
beam_size_1	vid1416	A cat is sitting on the floor.
beam_size_1	vid1417	A man is taking a bath.
beam_size_1	vid1414	A man is chasing a man.
beam_size_1	vid1415	A man is driving a car on his front side of a car.
beam_size_1	vid1412	A man is playing with the house.
```
---
### coco-evaluation 평가 방법
1. [https://github.com/tylin/coco-caption](https://github.com/tylin/coco-caption) 에서 clone을 다운받아 s2vt풀더에 붙여넣는다.
2. [https://github.com/vsubhashini/caption-eval](https://github.com/vsubhashini/caption-eval)에서 clone을 다운받아 s2vt풀더에 소스코드 붙여넣는다.
3. test를 평가하고 싶다면 다음과 같은 명령어로 test 정답 문장을 json 파일로 변환시킨다.
```
$python create_json_references.py -i data/sents_test_lc_nopunc.txt -o data/sents_test_lc_nopunc.json
```
4. 다음과 같은 명령어로 예측한 test 문장이 얼마나 test 정답과 유사한지 coco 점수 항목으로 평가된다.
```
$python run_evaluations.py -i results/test.s2vt_solver_iter_25000_beam_size_1.txt -r data/sents_test_lc_nopunc.json
```
---
### 돌려보고 난 후의 s2vt 풀더
![](https://github.com/chldydgh4687/LinuxGuide/blob/master/wiki/S2VT/contents.png?raw=true)
- hdf5/buffer_16_s2vt_80/train_batches 의 풀더 내  
![](https://raw.githubusercontent.com/chldydgh4687/LinuxGuide/master/wiki/S2VT/hdf5.png)
--- 
### Reference : [https://github.com/vijayvee/video-captioning](https://github.com/vijayvee/video-captioning)

### How to Demo (해당 논문을 시현해보기 위해서 위 링크를 참조하였다.)
1. Install all the packages mentioned in the 'Requirements' section for the smooth running of this project.
2. Using [Vid2Url_Full.txt](text_files/Vid2Url_Full.txt), download the dataset clips from Youtube and store in <YOUTUBE_CLIPS_DIR>.
   * Example to use Vid2Url - {'vid1547': 'm1NR0uNNs5Y_104_110'}
   * YouTube video identifier - m1NR0uNNs5Y  
   * Start time - 104 seconds, End time - 110 seconds
   * Download frames between 104 seconds and 110 seconds in https://www.youtube.com/watch?v=m1NR0uNNs5Y
   * Relevant frames for video id 'vid1547' have been downloaded
(다운로드를 받고 해당 repo의 이슈를 통하여 구간 영상을 나누고 해당 youtube영상의 위치로 보내주었다.)
3. Pass downloaded video paths and batch size (depending on hardware constraints) to extract_feats() in [Extract_Feats.py](Extract_Feats.py) to extract VGG16 features for the downloaded video clips and store in <VIDEO_DIR>.
(해당 경로에서 youtube영상의 위치로 잘 들어가는지 확인해주어야한다.)

4. Change paths in lines 13 to 16 in [utils.py](utils.py) to point to directories in your workspace.
(위의 한 영상의 demo를 돌릴 경우 13 to 16 줄 말고도 함수내에서 text 전체 영상이 아닌 한 영상의 id만 주면 된다.)

5. Run [training_vidcap.py](training_vidcap.py) with the number of epochs as a command line argument. eg. python training_vidcap.py 10

6. Pass saved checkpoint files from Step 5 to [test_videocap.py](test_videocap.py) to run trained model on the validation set. (위와 똑같이 python training vidcap.py 14 로 진행하면된다.)  

---



