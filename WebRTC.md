# WebRTC
Web Real-Time Communication
: 웹 애플리케이션과 사이트가 중간자 없이 브라우저 간에 오디오나 영상 미디어를 포착하고 마음대로 스트림하며, 임의의 데이터를 교환할 수 있는 기술. WebRTC를 구성하는 표준들은 플러그인이나 제 3자 소프트웨어 설지 없이 데이터 공유와 화상 회의를 가능하게 한다. 

## WebRTC의 API
- MediaStream : Chrome, Opera, Firefox에서 가능.
- RTCPeerConnection : Chrome(데스트탑과 Android), Opera(데스크탑과 최신 안드로이드 beta)와 Firefox에서 구현됨.
- RTCDataChannel : Chrome 25버전, Opera 18버전, Firefox 22버전 이상에서 지원

## WebRTC 어플리케이션 시작하기
- 스트리밍 오디오, 비디오 또는 데이터 가져오기
- IP주소, 포트등의 네트워크 정보와, (peers)로 알려진 다른 WebRTC 클라이언트들 교환하기
- 애러들의 보고, 세션들의 초기화와 종료를 위한 신호 통신을 관리하기
- 해상도와 코덱들 같은 미디어와 클라이언트의 capability에 대한 정보 교환하기
- 스트리밍 오디오, 비디오 또는 데이터를 주고 받음

## 스트리밍 데이터를 얻고 통신하는데 제공하는 API
- MideaStream: 사용자의 카메라와 마이크 같은 곳의 데이터 스트림에 접근한다.
- RTCPeerConnection: 암호화 및 대역폭 관리를 하는 기능을 가지며, 오디오 또는 비디오를 연결한다.
- RTCDataChannel: 일반적인 데이터 P2P통신

## Signaling: session control, network and media information
WebRTC (피어들로 불리우는) 브라우저들 사이에 스트리밍 데이터를 주고 받기 위해 `RTCPeerConnection`를 사용한다. 통신을 조율하고 조장할 메시지를 주고 받기 위해 `Signaling`으로 알려진 과정이 필요하다. 

Signaling은 3가지 종류의 정보를 교환한다.
- Session control messages: 통신의 초기화, 종료, 애러 리포트 위해
- Network configuration: 외부와 내 컴퓨터의 IP주소와 어떻게 [Port](https://ko.wikipedia.org/wiki/%ED%8F%AC%ED%8A%B8_(%EC%BB%B4%ED%93%A8%ED%84%B0_%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%82%B9))되는지
- Media capabilities: 내 브라우저와 상대브라우저가 사용 가능한 **코덱**들과 **해상도**들은 어떻게 되는지

위에서 명시된 signaling을 통한 정보 교환이 p2p streaming이 시작되기 전에 반드시 성공적으로 완료되어야 한다. 

![](https://www.html5rocks.com/ko/tutorials/webrtc/basics/jsep.png) 
signaling 과정이 성공적으로 마치면 data는 peer와 peer끼리 또는 송신자와 수신자가 직접 주고 받게 된다. 

## RTCPeerConnection
Peer들 간의 데이터를 안정적이고 효율적으로 통신하게 처리하는 WebRTC의 컴포넌트를 말한다.
![image](https://user-images.githubusercontent.com/47661695/98081392-57c1c880-1eba-11eb-8777-3a9128ed7ac0.png)

## RTCPeerConnection without servers
RTCPeerConnection 간의 중간 signaling 과정을 사용하지 않고 직접 페이지에서 데이터와 메시지를 주고 받은 예제

pc1 : local 피어(Caller), pc2 : remote 피어(Callee)

### Caller
1. RTCPeerConnection을 새로 생성하고 getUserMedia()로부터 스트림을 얻는다.
```
pc1 = new webkitRTCPeerConnection(servers);
pc1.addStream(localstream);
```
2. offer를 생성하고 pc1의 description을 설정한다. pc2의 것을 remote description을 설정한다. Caller와 Callee가 같은 페이지에 있기 때문에 signaling없이 직접 코드로 연결한다.
```
pc1.createOffer(gotDescription1);

function getDescription1(desc){
   pc1.setLocalDescription(desc);
   trace("Offer from pc1 \n" + desc.sdp);
   pc2.setRemoteDescription(desc);
   pc2.createAnswer(gotDescription2);
}
```

### Callee
1. pc2를 생성하고, pc1에 스트림이 추가되면 그것을 video 요소에 표시한다.
```
pc2 = new webkitRTCPeerConnection(servers);
pc2.onaddstream = getRemoteStream;

function getRemoteStream(e){
   vid2.src = URL.createObjectURL(e.stream);
}
```

## RTCPeerConnection with servers
WebRTC의 4가지 종류의 서버측 기능
- 사용자 탐색과 통신  
- Signaling 
- NAT/firewall 탐색 
- P2P 실패시의 중계서버들

## RTCDataChannel
WebRTC는 실시간으로 다른 형태의 데이터 통신도 지원한다. (이 부분은 어떤 부분에서 사용되는지 살펴보기만 하고 가볍게 넘어가겠다!)
**사용 예시**
- 게임
- 원격 데스크탑 어플리케이션
- 실시간 문자 채팅
- 파일 전송
- 분산 네트워크

## Security
예
- 암호화 되지 않은 미디어나 데이터는 브라우저간 사이 또는 브라우저와 서버 사이에서 도난당할 수 있다.
- 어떤 어플리케이션은 상대방이 모르는 사이에 비디오 또는 오디오가 녹화되거나 공유될 수 있다. 
- 바이러스가 있는 플러그인이나 어플리케이션이 숨어 설치될 수 있다. 

해결 방법
- WebRTC는 DTLS와 SRTP등의 보안 프로토콜을 사용하여 구현되었다.
- 암호화는 Signaling 매커니즘을 포함한 모든 WebRTC Components의 필수 조건이다.
- 카메라와 마이크에 접근은 반드시 허가를 통해서 할 수 있다.

이후에는 프로젝트 진행에 필요한 WebRTC with Android를 정리하겠습니다.

출처
[MDN web docs](https://developer.mozilla.org/ko/docs/Web/API/WebRTC_API), [Getting Started with WebRTC](https://www.html5rocks.com/ko/tutorials/webrtc/basics/)