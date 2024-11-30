> https://millo-l.github.io/WebRTC-%EA%B5%AC%ED%98%84%ED%95%98%EA%B8%B0-1-N-SFU/#2-1-sfu-servernodejs  
> 해당 블로그 글을 참고했습니다.

![image](https://github.com/user-attachments/assets/4c268b43-0473-4c51-a691-8bc19ee6a160)

## 데모 주소

- producer → https://gomz.kr:8080/producer.html
- consumer → https://gomz.kr:8080/consumer.html 

- 실험 결과 ncloud c2-g3 2코어에서 10명이 최대로 보임(load 100%)
- 그이상 들어갈 순 있는데 느려짐
- 5명일때

![image (1)](https://github.com/user-attachments/assets/e52716d5-0b7f-4d36-86fd-8f98f064e10b)
    
## 데모 코드

- producer.html → 녹화자 브라우저
- consumer.html → 시청자 브라우저
- server.js → SFU 서버
- `server.js`
    
    ```jsx
    const express = require('express');
    const http = require('http');
    const { Server } = require('socket.io');
    const wrtc = require('@roamhq/wrtc');
    
    const config = {
      iceServers: [{ urls: "stun:stun.l.google.com:19302" }]
    };
    
    const app = express();
    const server = http.createServer(app);
    const io = new Server(server, { cors: { origin: '*' } });
    let producerConnection;
    let consumerConnection;
    let mediaStream;
    
    app.use(express.static('./'));
    
    server.listen(8080, () => console.log('Server is running on http://localhost:8080'));
    
    io.on('connection', (socket) => {
      // producer
      socket.on('producerOffer', async (offer) => {
        console.log('Producer Join');
        producerConnection = new wrtc.RTCPeerConnection(config);
        producerConnection.onicecandidate = (event) => {
          if (event.candidate) socket.emit('producerCandidate', event.candidate);
        }
        producerConnection.ontrack = (e) => {
          mediaStream = e.streams[0];
        }
        await producerConnection.setRemoteDescription(new wrtc.RTCSessionDescription(offer));
        const answer = await producerConnection.createAnswer();
        await producerConnection.setLocalDescription(answer);
        socket.emit('producerAnswer', answer);
      });
      socket.on('producerCandidate', (candidate) => {
        producerConnection.addIceCandidate(new wrtc.RTCIceCandidate(candidate));
      });
    
      // consumer
      socket.on('consumerJoin', async () => {
        console.log('Consumer Join');
        consumerConnection = new wrtc.RTCPeerConnection(config);
        consumerConnection.onicecandidate = (event) => {
          if (event.candidate) socket.emit('consumerCandidate', event.candidate);
        }
        mediaStream.getTracks().forEach((track) => consumerConnection.addTrack(track, mediaStream));
        const offer = await consumerConnection.createOffer();
        await consumerConnection.setLocalDescription(offer);
        socket.emit('consumerOffer', offer);
      });
      socket.on('consumerAnswer', (answer) => {
        consumerConnection.setRemoteDescription(new wrtc.RTCSessionDescription(answer));
      });
      socket.on('consumerCandidate', (candidate) => {
        consumerConnection.addIceCandidate(new wrtc.RTCIceCandidate(candidate));
      });
    });
    ```
    
- `producer.html`
    
    ```html
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <script src="https://cdn.socket.io/4.8.1/socket.io.min.js" integrity="sha384-mkQ3/7FUtcGyoppY6bz/PORYoGqOl7/aSUMn2ymDOJcapfS6PHqxhRTMh1RR0Q6+" crossorigin="anonymous"></script>
      <title>Document</title>
    </head>
    <body>
      <video controls autoplay></video>
      <script>
        const config = {
    		  iceServers: [{ urls: "stun:stun.l.google.com:19302" }]
    		};
      
        const video = document.querySelector('video');
        const socket = io();
        let producerConnection;
    
        init();
    
        async function init() {
          const localStream = await navigator.mediaDevices.getUserMedia({ video: true, audio: false });
          video.srcObject = localStream;
          
          producerConnection = new RTCPeerConnection(config);
          producerConnection.onicecandidate = (event) => {
            if (event.candidate) socket.emit('producerCandidate', event.candidate);
          }
          localStream.getTracks().forEach((track) => producerConnection.addTrack(track, localStream));
          const offer = await producerConnection.createOffer();
          await producerConnection.setLocalDescription(offer);
          socket.emit('producerOffer', offer);
        }
        
        socket.on('producerAnswer', (answer) => {
          producerConnection.setRemoteDescription(new RTCSessionDescription(answer));
        });
    
        socket.on('producerCandidate', (candidate) => {
          producerConnection.addIceCandidate(new RTCIceCandidate(candidate));
        })
      </script>
    </body>
    </html>
    ```
    
- `consumer.html`
    
    ```html
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <script src="https://cdn.socket.io/4.8.1/socket.io.min.js" integrity="sha384-mkQ3/7FUtcGyoppY6bz/PORYoGqOl7/aSUMn2ymDOJcapfS6PHqxhRTMh1RR0Q6+" crossorigin="anonymous"></script>
      <title>Document</title>
    </head>
    <body>
      <video controls muted></video>
      <script>
        const config = {
    		  iceServers: [{ urls: "stun:stun.l.google.com:19302" }]
    		};
      
        const video = document.querySelector('video');
        const socket = io();
        let consumerConnection;
    
        init();
    
        async function init() {
          socket.emit('consumerJoin');
        }
    
        socket.on('consumerOffer', async (offer) => {
          consumerConnection = new RTCPeerConnection(config);
          consumerConnection.onicecandidate = (event) => {
            if (event.candidate) socket.emit('consumerCandidate', event.candidate);
          }
          consumerConnection.ontrack = (event) => {
            video.srcObject = event.streams[0];
            video.play();
          }
          await consumerConnection.setRemoteDescription(new RTCSessionDescription(offer));
          const answer = await consumerConnection.createAnswer();
          await consumerConnection.setLocalDescription(answer);
          socket.emit('consumerAnswer', answer);
        });
        
        socket.on('consumerCandidate', async (candidate) => {
          consumerConnection.addIceCandidate(new RTCIceCandidate(candidate));
        })
      </script>
    </body>
    </html>
    ```
    

## SFU 흐름도 다이어그램

![image (2)](https://github.com/user-attachments/assets/3621debc-e5df-478c-9f4c-d4583d2e019a)

## `negotiationneeded` 문제

- 처음에는 consumer 에서 offer를 만들고 SFU 서버에서 answer를 만들게 하고 싶었다.
- 그러나 offer를 만든 후 addTrack()을 할 수 없어서 stream을 가지고 있는 SFU 서버에서 offer를 만들어야 했다.
- 그래서 consumerJoin 이벤트를 서버로 보내고 그때 서버가 offer를 전송하는 방식으로 구현했다.
- `negotiationneeded` 이벤트가 필요할 것 같다…
- 더불어서 perfect negotiation 방식도 해보고 싶다?
    - https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Perfect_negotiation
    - https://blog.mozilla.org/webrtc/perfect-negotiation-in-webrtc/

### 순서 정리

1. A 클라이언트가 SFU 서버로 RTCPeerConnection을 맺고 Offer를 보낸다.(A → SFU)
2. SFU는 A와 연결을 설정하고 Answer를 보낸다.(SFU → A)
3. B 클라이언트가 SFU 서버로 RTCPeerConnection을 맺고 Offer를 보낸다.(B → SFU)
4. SFU는 B와 연결을 설정하고 A에게 새로운 Offer를 생성하여 재협상을 요청한다.(SFU → A)
5. A가 Answer를 보낸다. 재협상을 완료한다.(A → SFU)
6. SFU는 B에게 A의 미디어 트랙을 추가하여 재협상을 요청한다.(SFU → B)
7. B는 Answer를 보낸다. 재협상을 완료한다.(B → SFU)
8. C 클라이언트가 SFU 서버로 RTCPeerConnection을 맺고 Offer를 보낸다.(C → SFU)
9. SFU는 C와 연결을 설정하고, A와 B에게 새로운 Offer를 생성하여 각각 재협상을 요청한다.(SFU → A, B)
10. A와 B는 Answer를 보낸다. 재협상을 완료한다.(A, B → SFU)
11. SFU는 C에게 A와 B의 미디어 트랙을 추가한 후 재협상을 요청한다.(SFU → C)
12. C는 Answer를 보낸다.  재협상을 완료한다.(C → SFU)

- 첫 번째 사람 : offer, answer
- 그 다음 사람 : offer, 재협상, answer / 기존 참가자에게 : 재협상, answer

N:N

https://excalidraw.com/#room=8862178d261d072f6c25,FRvHCZp-ADcDL6ZceRQyMA

- SFU 클라이언트 : producer, consumer 합치기
- SFU 서버 : 재협상 과정 추가

https://developer.mozilla.org/ko/docs/Web/API/RTCPeerConnection/addTrack

### 재협상 적용한 SFU

- `server.js`
    
    ```tsx
    const express = require("express");
    const http = require("http");
    const { Server } = require("socket.io");
    const wrtc = require("@roamhq/wrtc");
    
    const config = {
      iceServers: [{ urls: "stun:stun.l.google.com:19302" }],
    };
    
    const app = express();
    const server = http.createServer(app);
    const io = new Server(server, { cors: { origin: "*" } });
    let peerConnections = {};
    let mediaStreams = {};
    let socketList = {};
    
    app.use(express.static("./"));
    
    server.listen(8080, () =>
      console.log("Server is running on http://localhost:8080")
    );
    
    async function sendAnswer(peerConnection, socket, offer) {
      await peerConnection.setRemoteDescription(
        new wrtc.RTCSessionDescription(offer)
      );
    
      const answer = await peerConnection.createAnswer();
      await peerConnection.setLocalDescription(answer);
      socket.emit("answer", answer);
    }
    
    async function sendOffer() {
      // addtrack 트랙 추가
      for (const [socketId1, pc] of Object.entries(peerConnections)) {
        // 기존 videoTrack이 존재한다면 해당 videoTrack은 안 넣어도 됨
        const existingTracks = pc.getSenders().map((sender) => sender.track);
    
        // 기존의 각 peerConnection마다 videoTrack을 추가하여 재협상하는 로직
        for (const [socketId2, mediaStream] of Object.entries(mediaStreams)) {
          if (socketId1 == socketId2) continue;
    
          const videoTrack = mediaStream.getTracks()[0];
          if (existingTracks.includes(videoTrack)) continue;
          await pc.addTrack(videoTrack, mediaStream);
        }
    
        const socket = socketList[socketId1];
        const offer = await pc.createOffer();
        await pc.setLocalDescription(offer);
        socket.emit("offer", offer);
      }
    }
    
    io.on("connection", (socket) => {
      socket.on("offer", async ({ offer }) => {
        console.log("Server에 offer 이벤트 들어옴");
        const peerConnection = new wrtc.RTCPeerConnection(config);
        socketList[socket.id] = socket;
        peerConnections[socket.id] = peerConnection;
    
        peerConnection.onicecandidate = (event) => {
          if (event.candidate) socket.emit("iceCandidate", event.candidate);
        };
    
        peerConnection.ontrack = (e) => {
          mediaStreams[socket.id] = e.streams[0];
          console.log(e.streams[0].getVideoTracks());
    
          if (Object.keys(peerConnections).length > 1) sendOffer();
        };
    
        sendAnswer(peerConnection, socket, offer);
      });
    
      socket.on("answer", async (answer) => {
        console.log("Server에 answer 이벤트 들어옴");
        const peerConnection = peerConnections[socket.id];
        await peerConnection.setRemoteDescription(
          new wrtc.RTCSessionDescription(answer)
        );
      });
    
      socket.on("iceCandidate", (candidate) => {
        peerConnections[socket.id].addIceCandidate(
          new wrtc.RTCIceCandidate(candidate)
        );
      });
    
      socket.on("disconnect", () => {
        console.log("disconnected!");
        // 1. peerConnection 닫고 삭제
        const socketId = socket.id;
        if (peerConnections[socketId]) {
          peerConnections[socketId].close();
          delete peerConnections[socketId];
        }
        // 2. mediaStream 삭제
        const mediaStreamId = mediaStreams[socketId].id;
        if (mediaStreams[socketId]) {
          delete mediaStreams[socketId];
        }
        // 3. socketId 삭제
        if (socketList[socketId]) {
          delete socketList[socketId];
        }
        io.emit("removeStream", { mediaStreamId });
    
        sendOffer();
      });
    });
    
    ```
    
- `gomz.html`
    
    ```html
    <!DOCTYPE html>
    <html lang="en">
      <head>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <script
          src="https://cdn.socket.io/4.8.1/socket.io.min.js"
          integrity="sha384-mkQ3/7FUtcGyoppY6bz/PORYoGqOl7/aSUMn2ymDOJcapfS6PHqxhRTMh1RR0Q6+"
          crossorigin="anonymous"
        ></script>
        <title>Document</title>
      </head>
      <body>
        <video id="video" controls autoplay></video>
        <script>
          const videoMap = {};
          const config = {
            iceServers: [{ urls: "stun:stun.l.google.com:19302" }],
          };
    
          const video = document.getElementById("video");
          const socket = io();
          let peerConnection;
    
          init();
    
          function isVideoPlaying(video) {
            return !video.paused && !video.ended && video.readyState > 2;
          }
    
          async function init() {
            const localStream = await navigator.mediaDevices.getUserMedia({
              video: true,
              audio: false,
            });
            video.srcObject = localStream;
    
            peerConnection = new RTCPeerConnection(config);
            peerConnection.onicecandidate = (event) => {
              if (event.candidate) socket.emit("iceCandidate", event.candidate);
            };
            const track = await localStream.getTracks()[0];
            localStream
              .getTracks()
              .forEach((track) => peerConnection.addTrack(track, localStream));
            const offer = await peerConnection.createOffer();
            await peerConnection.setLocalDescription(offer);
            socket.emit("offer", { offer });
          }
    
          socket.on("offer", async (offer) => {
            // 재협상 offer 받았을 때!
            peerConnection.setRemoteDescription(new RTCSessionDescription(offer));
    
            peerConnection.ontrack = (event) => {
              const newVideo = document.createElement("video");
              newVideo.autoplay = true;
              newVideo.controls = true;
              newVideo.style.width = "320px";
              newVideo.style.height = "240px";
              newVideo.style.margin = "10px";
    
              document.body.appendChild(newVideo);
    
              newVideo.srcObject = event.streams[0];
              videoMap[event.streams[0].id] = newVideo;
              console.log(event.streams[0].id);
    
              // 트랙이 종료될 때 비디오 태그 제거
              event.track.onended = () => {
                console.log("Track ended, removing video element");
                newVideo.srcObject = null;
                document.body.removeChild(newVideo); // DOM에서 비디오 태그 제거
              };
            };
    
            const answer = await peerConnection.createAnswer();
            await peerConnection.setLocalDescription(answer);
            socket.emit("answer", answer);
          });
    
          socket.on("answer", (answer) => {
            peerConnection.setRemoteDescription(new RTCSessionDescription(answer));
          });
    
          socket.on("iceCandidate", (candidate) => {
            peerConnection.addIceCandidate(new RTCIceCandidate(candidate));
          });
    
          // 클라이언트 제거 처리
          socket.on("removeStream", ({ mediaStreamId }) => {
            const nowVideo = videoMap[mediaStreamId];
            console.log(mediaStreamId);
            nowVideo.srcObject = null;
            nowVideo.pause();
            document.body.removeChild(nowVideo);
            delete videoMap[mediaStreamId];
          });
        </script>
      </body>
    </html>
    
    ```
    

- test
    
    gateway
    
    ```tsx
    import {
      ConnectedSocket,
      MessageBody,
      OnGatewayDisconnect,
      SubscribeMessage,
      WebSocketGateway,
      WebSocketServer,
    } from '@nestjs/websockets';
    import { Server, Socket } from 'socket.io';
    import { Inject } from '@nestjs/common';
    import { WINSTON_MODULE_PROVIDER } from 'nest-winston';
    import { Logger } from 'winston';
    import { JoinRoomDto } from '../signaling-server/signaling-server.dto';
    import { SfuServerService } from './sfu-server.service';
    // 
    // 아 이거 dev 브랜치에서 .... 커밋은 아직 안 했어요. 아 됩니다!! 저 근데 잠시만요
    // 
    @WebSocketGateway({ cors: { origin: '*' }, namespace: '/sfu' })
    export class SfuServerGateway implements OnGatewayDisconnect {
      constructor(
        @Inject(WINSTON_MODULE_PROVIDER)
        private readonly logger: Logger,
        private readonly sfuServerService: SfuServerService,
      ) {}
      @WebSocketServer()
      server: Server;
    
      async handleDisconnect(client: Socket) {
        const socketId = client.id;
        const { socketIdList, mediaStreamId } = await this.sfuServerService.exitRoom(socketId);
        this.logger.info(`${socketId}이 SFU 방에서 나갔습니다.`);
        this.server.to(socketIdList).emit('removeStream', { mediaStreamId });
      }
    
      @SubscribeMessage('joinRoom')
      async handleJoinRoom(@ConnectedSocket() client: Socket, @MessageBody() joinRoomDto: JoinRoomDto) {
        const { roomId } = joinRoomDto;
        const socketId = client.id;
        const { users } = await this.sfuServerService.enterRoom(socketId, roomId);
    
        this.logger.info(`${socketId} 접속, ${JSON.stringify(users)}`);
      }
    }
    
    ```
    
    service
    
    ```tsx
    import { Inject, Injectable } from '@nestjs/common';
    import { ChattingService } from 'src/chatting/chatting.service';
    import { StudyRoomsService } from 'src/study-room/study-room.service';
    import wrtc from '@roamhq/wrtc';
    
    @Injectable()
    export class SfuServerService {
      constructor(
        private readonly studyRoomsService: StudyRoomsService,
        private readonly chattingService: ChattingService,
      ) {}
    
      rooms = new Map<number, { timer?: NodeJS.Timeout }>();
      peerConnections = {};
      mediaStreams = {};
      config = {
        iceServers: [{ urls: 'stun:stun.l.google.com:19302' }],
      };
    
      async enterRoom(socketId: string, roomId: string) {
        // 0. 방의 타이머를 설정한다.
        const room = this.getOrCreateRoom(roomId);
        this.resetRoomTimer(room);
    
        // 1. 방에 있는 기존 참가자들 정보를 가져온다.
        const users = await this.getFilteredRoomUsers(roomId, socketId);
    
        // 2. 방에 신규 참가자 정보를 넣는다.
        await this.studyRoomsService.addUserToRoom(roomId, socketId);
        return { users };
      }
    
      async exitRoom(socketId: string) {
        // 0. 방이 있는지 유효성 검사
        const roomId = await this.studyRoomsService.findUserRoom(socketId);
        if (!(await this.isValidRoomId(roomId))) return;
    
        // 1. 클라이언트 삭제
        await this.removeUserFromRoom(roomId, socketId);
    
        // 2. PeerConnection 삭제
        this.removePeerConnection(socketId);
    
        // 3. MediaStream 삭제
        const mediaStreamId = this.removeMediaStream(socketId);
    
        // 4. 방 타이머 설정
        const socketIdList = await this.handleRoomTimer(roomId);
    
        return { socketIdList, mediaStreamId };
      }
    
      private createPeerConnection(socketId: string) {
        const peerConnection = new wrtc.RTCPeerConnection(this.config);
        this.peerConnections[socketId] = peerConnection;
      }
    
      private getOrCreateRoom(roomId: string) {
        const parsedRoomId = parseInt(roomId, 10);
        if (!this.rooms.has(parsedRoomId)) {
          this.rooms.set(parsedRoomId, { timer: null });
        }
        return this.rooms.get(parsedRoomId);
      }
    
      private resetRoomTimer(room: { timer?: NodeJS.Timeout }) {
        if (room.timer) {
          clearTimeout(room.timer);
          room.timer = undefined;
        }
      }
    
      private async removeUserFromRoom(roomId: string, socketId: string) {
        await this.studyRoomsService.removeUserFromRoom(roomId, socketId);
      }
    
      private removePeerConnection(socketId: string) {
        if (this.peerConnections[socketId]) {
          this.peerConnections[socketId].close();
          delete this.peerConnections[socketId];
        }
      }
    
      private removeMediaStream(socketId: string): string {
        const mediaStreamId = this.mediaStreams[socketId]?.id;
        if (this.mediaStreams[socketId]) {
          delete this.mediaStreams[socketId];
        }
        return mediaStreamId;
      }
    
      private async handleRoomTimer(roomId: string): Promise<string[]> {
        const users = await this.studyRoomsService.getRoomUsers(roomId);
        const room = this.rooms.get(parseInt(roomId, 10));
    
        if (!users.length && room) {
          room.timer = setTimeout(
            () => {
              this.rooms.delete(parseInt(roomId, 10));
              this.studyRoomsService.deleteRoom(roomId);
            },
            5 * 60 * 1000,
          );
        }
    
        return users.map((user) => user.socketId);
      }
    
      private async getFilteredRoomUsers(roomId: string, socketId: string) {
        const users = await this.studyRoomsService.getRoomUsers(roomId);
        return users.filter((user) => user.socketId !== socketId);
      }
    
      private async isValidRoomId(roomId: string) {
        if (!roomId) return false;
        return true;
      }
    }
    
    ```
    
    ```tsx
    import { Module } from '@nestjs/common';
    import { SfuServerGateway } from './sfu-server.gateway';
    import { SfuServerService } from './sfu-server.service';
    import { ChattingService } from 'src/chatting/chatting.service';
    import { StudyRoomModule } from 'src/study-room/study-room.module';
    
    @Module({
      imports: [StudyRoomModule],
      providers: [SfuServerGateway, SfuServerService, ChattingService],
    })
    export class SfuServerModule {}
    
    ```
    
    ```
    feat: 
    
    Co-authored-by: ert1015 <solyrion@users.noreply.github.com>
    Co-authored-by: Junsang Yu <stupidJoon@users.noreply.github.com>
    ```