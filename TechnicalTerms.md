
## ADTS+AAC structure

ADTS+AAC の基本的な構造は以下のようになっています。

```
AAC Bitstream format:
    +------------++----------------+
    | ADTS Frame || ADTS Frame ... |
    +------------++----------------+

ADTS Frame:
    +------------------+----------+-----------------+
    | ADTS Header (56) | CRC (16) | Raw Data Blocks |
    +------------------+----------+-----------------+

ADTS Header:
(56 bits)
    +---------------+--------+-----------+--------------------+-------------+
    | SyncWord (12) | ID (1) | Layer (2) | CRC Prorection (1) | Profile (2) |
    +---------------+--------+-----------+--------------------+-------------+
    +------------------+-------------+--------------+-----------------+----------+
    | SamplingRate (4) | Private (1) | Channels (3) | Originality (1) | Home (1) |
    +------------------+-------------+--------------+-----------------+----------+
    +-----------------+------------------+------------------+---------------------+
    | Copyrighted (1) | Copyright ID (1) | FrameLength (13) | BufferFullness (11) |
    +-----------------+------------------+------------------+---------------------+

CRC:
    +-------------------+
    | CRC-16 value (16) |
    +-------------------+

Raw Data Blocks (RDBs):
    +--------------+-----+-----------------+
    | AAC Sample 0 | ... | AAC Sample 1023 |
    +--------------+-----+-----------------+
```

```
+-------------+-----+-----------------+   +-------------+-----+-----------------+
| ADTS Header | CRC | Raw Data Blocks |...| ADTS Header | CRC | Raw Data Blocks |
+-------------+-----+-----------------+   +-------------+-----+-----------------+

                    <-----------------> = 1 RDBs
<-------------------------------------> = 1 ADTS Frame
<-------------------------------------------------------------------------------> = 1 AAC Packet
```

- AAC Bitstream format
    - AAC Bitstream format は ADTS Frame の集合体です。
- ADTS Frame
    - ADTS Frame は ADTS Header + CRC + Raw Data Blocks を1つの単位として構成されています
- ADTS Header
    - AAC Header は ADTSのフレーム毎に存在するメタ情報です
    - 先頭のデータは必ず SyncWord(0xFFF) から始まります。それ以外のデータが現れた場合はエラーとなります(スキップ対象です)
    - ADTSHeader + CRC + RDBs の全ての長さ(byte数)が ADTSHeader の frame length に格納されています
- CRC
    - CRC-16
    - 長さは 2 byte または 0 byte です
    - ADTS Header の CRC protection が 0 なら 2byte 分のデータが存在します
- Raw Data Block (RDBs)
    - RDBs は AAC の生データの部分です
    - 1つの RDBs には 1024 個の Sample が格納されています(HE-AACでは2048個になります)
    - RDBs の長さは `FrameLength - ADTSHeader.length - CRC.length` から計算できます
- AAC duration
    - AAC の duration は `(1 / (SamplingRate)) * 1024 * FrameLength` から計算できます
    - duration の簡易計算
        - `AACPacketLength / SamplingRate(先頭のADTS Headerから取得した値)` で duration を推定することも可能です。この式から得られた duration は不正確で、実際の再生には利用できません
        - `ffprobe file.aac` で得られる値は推定値です
        - Chrome の WebAudio API `AudioContext.decodeAudioData` も ffprobe と同じ推定値を返します

## ADTS Header field

```
// |--------|--------|--------|--------|--------|--------|--------|------|-----------------|-------------------------------------
// | byte 0 | byte 1 | byte 2 | byte 3 | byte 4 | byte 5 | byte 6 | bits | field name      | note
// |--------|--------|--------|--------|--------|--------|--------|------|-----------------|-------------------------------------
// |11111111|1111    |        |        |        |        |        |  12  | Sync word       | `111111111111` (0xFFF)
// |        |    A   |        |        |        |        |        |   1  | ID              | MPEG version ID. `0` = MPEG-4, `1` = MPEG-2
// |        |     00 |        |        |        |        |        |   2  | Layer           | `00`
// |        |       B|        |        |        |        |        |   1  | CRC protection  | `0` = YES, `1` = NO
// |        |        |CC      |        |        |        |        |   2  | Profile         | `00` = Main, `01` = LC, `10` = SSR, `11` = reserved.
// |        |        |  DDDD  |        |        |        |        |   4  | Sampling rate   | `0100` = 44100, `0111` = 22050, ... SAMPLING_RATE. (Sampling frequency)
// |        |        |      ~ |        |        |        |        |   1  | Private         | `0` = NO, `1` = YES
// |        |        |       F|FF      |        |        |        |   3  | Channels        | `000` = CENTER, `001` = FRONT-CENTER, `010` = LEFT/RIGHT
// |        |        |        |  ~     |        |        |        |   1  | Originality     | `0` = YES, `1` = NO
// |        |        |        |   ~    |        |        |        |   1  | Home            |
// |        |        |        |    ~   |        |        |        |   1  | Copyrighted     |
// |        |        |        |     ~  |        |        |        |   1  | Copyright ID    |
// |        |        |        |      HH|HHHHHHHH|HHH     |        |  13  | Frame length    | フレームの長さ(ADTS Headerを含む)
// |        |        |        |        |        |   IIIII|IIIIII  |  11  | Buffer fullness | ADTSバッファ残量(??), 0x7FF なら VBR を示唆している
// |        |        |        |        |        |        |      JJ|   2  | RDBs in frame   | フレームに含まれるRDBsの数 - 1の値。最大の互換性を得るには常に0にすべき
// |--------|--------|--------|--------|--------|--------|--------|------|-----------------|--------------------------------------

```


## Typical ADTS Header

MPEG-4, AAC-LC, 44.1KHz, L/R の場合はこのような byte パターンになります。

```
|--------|--------|--------|--------|
|11111111|11110001|01010000|011000..|
|--------|--------|--------|--------|
| 0xFF   | 0xF1   | 0x50   | 0x6n   |
|--------|--------|--------|--------|
```

## Calculate duration

- 1秒当りのサンプリング数:
    - 1 sec / 44100 Hz = 0.00002267573696

- 1 frame 当りの長さ(AAC-LC の 1 frame は 1024 samples):
    - 0.00002267573696 * 1024 samples = 0.02321995464704 (1 frame に 0.02321秒分のデータが格納されている)

- frame が 233個あればduration は 5.41秒になる
    - 0.02321995464704 * 233 = 5.41024943276032 sec

Mac で `afinfo -r ` を実行すると、 AAC の正確な duration を取得することができます。

```
$ afinfo -r test/assets/a000.aac

> File:           test/assets/a000.aac
> File type ID:   adts
> Num Tracks:     1
> ----
> Data format:     2 ch,  44100 Hz, 'aac ' (0x00000000) 0 bits/channel, 0 bytes/packet, 1024 frames/packet, 0 bytes/frame
> Channel layout: Stereo (L R)
> audio bytes: 43833
> audio packets: 233
> estimated duration: 5.410 sec
> bit rate: 64814 bits per second
> packet size upper bound: 1536
> maximum packet size: 305
> audio data file offset: 0
> optimized
> format list:
> [ 0] format:	  2 ch,  44100 Hz, 'aac ' (0x00000000) 0 bits/channel, 0 bytes/packet, 1024 frames/packet, 0 bytes/frame
> Channel layout: Stereo (L R)
> ----

```

## Encoder Delay

AAC の前後には、Priming Samples と Remainder Samples という無音区間が含まれています(Appleの仕様です)。Apple製のツールで作成されたAACにはこれらの無音区間が必ず含まれているため、デコーダはこれらを取り除く必要があります。取り除かずにPCMに変換してしまうと click/pop ノイズとして再生されてしまうでしょう。

> #Introduction
>
> AAC requires additional data in order to correctly encode and decode audio samples. During the encoding process, an AAC encoder will require some number of audio samples at input before it can generate an AAC access unit (also referred to as an audio packet). During decoding, data dependencies existing between AAC access units require an AAC decoder to see the "prior" AAC access unit in order to correctly decode the current AAC access unit.
>
> Encoder delay is the term used to describe the delay incurred at encode to produce properly encoded packets. This is the number of silent sample frames (also called priming frames) added to the front of an AAC encoded bitstream.
>
> The term Remainder refers to the number of silent samples (padding) added to the end of an AAC bitstream to round up to the AAC access unit size.
>> Note: The encoding delay for an AAC encoder is implementation dependent. The decoding delay for an AAC decoder should be fixed and consistent across different implementations.

> # Encoder Delay
>
> In the original AAC implementations, the common practice was to propagate the encoding delay in the provided AAC bitstream. With these original implementations, the most common delay used was 2112 audio samples. Therefore, an AAC bitstream would generally be 3 AAC access units larger than what was theoretically required by the original signal.
>
>> Note: AAC typically represents 1024 samples in one AAC access unit.
>
> As this encoding delay is represented in the AAC bitstream, the first actual audio sample is 2112 samples (the length of the encoding delay) into the decoded output.
>
> In other words, the first and second AAC access units decoded would each produce 1024 samples of silence and the third AAC access unit decoded would produce the first 960 samples of the original source data. 960 being 1024 samples minus the remaining 64 samples of the encoding delay.
>
>> Note: 1024 + 1024 + 64 = 2112 encoding delay samples.
>
> A playback implementation would then need to discard these first 2112 silent samples from the decoded output since they contain none of the original source audio data; these samples are an artifact of the encoding/decoding process.
>
> # AAC Encoded Bit Stream
>
> 2112 samples was chosen because at that time this was the common encoding delay used by most of the shipping implementations of AAC encoders (commercial and otherwise).
>
> In the above diagram, the source audio to be encoded shown as the blue waveform is 5,389 samples long.
>
> This data will be represented in 8 AAC access units, where each access unit represents 1024 audio samples. The total duration represented by these 8 AAC access units is 8192 samples (note that this is longer than the duration of the source audio).
>
> The result breaks down into the following values:
>
> - 2112 priming samples at the start - required to correctly encode the start of the audio.
> - 5389 samples of actual audio.
> - 691 remainder samples - required to round up the last samples to the packet size.
>
> Therefore, to correctly extract the original 5389 samples of source audio, the first 2112 samples of priming and the last 691 samples of the remainder must be removed.
>
> 8192 - 2112 - 691 = 5389 original source samples.
>
>> Important: Regardless of the length of source audio, the priming value is currently fixed at 2112 samples and the remainder will always be less than 1024 samples or 1 encoded packet long.
>
> via https://developer.apple.com/library/mac/technotes/tn2258/_index.html


- Priming samples + samples of actual audio + Remainder samples
    - Priming     = 2112 Samples
    - ActualAudio = variable
    - Remainder   = Math.max(1024, 1024 - ((2112 + actual) % 1024))

- Example: 2112(priming) + 5389(actual) + 691(remainder) = 8192 = 1024 Samples x 8

```
        +---+
        |   | = AAC Frame = AccssUnit = ADTSHeader + RawDataBlocks(1024 Samples)
        +---+

        ======== AAC Encoded Bit Stream ========
        +---++---++---++---++---++---++---++---+
        |   ||   ||   ||   ||   ||   ||   ||   | -> Access Unit (1024 Samples) x 8
        +---++---++---++---++---++---++---++---+

        |----------|------------------------|--|
          Priming    Source Audio(PCM Data)   Remainder
```

![](https://gyazo.com/73362f21b85b88166ea34ed5476ff8d9.png)

Priming Samples の 2112 というマジックナンバーは、実はエンコーダ毎に異なるとのことです。

| 環境             | Priming Samples |
|------------------|-----------------|
| iTunes/QuickTime | 2112            |
| Nero AAC-LC      | 2624            |
| Nero HE-AAC      | 2336            |
| Nero HE-AAC v2   | 2808            |
| faac             | 1024            |
| ffaac            | 1024            |
| libavcodec       | 1024            |
| libvo-aacenc     | 1600            |

> 対応するAAC decoderはそれぞれのpriming framesを仮定し、デコード時に除外するため、注意が必要。
> 例えばfaacでエンコードされたAACをiTunesでデコードすると 1024 - 2112 = 1088samples分のエンコード前のデータ成分が先頭から欠落する。
> priming framesはmp4のmeta領域にiTunSMPBが存在するならば、2番目の32bit fieldにその値が示されている。
>
> via http://looooooooop.blog35.fc2.com/blog-entry-1106.html

## Chrome における duration の補正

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


## Link

- [ADTS](http://wiki.multimedia.cx/index.php?title=ADTS)
- [Encoder Delay - Apple Technical Note TN2258](https://developer.apple.com/library/mac/technotes/tn2258/_index.html)
    - [QuickTime file format Spec](https://developer.apple.com/library/mac/documentation/QuickTime/QTFF/QTFFAppenG/QTFFAppenG.html)
    - [Chromium issue 513178 - Short m4a sound files not playing through Web Audio API](https://bugs.chromium.org/p/chromium/issues/detail?id=513178)

