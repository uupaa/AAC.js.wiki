
## ADTS+AAC structure

ADTS+AAC の基本的な構造は以下のようになっています。

```
+-------------+-----+-----------------------------+     +-------------+-----+------------+
| ADTS header | CRC | Sample(0) ... Sample(1023)  | ... | ADTS header | CRC | Samples... |
+-------------+-----+-----------------------------+     +-------------+-----+------------+

                    <-----------------------------> = 1 RDBs
<-------------------------------------------------> = 1 frame
<----------------------------------------------------------------------------------------> = 1 packet

```

- AAC
    - AAC は ADTS header + CRC + RDBs を1つの単位として構成されています
    - AAC の duration は `(1 / (SamplingRate)) * 1024 * FrameLength` から計算できます

- ADTS header
    - AAC の各フレーム毎に存在するメタ情報です
    - 先頭のデータは必ず 0xFFF から始まります。それ以外のデータが現れた場合はエラーでスキップします
    - ADTSHeader + CRC + RDBs の全ての長さ(byte数)が ADTSHeader の frame length に格納されています
- CRC
    - CRC16
    - 長さは 0 byte または 2 byte です
    - ADTSHeader の CRC protection が 0 なら 2byte 分のデータが存在します
- RDBs (Raw Data Block)
    - AAC の生データです
    - 1024 個の sample が格納されています
    - 長さは frame length - ADTSHeader.length - CRC.length から計算します


## ADTS Header field


```
|--------|--------|--------|--------|--------|--------|--------|
| byte 0 | byte 1 | byte 2 | byte 3 | byte 4 | byte 5 | byte 6 |
|--------|--------|--------|--------|--------|--------|--------|
|11111111|1111    |        |        |        |        |        |  12 bits   Sync word:        `111111111111` (0xFFF)
|        |    A   |        |        |        |        |        |   1 bit    MPEG version:     `0` = MPEG-4, `1` = MPEG-2
|        |     00 |        |        |        |        |        |   2 bits   Layer:            `00`
|        |       B|        |        |        |        |        |   1 bit    CRC protection:   `0` = YES, `1` = NO
|        |        |CC      |        |        |        |        |   2 bits   Profile:          `00` = Main, `01` = LC, `10` = SSR, `11` = reserved.
|        |        |  DDDD  |        |        |        |        |   4 bits   Sampling rate:    `0100` = 44100, `0111` = 22050, ... SAMPLING_RATE. (Sampling frequency)
|        |        |      ~ |        |        |        |        |   1 bit    Private:          `0` = NO, `1` = YES
|        |        |       F|FF      |        |        |        |   3 bits   Channels:         `000` = CENTER, `001` = LEFT/RIGHT
|        |        |        |  ~     |        |        |        |   1 bit    Originality:      `0` = YES, `1` = NO
|        |        |        |   ~    |        |        |        |   1 bit    Home:
|        |        |        |    ~   |        |        |        |   1 bit    Copyrighted:
|        |        |        |     ~  |        |        |        |   1 bit    Copyright ID:
|        |        |        |      HH|HHHHHHHH|HHH     |        |  13 bits   Frame length:     フレームの長さ(ADTS Headerを含む)
|        |        |        |        |        |   IIIII|IIIIII  |  11 bits   Buffer fullness:  ADTSバッファ残量(??), 0x7FF なら VBR を示唆している
|        |        |        |        |        |        |      JJ|   2 bits   ??:               データブロックまでの長さ. Number of AAC frames (RDBs) in ADTS frame minus 1, for maximum compatibility always use 1 AAC frame per ADTS frame
|--------|--------|--------|--------|--------|--------|--------|
```


## Typical ADTS Header

```
MPEG-4, AAC-LC, 44.1KHz, L/R: `11111111`(0xFF), `11110001`(0xF1), `01010000`(0x50), `011000nn`(0x60〜0x63)
```

## Calculate duration

- 1秒当りのサンプリング数:
    - 1 sec / 44100 Hz = 0.00002267573696

- 1 frame 当りの長さ(1 frame は 1024 samples):
    - 0.00002267573696 * 1024 samples = 0.02321995464704 (1 frame に 0.02321秒分のデータが格納されている)

- frame が 233個あればduration は 5.41秒になる
    - 0.02321995464704 * 233 = 5.41024943276032 sec

Mac で `afinfo -r filename.aac` を実行すると、正確な duration を取得することができます。


## Link

- http://wiki.multimedia.cx/index.php?title=ADTS

