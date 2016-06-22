## Chrome における AAC duration の特性

Chrome は AAC のデコードバックエンドに ffmpeg を使役しており、 ffmpeg は AAC の duration を正確に計算していないため、duration が本来の長さより短く報告されるという不具合があります。

## in Unity
[Unity WebGL 書き出しを行った 10ms の音声を Chrome が適切に再生できない不具合がある](https://bugs.chromium.org/p/chromium/issues/detail?id=513178#c14)との事で、[Chrome 52 で duration の最低値を保障する(伸長する)修正が行われています](https://chromium.googlesource.com/chromium/src.git/+/2243d6d6855a7efb494a6383c3d2482bd05c985c%5E%21/#F2)。 この修正が入った Chrome では、 Priming Samples (2112) + Remainder Samples (519) で固定で 2631 Sample 分の duration (2631 * 0.00002267573696 = 0.05965986394176秒) が伸長された形になります。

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

