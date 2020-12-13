## Store 구조 설계
![fe (1)](https://user-images.githubusercontent.com/32856129/96208821-4c5d3a80-0fa9-11eb-948d-529523c417e2.jpeg)


## Store 데이터 설계

```typescript=
   state {
       zoomState = {
           배율 = 100(7500), 125(9375), 150(11250), 175(13125), 200(15000); // 1분당
           최소길이 = [300, 240, 200, 171.5, 150]
           최소단위 = [0.008, 0.0064, 0.0053, 0.0046, 0.004], 
       },
       
       - 100%(모든 파형), 125%, 150%, 175%, 200%
       
       sourceList = [
           Source{
               id: number
               channelData:[....],          
               parsedChannelData: [....],    80만개 => 20만개 => => 음원파일의 샘플링수, 44100(최대, 최소 뽑아내기)
               fileName: string;
               fileSize: number;
               samplerate: number;
               length: number;
               duration: number;
               numberOfChannels: number;
               channelData: Float32Array;
               parsedChannelData: number[];
               buffer: AudioBuffer;  
           },
       ],
       
       audioTrackList = [
         AudioTrack: [
                 Section(Canvas){
                   id: number;
                   trackId: number;
                   sourceId: nubmer; 
                   channelStartTime: number;
                   channelEndTime: number;
                   trackStartTime(Track안에서의 시작시간): number;
                   length(Section의 길이 (end - start)): number; 
                   effectList:[
                       effect:{
                           ....
                       }
                       ...
                   ]
               }
               ...
             ],
         ...
       ],
       
           
   }
``` 