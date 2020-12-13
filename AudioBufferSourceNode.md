# AudioBufferSourceNode

## 정의와 특징
- AudioBuffer에 저장된 메모리 내 오디오 데이터로 구성된 오디오 소스를 나타내는 AudioScheduledSourceNode.
- start() 호출 후 한 번만 실행될 수 있다. 그래서 동일한 음원을 한 번 더 재생하고 싶다면 새로운 node를 만들어야 한다.
- stop()을 호출해 중지할 수 있다.

## Properties
### AudioBufferSourceNode.buffer
- 실행될 audio asset인 AudioBuffer.

### AudioBufferSourceNode.loop
- AudioBuffer의 끝에 도달했을 때 다시 재생될 것인지를 결정하는 boolean 값.
- 기본 값은 false.

### AudioBufferSourceNode.loopStart
- loop 값이 true일 때 AudioBuffer가 언제 실행될 지를 결정하는 초단위 floating point 값.
- 기본 값은 0.

### AudioBufferSourceNode.loopEnd
- loop 값이 true일 때 AudioBuffer 재생이 중지되고 loopStart에 표시된 시간으로 다시 루프되는 시간을 나타내는 floating point 값.
- 기본 값은 0.

<br>

# AudioScheduledSourceNode
- AudioBufferSourceNode의 부모.
- 여러 audio source node interface들을 특정 시간에 start, stop 할 수 있도록 해준다.

## Methods
### start()
- parameter로 when, offset, duration이 있다. 모두 선택적인 값이다.
- when: 초단위 시간으로 얼마나 기다렸다가 시작할 것인지를 의미한다. 0이면 바로 시작하며, 얼마 후에 시작하도록 정하고 싶다면 AudioContext.currentTime + 원하는 시간 초 를 해주어야 한다.
- offset: 초단위 시간으로 audio buffer의 어디에서 시작할 것인지를 의미한다.
- duration: 초단위 시간으로 얼마 동안 재생될 것인지를 의미한다.

### end()
- parameter로 when이 있다. 선택적인 값이다.
- when: 초단위 시간으로 얼마나 기다렸다가 멈출 것인지를 의미한다.