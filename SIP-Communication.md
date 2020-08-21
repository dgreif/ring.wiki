If you are interested in establishing a SIP based live stream from Ring, then hopefully this page will help you get started.  Here I will do my best to document the known setup and quirks of a SIP call between a client and the Ring servers.

# Fetching a Ding
Ring uses the concept of a `ding` for all the info needed to set up a SIP call.  A `ding` is automatically created when a camera starts recording for motion or doorbell press events, as well as on-demand live streams.  Assuming you have already figured out how to get valid headers for your request, you can must first request a live view be initiated by calling:

`https://api.ring.com/clients_api/doorbots/12345/live_view`

In this example, 12345 would be the `id` of the camera.  This endpoint should return a `ding`, which looks like this:

```json
{
  "id": 6832268227502460000,
  "id_str": "6832268227502460248",
  "state": "ringing",
  "protocol": "sip",
  "doorbot_id": 8580184,
  "doorbot_description": "Front Door",
  "device_kind": "lpd_v2",
  "motion": false,
  "snapshot_url": "",
  "kind": "on_demand",
  "sip_server_ip": "34.223.31.77",
  "sip_server_port": 15063,
  "sip_server_tls": true,
  "sip_session_id": "5tk8no6085r2o-206709t1q3rabq-1s03",
  "sip_from": "sip:e04f43a2ed59@ring.com",
  "sip_to": "sip:5tk8no6085r2o-206709t1q3rabq-1s03@34.223.31.77:15064;transport=tls",
  "audio_jitter_buffer_ms": 300,
  "video_jitter_buffer_ms": 300,
  "now": 1590761409.550994,
  "optimization_level": 1,
  "sip_ding_id": 6832268227502460000,
  "responseTimestamp": 1590761409000
}
```

If the `live_view` endpoint does not return a `ding`, then you can poll the following endpoint to wait for the live view to start:

`https://api.ring.com/clients_api/dings/active`

# SIP Initiation

## INVITE (From Client)
Now that you have a fresh `ding`, you are ready to send an `INVITE` to the server.  The following is an example `INVITE` from the Ring Android app:

```
INVITE sip:5tk8no6085r2o-206709t1q3rabq-1s03@34.223.31.77:15064;transport=tls SIP/2.0
Via: SIP/2.0/TLS 10.0.8.1:58625;branch=z9hG4bK.SuDdiv3XN;rport
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>
CSeq: 20 INVITE
Call-ID: ooCSwGwQW5
Max-Forwards: 70
Supported: replaces, outbound
Allow: INVITE, ACK, CANCEL, OPTIONS, BYE, REFER, NOTIFY, MESSAGE, SUBSCRIBE, INFO, UPDATE
Content-Type: application/sdp
Content-Length: 1467
Contact: <sip:106641786@10.0.8.1:58625;transport=tls>;+sip.instance="<urn:uuid:94c01fa2-199a-4cd3-b6de-0db87722053a>"
X-Ding: 6832268227502460248
X-Authorization:
User-Agent: Android/3.23.0 (belle-sip/1.6.3)

v=0
o=106641786 3292 1205 IN IP4 10.0.8.1
s=Talk
c=IN IP4 10.0.8.1
b=AS:380
t=0 0
a=rtcp-xr:rcvr-rtt=all:10000 stat-summary=loss,dup,jitt,TTL voip-metrics
m=audio 7076 RTP/SAVP 96 97 98 0 8 18 101 99 100
a=rtpmap:96 opus/48000/2
a=fmtp:96 useinbandfec=1
a=rtpmap:97 speex/16000
a=fmtp:97 vbr=on
a=rtpmap:98 speex/8000
a=fmtp:98 vbr=on
a=fmtp:18 annexb=yes
a=rtpmap:101 telephone-event/48000
a=rtpmap:99 telephone-event/16000
a=rtpmap:100 telephone-event/8000
a=crypto:1 AES_CM_128_HMAC_SHA1_80 inline:Qs29EVkRx08zHO53ogy0948kUShMptTaAsln2h0k
a=crypto:2 AES_CM_128_HMAC_SHA1_32 inline:nzQhcdgPcri+aUU1pvOuYjKkWCnLZ9Fxz2lBP+hr
a=crypto:3 AES_256_CM_HMAC_SHA1_80 inline:Bb3Ry7kSWawqHmasbz6ZVmhgxNCBiQ540pAgc3PSRFLGfzz6Et+7YA2DcBELgw==
a=crypto:4 AES_256_CM_HMAC_SHA1_32 inline:Cq8Sa3iWZMxEa7FXh/hyx1sQiTBTrcftUPeRSN9K7Wt/9+mL9sNfSQG6AX9bsw==
a=rtcp-fb:* trr-int 5
a=rtcp-fb:* ccm tmmbr
m=video 9078 RTP/SAVP 96
a=rtpmap:96 H264/90000
a=fmtp:96 profile-level-id=42801F
a=crypto:1 AES_CM_128_HMAC_SHA1_80 inline:37nslj/+WrrrsK6MDOuO06Y/lgyVZ6VUP9pGFKz3
a=crypto:2 AES_CM_128_HMAC_SHA1_32 inline:7JFNdT5152brc/Aeo52/HB5W8B765bGKOSIa9dxn
a=crypto:3 AES_256_CM_HMAC_SHA1_80 inline:ppcsL+PLl737EKcFuV6yWGSqib5OdV+RZcKeXUDZe+1AwSg/KDgRtHB7Twmc5Q==
a=crypto:4 AES_256_CM_HMAC_SHA1_32 inline:qbXFiYYgmkNpeXBnByjR+zzthJZlh7As/xO0RA6phXtDwDUJfO347Rw9OzB+Kg==
a=rtcp-fb:* trr-int 5
a=rtcp-fb:* ccm tmmbr
a=rtcp-fb:96 nack pli
a=rtcp-fb:96 ccm fir
```

There are a number of things to note in the `INVITE`

* The `sip_to` field from the `ding` is used to determine where to open a TLS connection to send the invite.  It is also used in the first line of the `INVITE` message.
* The `sip_from` field is used in the `FROM` header
* The `id_str` field is used in the `X-Ding` header, though this header _can_ be omitted without issues
* The  `User-Agent` header is compared with a known set of user agents on the Ring server.  If you use a different `User-Agent`, you will likely get a `480` response and your live stream will fail.
* Another reason that you can receive a `480` response is if you try to use a ding multiple times, or more than 10-15 seconds after it was created.  Always fetch a new ding before attempting a call, unless you get it from a motion/doorbell press
* Ring uses `a=rtcp-fb` by default, but they do support `a=rtcp-mux`.  If you use `a=rtcp-mux`, then the server will send/receive RTP and RTCP on the same port instead of separate ports.
* The `a=crypto` lines give the server options for how to encrypt RTP/RTCP packets.  If present, the server will always choose the `AES_CM_128_HMAC_SHA1_80` option.  If you omit all `a=crypto` lines, Ring will send the RTP/RTCP without any encryption.
* You may notice that the internal ip address `10.0.8.1` is given to the server for the client ip.  This means the server does not actually have a valid address to which it can send RTP.  From what I can tell, the Ring app uses an approach called RTP Latching (See https://tools.ietf.org/html/rfc7362) to inform the server where it should send packets.  RTP Latching is a bit challenging because you have to send valid RTP from the client to the server using the ports on which you want to receive RTP.  While the audio latching allows unencrypted RTP, video latching requires that you send encrypted SRTP if you are using SRTP for the stream from the server.  I have heard (but cannot confirm) that ICE is another way to get through NAT, but that approach is not be covered here.

### Response to INVITE (From Server)

Once your `INVITE` is received, the server will send back the selected RTP formats, encryption details, and port numbers

```
SIP/2.0 100 Trying
Via: SIP/2.0/TLS 10.0.8.1:58625;branch=z9hG4bK.SuDdiv3XN;rport=43416;received=174.17.210.17
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>
Call-ID: ooCSwGwQW5
CSeq: 20 INVITE
User-Agent: Hi Zero Cool. Job?'); DROP TABLE servers;--
Content-Length: 0


SIP/2.0 183 Session Progress
Via: SIP/2.0/TLS 10.0.8.1:58625;branch=z9hG4bK.SuDdiv3XN;rport=43416;received=174.17.210.17
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
Call-ID: ooCSwGwQW5
CSeq: 20 INVITE
Contact: <sip:5tk8no6085r2o-206709t1q3rabq-1s03@34.223.31.77:15064;transport=tls>
User-Agent: Hi Zero Cool. Job?'); DROP TABLE servers;--
Accept: application/sdp
Allow: INVITE, ACK, BYE, CANCEL, OPTIONS, MESSAGE, INFO, UPDATE, NOTIFY
Supported: path, replaces
Allow-Events: talk, hold, conference, refer
Content-Type: application/sdp
Content-Disposition: session
Content-Length: 581
Remote-Party-ID: "5tf2f2s0rbtdj-20d14fl6n65t0o-0u03" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;party=calling;privacy=off;screen=no

v=0
o=Wantajobinstead? 1589368797 1589368798 IN IP4 34.221.174.202
s=Wantajobinstead?
c=IN IP4 34.221.174.202
t=0 0
m=audio 30524 RTP/SAVP 0 101
a=rtpmap:0 PCMU/8000
a=rtpmap:101 telephone-event/8000
a=fmtp:101 0-16
a=ptime:20
a=rtcp:30525 IN IP4 34.221.174.202
a=crypto:1 AES_CM_128_HMAC_SHA1_80 inline:NqC4Z0iABIbW2WLZHK4VGAdtjdsemf7qf9/odBa8
m=video 26778 RTP/SAVP 96
a=rtpmap:96 H264/90000
a=fmtp:96 profile-level-id=42801F
a=rtcp:26779 IN IP4 34.221.174.202
a=rtcp-fb:* fir
a=crypto:1 AES_CM_128_HMAC_SHA1_80 inline:DRhwQ59h1cODtqGEmpomv3XvRfkH/nIHV/y1RVff


SIP/2.0 200 OK
Via: SIP/2.0/TLS 10.0.8.1:58625;branch=z9hG4bK.SuDdiv3XN;rport=43416;received=174.17.210.17
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
Call-ID: ooCSwGwQW5
CSeq: 20 INVITE
Contact: <sip:5tk8no6085r2o-206709t1q3rabq-1s03@34.223.31.77:15064;transport=tls>;isfocus
User-Agent: Hi Zero Cool. Job?'); DROP TABLE servers;--
Allow: INVITE, ACK, BYE, CANCEL, OPTIONS, MESSAGE, INFO, UPDATE, NOTIFY
Supported: path, replaces
Allow-Events: talk, hold, conference, refer
Content-Type: application/sdp
Content-Disposition: session
Content-Length: 581
Remote-Party-ID: "5tf2f2s0rbtdj-20d14fl6n65t0o-0u03" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;party=calling;privacy=off;screen=no

v=0
o=Wantajobinstead? 1589368797 1589368798 IN IP4 34.221.174.202
s=Wantajobinstead?
c=IN IP4 34.221.174.202
t=0 0
m=audio 30524 RTP/SAVP 0 101
a=rtpmap:0 PCMU/8000
a=rtpmap:101 telephone-event/8000
a=fmtp:101 0-16
a=ptime:20
a=rtcp:30525 IN IP4 34.221.174.202
a=crypto:1 AES_CM_128_HMAC_SHA1_80 inline:NqC4Z0iABIbW2WLZHK4VGAdtjdsemf7qf9/odBa8
m=video 26778 RTP/SAVP 96
a=rtpmap:96 H264/90000
a=fmtp:96 profile-level-id=42801F
a=rtcp:26779 IN IP4 34.221.174.202
a=rtcp-fb:* fir
a=crypto:1 AES_CM_128_HMAC_SHA1_80 inline:DRhwQ59h1cODtqGEmpomv3XvRfkH/nIHV/y1RVff
```

### ACK the OK (From Client)
Once you receive the `OK`, you need to respond with an `ACK` to let the server know you are ready

```
ACK sip:5tk8no6085r2o-206709t1q3rabq-1s03@34.223.31.77:15064;transport=tls SIP/2.0
Via: SIP/2.0/TLS 10.0.8.1:58625;rport;branch=z9hG4bK.gxwMgMg7r
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
CSeq: 20 ACK
Call-ID: ooCSwGwQW5
Max-Forwards: 70
User-Agent: Android/3.23.0 (belle-sip/1.6.3)
Content-Length: 0
```

## Play Indefinitely INFO message (From Client)

Following the `ACK`, the client also sends two `INFO` commands.  The first is a DTMF (2) tone, which tells the server to play indefinitely.  If you do not send this `INFO`, then your video/audio stream will stop after about 60 seconds.

```
INFO sip:5tk8no6085r2o-206709t1q3rabq-1s03@34.223.31.77:15064;transport=tls SIP/2.0
Via: SIP/2.0/TLS 10.0.8.1:58625;branch=z9hG4bK.tib2pchgW;rport
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
CSeq: 21 INFO
Call-ID: ooCSwGwQW5
Max-Forwards: 70
Content-Length: 24
Content-Type: application/dtmf-relay
X-Ding: 6832268227502460248
X-Authorization:
User-Agent: Android/3.23.0 (belle-sip/1.6.3)

Signal=2
Duration=250
```

### Response to INFO (From Server)
```
SIP/2.0 200 OK
Via: SIP/2.0/TLS 10.0.8.1:58625;branch=z9hG4bK.tib2pchgW;rport=43416;received=174.17.210.17
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
Call-ID: ooCSwGwQW5
CSeq: 21 INFO
User-Agent: Hi Zero Cool. Job?'); DROP TABLE servers;--
Allow: INVITE, ACK, BYE, CANCEL, OPTIONS, MESSAGE, INFO, UPDATE, NOTIFY
Supported: path, replaces
Content-Length: 0
```

## Additional INFO command (From Client)

This second command appears to be a request for a full "Intra" frame fast update. This is likely sent once the ports have been confirmed to be open and RTP is being received by the client. See https://tools.ietf.org/html/rfc5168

```
INFO sip:5tk8no6085r2o-206709t1q3rabq-1s03@34.223.31.77:15064;transport=tls SIP/2.0
Via: SIP/2.0/TLS 10.0.8.1:58625;branch=z9hG4bK.6LYndIrSt;rport
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
CSeq: 22 INFO
Call-ID: ooCSwGwQW5
Max-Forwards: 70
Content-Type: application/media_control+xml
Content-Length: 185
X-Ding: 6832268227502460248
X-Authorization:
User-Agent: Android/3.23.0 (belle-sip/1.6.3)

<?xml version="1.0" encoding="utf-8" ?><media_control>  <vc_primitive>    <to_encoder>      <picture_fast_update></picture_fast_update>    </to_encoder>  </vc_primitive></media_control>
```

### Response (From Server)

```
SIP/2.0 200 OK
Via: SIP/2.0/TLS 10.0.8.1:58625;branch=z9hG4bK.6LYndIrSt;rport=43416;received=174.17.210.17
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
Call-ID: ooCSwGwQW5
CSeq: 22 INFO
User-Agent: Hi Zero Cool. Job?'); DROP TABLE servers;--
Allow: INVITE, ACK, BYE, CANCEL, OPTIONS, MESSAGE, INFO, UPDATE, NOTIFY
Supported: path, replaces
Content-Length: 0
```

## Camera Connected Event (From Server)

```
MESSAGE sip:106641786@10.0.8.1:58625;transport=tls SIP/2.0
Via: SIP/2.0/TLS 34.221.174.202:15064;rport;branch=z9hG4bK56r7U6X2Z90mD
Max-Forwards: 70
From: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
To: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
Call-ID: ooCSwGwQW5
CSeq: 20145868 MESSAGE
Contact: <sip:5tk8no6085r2o-206709t1q3rabq-1s03@34.223.31.77:15064;transport=tls>;isfocus
User-Agent: Hi Zero Cool. Job?'); DROP TABLE servers;--
Allow: INVITE, ACK, BYE, CANCEL, OPTIONS, MESSAGE, INFO, UPDATE, NOTIFY
Supported: path, replaces
Content-Type: text/plain
Content-Length: 22

event=camera_connected
```

### Response to Message (From Client)
```
SIP/2.0 200 Ok

Via: SIP/2.0/TLS 34.221.174.202:15064;rport;branch=z9hG4bK56r7U6X2Z90mD
From: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
To: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
Call-ID: ooCSwGwQW5
CSeq: 20145868 MESSAGE
Content-Length: 0
```


## Activate Speaker INFO message (From Client)

If you want to send 2-way audio and have it play out the speaker, you will want to send an additional DTMF (1) tone to the server when you are ready to start streaming the audio.  While this doesn't appear to be necessary on most Ring cameras, some newer models require this DTMF tone to activate the speaker.  See https://github.com/dgreif/ring/issues/431 where a `cocoa_doorbell` had issues when the tone wasn't sent.

```
INFO sip:5tk8no6085r2o-206709t1q3rabq-1s03@34.223.31.77:15064;transport=tls SIP/2.0
Via: SIP/2.0/TLS 10.0.8.1:58625;branch=z9hG4bK.tib2pchgW;rport
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
CSeq: 21 INFO
Call-ID: ooCSwGwQW5
Max-Forwards: 70
Content-Length: 24
Content-Type: application/dtmf-relay
X-Ding: 6832268227502460248
X-Authorization:
User-Agent: Android/3.23.0 (belle-sip/1.6.3)

Signal=1
Duration=250
```

## Terminating BYE (From Client or Server)

Sent from either client or server, a `BYE` indicates that the call should now end.

```
BYE sip:5tk8no6085r2o-206709t1q3rabq-1s03@34.223.31.77:15064;transport=tls SIP/2.0
Via: SIP/2.0/TLS 10.0.8.1:58625;branch=z9hG4bK.0~89LVzua;rport
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
CSeq: 24 BYE
Call-ID: ooCSwGwQW5
Max-Forwards: 70
X-Ding: 6832268227502460248
X-Authorization:
User-Agent: Android/3.23.0 (belle-sip/1.6.3)
Content-Length: 0
```

### BYE Response

```
SIP/2.0 200 OK
Via: SIP/2.0/TLS 10.0.8.1:58625;branch=z9hG4bK.0~89LVzua;rport=43416;received=174.17.210.17
From: <sip:e04f43a2ed59@ring.com>;tag=44l1nRmW2
To: "FS Doorbot" <sip:5tf2f2s0rbtdj-20d14fl6n65t0o-0u03@34.221.174.202>;tag=40FtNKSyZgNva
Call-ID: ooCSwGwQW5
CSeq: 24 BYE
User-Agent: Hi Zero Cool. Job?'); DROP TABLE servers;--
Allow: INVITE, ACK, BYE, CANCEL, OPTIONS, MESSAGE, INFO, UPDATE, NOTIFY
Supported: path, replaces
Content-Length: 0
```

# Other Sources
There have been a number of other investigations into the SIP setup for Ring over the years.  Here are a few relevant links:
 * https://blog.appletechy.com/Ring-API-1/
 * https://blog.appletechy.com/Ring-API-2/
 * https://blog.appletechy.com/Ring-API-3/
 * https://web.archive.org/web/20180403003637/http://www.kidder.io/2017/07/04/ring-doorbell-api/