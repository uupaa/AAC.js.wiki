
## AAC BitStream structure

AAC BitStream( ADTS + RawDataBlocks ) の基本的な構造は以下のようになっています。

参考: [ADTS](http://wiki.multimedia.cx/index.php?title=ADTS)

```
AAC BitStream format:
    +------------++----------------+
    | ADTS Frame || ADTS Frame ... |
    +------------++----------------+

ADTS Frame:
    +-----------------------+--------------------------+
    | ADTS Header (56 bits) | Raw Data Blocks (n bits) | or
    +-----------------------+--------------------------+
    +-----------------------+---------------+--------------------------+
    | ADTS Header (56 bits) | CRC (16 bits) | Raw Data Blocks (n bits) |
    +-----------------------+---------------+--------------------------+

ADTS Header:
    | byte 0 | byte 1 | byte 2 | byte 3 | byte 4 | byte 5 | byte 6 | bits | field name     | note                           |
    |--------|--------|--------|--------|--------|--------|--------|------|----------------|--------------------------------|
    |11111111|1111    |        |        |        |        |        |  12  | SyncWord       | Every 0xFFF                    |
    |        |    A   |        |        |        |        |        |   1  | MPEGVersionID  | 0 = MPEG-4, 1 = MPEG-2         |
    |        |     00 |        |        |        |        |        |   2  | Layer          | Every Zero                     |
    |        |       B|        |        |        |        |        |   1  | CRCProtection  | 0 = YES, 1 = NO                |
    |        |        |CC      |        |        |        |        |   2  | Profile        | 1 = AAC-LC                     |
    |        |        |  DDDD  |        |        |        |        |   4  | SamplingRate   | `0100` = 44100, `0111` = 22050 |
    |        |        |      ~ |        |        |        |        |   1  | Private        |                                |
    |        |        |       F|FF      |        |        |        |   3  | Channels       | 1 = CENTER, 2 = LEFT/RIGHT     |
    |        |        |        |  ~     |        |        |        |   1  | Originality    |                                |
    |        |        |        |   ~    |        |        |        |   1  | Home           |                                |
    |        |        |        |    ~   |        |        |        |   1  | Copyrighted    |                                |
    |        |        |        |     ~  |        |        |        |   1  | CopyrightID    |                                |
    |        |        |        |      HH|HHHHHHHH|HHH     |        |  13  | FrameLength    | ADTS Header + CRC + RDBs       |
    |        |        |        |        |        |   IIIII|IIIIII  |  11  | BufferFullness |                                |
    |        |        |        |        |        |        |      JJ|   2  | RDBsInFrame    | RDBs in Frame. Should be Zero  |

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

- AAC BitStream
    - AAC BitStream は ADTS Frame の集合です
- ADTS Frame
    - ADTS Frame は ADTS Header + CRC + Raw Data Blocks (RDBs) を1つの単位として構成されています
    - CRC は省略可能です
- ADTS Header
    - AAC Header は ADTSのフレーム毎に存在するメタ情報です
    - 先頭は必ず SyncWord(0xFFF) から始まります。それ以外のデータが現れた場合はエラーとなります(デコーダによってはスキップします)
    - ADTSHeader + CRC + RDBs の全ての長さ(byte数)が ADTSHeader の Frame length に格納されています
- CRC
    - CRC-16
    - 長さは 2 byte または 0 byte です
    - ADTS Header の CRC protection が 0 なら 2byte 分のデータが存在します
- Raw Data Block (RDBs)
    - RDBs は AAC の生データの部分です
    - 1つの RDBs には 1024 個の Sample が格納されています(HE-AACでは2048個になります)
    - RDBs の長さは `FrameLength - ADTSHeader.length - CRC.length` から計算できます
- AAC duration
    - AAC-LC の duration は `(1 / (SamplingRate)) * 1024 * FrameLength` から計算できます
    - duration の簡易計算
        - `AACPacketLength / SamplingRate(先頭のADTS Headerから取得した値)` で duration を推定することも可能です。この式から得られた duration は不正確で、実際の再生には利用できません
        - `ffprobe file.aac` で得られる値は推定値です
        - Chrome の WebAudio API `AudioContext.decodeAudioData` も ffprobe と同じ推定値を返します
- BufferFullness
    - バッファ残量です。恐らくはデコーダ用の情報だと思うのですが詳細不明です TODO:
    - 0x7FF は VBR を意味しています
- RDBsInFrame
    - 1つの Frame には複数の RBSs を配置可能で、その場合に RDBs の数 -1 の値をここに設定します
        - 0 なら、このADTS Frame には 1つの RDBs が存在するという意味になります
    - 互換性を最大化するために、0に設定することが推奨されています
        - 規格的には Frame に複数の RBSs を配置可能ですが、0以外の値にすると初期に製造されたデバイスでデコードできなくなる可能性があるためです

## ADTS Header field

```
| byte 0 | byte 1 | byte 2 | byte 3 | byte 4 | byte 5 | byte 6 | bits | field name     | note                           |
|--------|--------|--------|--------|--------|--------|--------|------|----------------|--------------------------------|
|11111111|1111    |        |        |        |        |        |  12  | SyncWord       | Every 0xFFF                    |
|        |    A   |        |        |        |        |        |   1  | MPEGVersionID  | 0 = MPEG-4, 1 = MPEG-2         |
|        |     00 |        |        |        |        |        |   2  | Layer          | Every Zero                     |
|        |       B|        |        |        |        |        |   1  | CRCProtection  | 0 = YES, 1 = NO                |
|        |        |CC      |        |        |        |        |   2  | Profile        | 1 = AAC-LC                     |
|        |        |  DDDD  |        |        |        |        |   4  | SamplingRate   | `0100` = 44100, `0111` = 22050 |
|        |        |      ~ |        |        |        |        |   1  | Private        |                                |
|        |        |       F|FF      |        |        |        |   3  | Channels       | 1 = CENTER, 2 = LEFT/RIGHT     |
|        |        |        |  ~     |        |        |        |   1  | Originality    |                                |
|        |        |        |   ~    |        |        |        |   1  | Home           |                                |
|        |        |        |    ~   |        |        |        |   1  | Copyrighted    |                                |
|        |        |        |     ~  |        |        |        |   1  | CopyrightID    |                                |
|        |        |        |      HH|HHHHHHHH|HHH     |        |  13  | FrameLength    | ADTS Header + CRC + RDBs       |
|        |        |        |        |        |   IIIII|IIIIII  |  11  | BufferFullness |                                |
|        |        |        |        |        |        |      JJ|   2  | RDBsInFrame    | RDBs in Frame. Should be Zero  |
```


## Typical ADTS Header

MPEG-4, AAC-LC, 44.1KHz, L/R ならば、ADTS Header は以下のような、Bit pattern になります。

```
| byte 0 | byte 1 | byte 2 | byte 3 |
|--------|--------|--------|--------|
|11111111|11110001|01010000|011000..|
|--------|--------|--------|--------|
| 0xFF   | 0xF1   | 0x50   | 0x6n   |
|--------|--------|--------|--------|
```

## Calculate duration

AAC BitStream を SyncWord で parse し、ADTS Frame(ADTS Header) をカウントすると、AAC 全体の duration を得ることができます。

- 1秒当りのサンプリング数:
    - 1 sec / 44100 Hz = 0.00002267573696

- 1 ADTS Frame 当りの長さ(AAC-LC の 1 frame は 1024 samples):
    - 0.00002267573696 * 1024 samples = 0.02321995464704 (1 frame に 0.02321秒分のデータが格納されている)

- AAC BitStream に ADTS Frame が 233個格納されている場合に、AAC 全体の duration は 5.41秒になる
    - 0.02321995464704 * 233 = 5.41024943276032 sec

`afinfo -r ` コマンドを使うと AAC の duration を取得することができます。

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
