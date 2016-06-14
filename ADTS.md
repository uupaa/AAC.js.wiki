## Namespace

Entity of ADTS module is located in the global.WebModule.ADTS.  
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> ADTS モジュールの実体は、global.WebModule.ADTS にあります。  
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.ADTS でもアクセス可能になります。

## API

- [ADTS.parse](#adtsparse) - ADTS + RawDataBlocks バイナリデータを分解します


## ADTS.parse

ADTS.parse(**source**:Uint8Array, **cursor**:UINT32 = 0):[ADTSObject](ADTSObject) は、バイナリデータを受け取り、ADTS ヘッダと AAC の生データを格納した RDBs の座標を取り出し、それらをまとめた ADTSObject を返します。

```js
var stream = new Uint8Array(...);
var adts = ADTS.parse(stream);

console.log( adts.duration );  // -> 5.410249433106576
```



