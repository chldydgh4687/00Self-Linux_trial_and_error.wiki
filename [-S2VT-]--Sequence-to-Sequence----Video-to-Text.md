### Abstract
- 해당 논문은 Video to Text 로 video description 혹은 video-captioning 이라는 기술의 명칭으로 불린다. 데이터셋으로는 과적합을 피하기 위한 다양성을 통하여, 유트브 영상에 대한 (MSVD)데이터셋으로 구성되어있다.   
- 위 논문의 기술 과정은 미리 뽑아져있는 단어와 자막을 text파일로 포맷팅하여, train 데이터 셋의 영상과 학습시킨다.   
- Test는 youtube에서 id를 가져와 text로 포맷팅하여, 프레임 단위로 위에서 학습시킨  VGG16 을 거쳐서 FEATURE를 뽑아내어 (.npy)를 생성한다. 다음으로 RNN 인 LSTM 을 2개의 layer를 통하여 하나의 LSTM은 input으로 .npy 를 받아서 또 다른 LSTM을 거쳐서 해당 프레임에 맞는 단어를 출력시킨다. 
- 더 자세히 풀어보자면, 인코딩 과정에서 LSTM 의 첫 레이어를 통하여 영상의 FRAME의 FEATURE 벡터를 받고, 이를 통하여 3.1 (2) 주어진 함수를 통하여 null<pad>와 hidden representation, 즉 영상 프레임을 사슬처럼 잇는다.(encoding_stage) 인코딩 과정이 끝나면(주어진 프레임이 끝날 경우), <BOS>란 태그가 주어지며, 인코딩에서 했던 사슬을 parameter θ(세타) 식과 (5)에 해당하는 softmax 함수에 의하여, <EOS> 가 토큰을 받을 때까지 벡터에 해당하는 단어를 병합한다. (decoding_stage)      
---  
### S2VT Architecture
![](https://raw.githubusercontent.com/chldydgh4687/LinuxGuide/master/wiki/S2VT/Arch_S2VT.png)
![](https://github.com/chldydgh4687/LinuxGuide/blob/master/wiki/S2VT/S2VT.png?raw=true)
---  

### How to Demo (해당 논문을 시현해보기 위해서 아래 링크를 참조하였다.)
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
### Paper : [https://vsubhashini.github.io/s2vt.html](https://vsubhashini.github.io/s2vt.html)

### Reference : [https://github.com/vijayvee/video-captioning](https://github.com/vijayvee/video-captioning)