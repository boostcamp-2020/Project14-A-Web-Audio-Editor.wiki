# AudioBuffer
## 정의와 특징
- 메모리에 상주하는 작은 audio asset.
- AudioContext.decodeAudioData() 에 의해 만들어지거나 AudioContext.createBurrer()로 만들어진다.
- AudioBufferSourceNode.buffer = AudioBuffer 로 넣어서 재생될 수 있다.

## properties
### sampleRate
- 초당 sample 수.

### length
- 버퍼에 저장된 PCM데이터의 길이(샘플 프레임)을 나타내는 정수.
- sample의 개수.

### duration
- 버퍼에 저장된 PCM 데이터의 기간(초)을 나타내는 double.

### numberOfChannels
- 버퍼에 저장된 PCM 데이터가 설명하는 개별 오디오 채널 수를 나타내는 정수.

## Methods
### gethannelData()
- 매개 변수로 정의 된 채널과 관련된 PCM 데이터를 포함하는 Float32Array를 반환한다.