このエントリでは、Encoder delay について解説を試みます。

Encoder delay とは AAC ファイルの前後に必ず存在する、無音部分([Encoder Delay](https://developer.apple.com/library/prerelease/content/documentation/QuickTime/QTFF/QTFFAppenG/QTFFAppenG.html)) の事です。

AAC BitStream の frame数(ADTS+RDBs)をカウントし、次の式を使うと AAC全体の長さ(duration)を求める事ができます。

```
式: (1 / SamplingRate) * 1024 * frames
例: (1 / 44100) * 1024 * 100 = 2.321995464704秒(100フレーム)
```

上の式から得られるのは 無音部分(Encoder Delay)が含まれた状態の値なのですが、肝心の Encoder Delay に関する情報は AAC BitStream からは一切取得できません(有るのか無いのかも含めて)。

Decoder は ADTS を作成した Encoder(Muxer) が書き残した情報(恐らくはメタ情報)を探し出し、その情報を元に無音部分をカットする工程が必要となります。

- TODO: MP4 の moov/udta/meta/ilst box の iTunSMPB から得られるとの情報があります
- TODO: ts の場合はどこから?

## 準備

Audacity のジェネレータ(チャープ)を使い、50秒の徐々に周波数が高くなる波形を生成し、sin.wav として保存します。

![](https://gyazo.com/056d5c6d378283d9bba14a93e5cea2c0.png)

```sh
$ afinfo -r sin.wav

> Data format:     2 ch,  44100 Hz, 'lpcm' (0x0000000C) 16-bit little-endian signed integer
>                 no channel layout.
> audio bytes: 8820000
> audio packets: 2205000
> estimated duration: 50.000 sec
> bit rate: 1411200 bits per second
> packet size upper bound: 4
> maximum packet size: 4
> audio data file offset: 44
> optimized
> source bit depth: I16
```

[sin.wav を Mac の Finder 上で m4a に変換します。](https://www.tekrevue.com/tip/convert-encode-audio-files-mac-os-x-finder/)
コンテキストメニューから `サービス` - `選択したオーディオファイルをエンコード` を選択し表示されるポップアップで `高品質(128 kbsp 44.1KHz AAC)` を選択し `続ける` をクリックすると sin.m4a が生成されます。 

![](https://gyazo.com/3c8fdc21560f574431666907032e4898.png)

afinfo -r sin.m4a の情報を見ると duration は 50秒です。恐らくAACには無音部分(Encoder Delay)が含まれているはずですが、duration 情報からは意識的に除外されているようです。


```sh
$ afinfo -r sin.m4a

> Data format:     2 ch,  44100 Hz, 'aac ' (0x00000000) 0 bits/channel, 0 bytes/packet, 1024 frames/packet, 0 bytes/frame
> Channel layout: Stereo (L R)
> audio bytes: 666903
> audio packets: 2156
> estimated duration: 50.000 sec
> bit rate: 106571 bits per second
> packet size upper bound: 454
> maximum packet size: 454
> audio data file offset: 12288
> optimized
> audio 2205000 valid frames + 2112 priming + 632 remainder = 2207744
> source bit depth: I16
> format list:
> [ 0] format:	  2 ch,  44100 Hz, 'aac ' (0x00000000) 0 bits/channel, 0 bytes/packet, 1024 frames/packet, 0 bytes/frame
Channel layout: Stereo (L R)
```

sin.m4a の MP4 box 情報を見ると、 moov/udta/meta/ilst に iTunSMPB が存在します。

![](https://gyazo.com/eb4c4fb166d1b815d792b19bb3387441.png)


sin.m4a は、MP4コンテナに格納された aac です。 次のコマンドで 生の aac ファイル(ADTS + RawDataBlocks) を無変換で取り出す事ができます。

```sh
$ ffmpeg -i sin.m4a -vn -acodec copy sin.aac
```

取り出した sin.aac を見てみると、 無音部分(Encoder Delay)として 0.062 秒が存在しており、 duration が 50.062秒 になっています。

```sh
$ afinfo -r sin.aac

> Data format:     2 ch,  44100 Hz, 'aac ' (0x00000000) 0 bits/channel, 0 bytes/packet, 1024 frames/packet, 0 bytes/frame
> Channel layout: Stereo (L R)
> audio bytes: 681995
> audio packets: 2156
> estimated duration: 50.062 sec
> bit rate: 108983 bits per second
> packet size upper bound: 1536
> maximum packet size: 454
> audio data file offset: 0
> optimized
> format list:
> [ 0] format:	  2 ch,  44100 Hz, 'aac ' (0x00000000) 0 bits/channel, 0 bytes/packet, 1024 frames/packet, 0 bytes/frame
Channel layout: Stereo (L R)
```

