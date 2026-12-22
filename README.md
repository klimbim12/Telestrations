# 엉뚱배달

말이 그림이 되고 그림이 다시 말이 되는 온라인 그림 이어달리기 게임이에요. 3명부터 12명까지, 각자 기기의 브라우저로 접속해요.

주소: https://klimbim12.github.io/Telestrations/

- 방장 기기가 게임을 진행하고, 다른 기기는 방장 기기에 직접 연결돼요(WebRTC). 서버나 로그인은 없어요.
- 서로를 찾을 때만 PeerJS의 무료 중계 서버를 써요.
- 그림과 이름은 어디에도 저장되지 않고, 방을 닫으면 사라져요.
- `peerjs.min.js`(PeerJS 1.5.5), `qrcode.js`(qrcode-generator 1.4.4)는 MIT 라이선스예요.
