ADTS.js は、ADTS ヘッダ付きの AAC バイナリデータをパースする機能を提供します。

```js
var sourceFile = "../assets/a000.aac";

WebAudio.init(function(audioContext) { // @arg PlayableAudioContext
    FileLoader.toArrayBuffer(sourceFile, function(arrayBuffer) {

        var byteStream = new Uint8Array(arrayBuffer);
        var metaData   = ADTS.parse(byteStream);

        console.log("AAC real duration", metaData.duration);

        var audioBlob = new Blob([arrayBuffer], { type: "audio/aac" });
        FileLoader.toArrayBuffer(audioBlob, function(arrayBuffer) {

            audioContext.decodeAudioData(arrayBuffer, function(audioBuffer) { // @arg AudioBuffer - PCM data
                console.dir({
                    duration:   audioBuffer.duration,
                    length:     audioBuffer.length,
                    sampleRate: audioBuffer.sampleRate,
                    numberOfChannels: audioBuffer.numberOfChannels
                });
                var sourceNode = audioContext.createBufferSource();

                sourceNode.buffer = audioBuffer; // set PCM data
                sourceNode.connect(audioContext.destination); // PCM -> SPEAKER
                sourceNode.start(0); // playback scheduling

                test.done(pass());
            }, function(error) {
                console.error("decodeAudioData error", error);
                test.done(miss());
            });
        });
    }, function(error) {
        console.error(error.message);
        test.done(miss());
    });
});
```