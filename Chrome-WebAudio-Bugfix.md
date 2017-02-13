
# Chrome の WebAudio が抱える不具合と対策

Chrome の AudioContext#decodeAudioData は ffmpeg を使役して aac/mp3/ogg をデコードしていますが、
デコードの結果得られるPCMデータのduration(AudioBuffer.duration)が[本来の値よりも短くなる等の不具合](https://bugs.chromium.org/p/chromium/issues/list?can=1&q=decodeAudioData+ffmpeg&colspec=ID+Pri+M+Stars+ReleaseBlock+Component+Status+Owner+Summary+OS+Modified&x=m&y=releaseblock&cells=ids)が多数報告されている状態です。

また、ffmpeg が返す duration は estimated duration であり、元々信頼性の低い情報なのですが、Chrome はこの情報を使って音声を鳴らそうとするため、再生が途中で終わってしまうといった、より深刻な不具合も発生しています。

# 不具合の再現と対策

このエントリでは不具合の再現手順と、その対策について述べます。

## estimated duration

Audacity のジェネレータを使い、2ch, 5秒のDTMFトーン(5s.wav, 882044 byte)を作成し、
`afconvert -f adts 5s.wav` で AAC-LC (5s.aac, 24286 byte) に変換します。

![](https://gyazo.com/da0a8558c8e6866b2ef98b850a94b46c.png)

### in afinfo

次に 5s.aac の duration を `afinfo -r 5s.aac` で確認してみます。  
(`-r` は `get the estimated duration after obtaining the real packet count` です。時間をかけて長さを正確に計測するオプションです)


```
> Data format:     2 ch,  44100 Hz, 'aac ' (0x00000000) 0 bits/channel, 0 bytes/packet, 1024 frames/packet, 0 bytes/frame
> Channel layout: Stereo (L R)
> audio bytes: 24286
> audio packets: 218
> estimated duration: 5.062 sec   ← this
> bit rate: 38382 bits per second
> packet size upper bound: 1536
> maximum packet size: 389
> audio data file offset: 0
> optimized
> format list:
> [ 0] format:	  2 ch,  44100 Hz, 'aac ' (0x00000000) 0 bits/channel, 0 bytes/packet, 1024 frames/packet, 0 bytes/frame
> Channel layout: Stereo (L R)
```

ADTS Frames から duration を得る式に当てはめてみると `(1 / 44100) * 1024 * frameLength = 5.06195011305472` となり、
5.062秒 が信頼できる duration という事が分かります。  
(+0.062秒は [Encoder Delay](encoderdelay) です)

> `-r` オプション抜きで実行した場合は信頼できない値( `5.334377 sec` ) になります。


### in ffprobe

`ffprobe 5s.aac` で得られる duration は 3.20秒になります。これはかなり不正確で信頼できない値です。

```
> ffprobe version 3.0.1
> [aac @ 0x7ff3aa000400] Estimating duration from bitrate, this may be inaccurate
> Input #0, aac, from '5s.aac':
>   Duration: 00:00:03.20, bitrate: 60 kb/s  ← this
>     Stream #0:0: Audio: aac (LC), 44100 Hz, stereo, fltp, 60 kb/s
```

### in Chrome

Chrome の `AudioContext#decodeAudioData` で得られる duration も ffprobe(ffmpeg) と同様に、不正確で信頼できない値(3.20秒)です。

以下のスクリプトは、5s.aac を読み込みループ再生を行うコードですが、Chrome では正しく動作しません。

- Safari で実行すると、問題なくループ再生します
- Chrome で実行すると 3.20秒付近でループしてしまい、そのタイミングでノイズ(click noise / pop noise)が発生します
    - 音を鳴らしている途中で急にGainが変化するためノイズになります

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


## 対策

ここまでの説明で、Chrome の decodeAudioData には重大な欠陥がある事が明らかになりましたが、ここからは対策方法を説明します。

decodeAudioData の問題に対応するには AAC.js の ADTS.parse と ADTS.toBlob を使い、コードを修正します。

1. ADTS.parse で AAC BitStream をパースし、ADTS の情報を取得します
2. ADTS.toBlob で無音部分を追加した Blob を作成します
    - AAC.ESTIMATED_DURATION が true の場合に無音部分が追加されます
3. 無音部分を追加したBlobからArrayBuffer を取り出します
4. 無音部分を追加したArrayBuffer を decodeAudioData で PCM に変換します
    - duration がある程度長くなっています
5. sourceNode.start の第三引数 duration を指定することで再生時間を改めて指定します
    - この部分はあまり重要ではありません。省略可能です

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

    // [1][2] ADTS.parse, ADTS.toBlob で無音部分を追加したBlobを作成します
    var aac  = new Uint8Array(xhr.response);
    var adts = WebModule.ADTS.parse(aac);
    var blob = WebModule.ADTS.toBlob(aac, adts);

    alert("adts duration:" + adts.duration);
    // Mac Chrome 51: 5.061950113378685
    // Mac Safari  9: 5.061950113378685

    var reader = new FileReader();

    // [3] Blob を ArrayBuffer に変換します
    reader.onload = function() {
        var arrayBuffer = reader.result;

        // [4] PCM にデコードします
        audioContext.decodeAudioData(arrayBuffer, function(audioBuffer) {
            alert("audioBuffer duration: " + audioBuffer.duration);
            // Mac Chrome 51: 7.238639455782313
            // Mac Safari  9: 5.061950206756592

            var currentTime = audioContext.currentTime;

            var sourceNode = audioContext.createBufferSource();

            sourceNode.buffer = audioBuffer; // set PCM Data
            sourceNode.connect(audioContext.destination);
            // [5] 再生します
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

以上の修正で、 AACの末尾がカットされ鳴らないという不具合を回避することができます

## 類似不具合
### in Unity

decodeAudioData 関係の不具合として Unity WebGL 書き出しを行った 10ms の音声を Chrome が適切に再生できない不具合があります。

- [Chromium issue 513178 - Short m4a sound files not playing through Web Audio API](https://bugs.chromium.org/p/chromium/issues/detail?id=513178)

結局 [duration の最低値を保障する(伸長する)修正が行われています](https://chromium.googlesource.com/chromium/src.git/+/2243d6d6855a7efb494a6383c3d2482bd05c985c%5E%21/#F2)が、
この修正は場当たり的なもので、この修正により duration の値が更に信頼できないものになってしまっています。

この修正が入った Chrome 52 からは `Priming Samples (2112) + Remainder Samples (519) = 2631 Sample` 分の `2631 * 0.00002267573696 = 0.05965986394176秒 (44100Hzの場合)` が追加されます。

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


## Buffer-under-run

![](https://gyazo.com/733a62c9784b2642cf7234f8ecf969c6.png)