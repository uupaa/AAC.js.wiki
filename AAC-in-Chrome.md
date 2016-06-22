
# Chrome における AAC の再生不具合

現在のChrome においては以下の特性があり、AudioContext#decodeAudioData で AAC をデコードして得られるPCMデータ(AudioBuffer.duration)が本来の値よりも短くなるという不具合があります

- ffprobe(ffmpeg) から得られる AAC duration は estimated duration です。正確な値ではありません
- Chrome の WebAudio API は AAC のデコーダとして ffmpeg を使役しています


## estimated duration

Audacity のジェネレータを使い、ステレオチャネルの5秒のDTMFトーンを作成します。

![](https://gyazo.com/da0a8558c8e6866b2ef98b850a94b46c.png)

次に、`afconvert -f adts 5s.wav` で AAC-LC (5s.aac) に変換します。

ファイルサイズは以下のようになります。

```sh
-rw-r--r--   24286   5s.aac
-rw-r--r--  882044   5s.wav
```

### in afinfo

次に 5s.aac の duration を `afinfo -r 5s.aac` で確認してみます。  
(`-r` は `get the estimated duration after obtaining the real packet count` 時間をかけて長さを正確に計測するオプションです)

```
Data format:     2 ch,  44100 Hz, 'aac ' (0x00000000) 0 bits/channel, 0 bytes/packet, 1024 frames/packet, 0 bytes/frame
Channel layout: Stereo (L R)
audio bytes: 24286
audio packets: 218
estimated duration: 5.062 sec
bit rate: 38382 bits per second
packet size upper bound: 1536
maximum packet size: 389
audio data file offset: 0
optimized
format list:
[ 0] format:	  2 ch,  44100 Hz, 'aac ' (0x00000000) 0 bits/channel, 0 bytes/packet, 1024 frames/packet, 0 bytes/frame
Channel layout: Stereo (L R)
```

ADTS Frames から duration を得る次の式に当てはめてみると 5.062秒 は正確な duration という事が分かります。  
(AAC の duration が5秒ではなく 5.062秒になる理由は [Encoder Delay](#encoderdelay) を参照してください)

`(1 / 44100) * 1024 * frameLength = 5.06195011305472`

> ちなみに `-r` オプション抜きで実行した場合に得られる duration は不正確な値( `5.334377 sec` ) になります。

### in ffprobe

`ffprobe 5s.aac` で得られる duration は 3.20秒になります。これはとても不正確な値です。

```
[aac @ 0x7ff3aa000400] Estimating duration from bitrate, this may be inaccurate
Input #0, aac, from '5s.aac':
  Duration: 00:00:03.20, bitrate: 60 kb/s
    Stream #0:0: Audio: aac (LC), 44100 Hz, stereo, fltp, 60 kb/s
```







### in Chrome

Chrome の `AudioContext#decodeAudioData` で得られる値も ffmpeg と同様にとても不正確な値(3.20秒)になります。

以下のスクリプトは、5s.aac を読み込みループ再生を行うコードです。

- Chrome で実行すると 3.20秒付近でループしてしまい、そのタイミングでノイズ(click noise / pop noise)が発生します(急にGainを下げているためノイズになります)
- Safari で実行すると、問題なくループ再生されます

```js
<script>
var xhr = new XMLHttpRequest();
xhr.responseType = "arraybuffer";
xhr.onload = function() {
    var AudioContext = window.AudioContext || window.webkitAudioContext;
    var audioContext = new AudioContext();
    var arrayBuffer = xhr.response;

    audioContext.decodeAudioData(arrayBuffer, function(audioBuffer) {
        alert(audioBuffer.duration);
        // -> Mac Chrome 51: 3.204126984126984
        // -> Mac Safari 9:  5.061950206756592

        var currentTime = audioBuffer.currentTime;

        var sourceNode = audioContext.createBufferSource();

        sourceNode.loop = true;
        sourceNode.buffer = audioBuffer; // set PCM Data
        sourceNode.connect(audioContext.destination);
        sourceNode.start(0); // playback
    });
};
xhr.open("GET", "./5s.aac");
xhr.send();
</script>
```


#### Chrome AAC duration 対策

ここまでの調査で、Chrome は AAC のデコードに大きな問題を抱えている事が分かりました。

特に PCM duration (audioBuffer.duration) が不正確な値になるため、最後まで音が鳴らない問題については、
デコード前のAACに対して無音部分を追加したBlobを作成し、それを改めてデコードすることで、一定の効果を得ることできます。  
この問題については AAC.js の ADTS.toBlob を使うことで対策が可能です。

```js
<script src="../../lib/WebModule.js"></script>
<script src="../../lib/AAC.js"></script>
<script src="../../lib/ADTS.js"></script>
<script>
var xhr = new XMLHttpRequest();
xhr.responseType = "arraybuffer";
xhr.onload = function() {
    var AudioContext = window.AudioContext || window.webkitAudioContext;
    var audioContext = new AudioContext();

    var aac  = new Uint8Array(xhr.response);
    var adts = WebModule.ADTS.parse(aac);
    var blob = WebModule.ADTS.toBlob(aac, adts);

    alert("adts duration:" + adts.duration);
    // Mac Chrome 51: 5.061950113378685
    // Mac Safari  9: 5.061950113378685

    var reader = new FileReader();

    reader.onload = function() {
        var arrayBuffer = reader.result;

        audioContext.decodeAudioData(arrayBuffer, function(audioBuffer) {
            alert("audioBuffer duration: " + audioBuffer.duration);
            // Mac Chrome 51: 7.238639455782313
            // Mac Safari  9: 5.061950206756592

            var currentTime = audioContext.currentTime;

            var sourceNode = audioContext.createBufferSource();

            sourceNode.buffer = audioBuffer; // set PCM Data
            sourceNode.connect(audioContext.destination);
            sourceNode.start(0, 0, adts.duration); // playback
            sourceNode.onended = function() {
              alert("elapsed time: " + (audioContext.currentTime - currentTime));
              // Mac Chrome 51: 5.073560090702948
              // Mac Safari  9: 5.061950113378685
            };
        });

    };
    reader.readAsArrayBuffer(blob);
};
xhr.open("GET", "./5s.aac");
xhr.send();
</script>
```

## in Unity

また、類似した不具合として [Unity WebGL 書き出しを行った 10ms の音声を Chrome が適切に再生できない不具合](https://bugs.chromium.org/p/chromium/issues/detail?id=513178#c14)があるとの事で、
[Chrome 52 で duration の最低値を保障する(伸長する)修正が行われています](https://chromium.googlesource.com/chromium/src.git/+/2243d6d6855a7efb494a6383c3d2482bd05c985c%5E%21/#F2)。

この修正が入った Chrome では、 Priming Samples (2112) + Remainder Samples (519) で固定で 2631 Sample 分の duration (2631 * 0.00002267573696 = 0.05965986394176秒) が伸長された形になります。

```js
var arrayBuffer = new Uint8Array(...).buffer;

audioContext.decodeAudioData(arrayBuffer, function(audioBuffer) {
    console.dir({
        duration:   audioBuffer.duration, // Chrome 52 から +0.05965986394176秒 されます
        length:     audioBuffer.length,
        sampleRate: audioBuffer.sampleRate,
        numberOfChannels: audioBuffer.numberOfChannels
    });

    var source = audioContext.createBufferSource();
    source.buffer = audioBuffer;
    source.connect(audioContext.destination);
    source.start(0);
});
```

- [Chromium issue 513178 - Short m4a sound files not playing through Web Audio API](https://bugs.chromium.org/p/chromium/issues/detail?id=513178)


