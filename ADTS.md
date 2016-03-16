## Namespace

Entity of ADTS module is located in the global.WebModule.ADTS.  
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> ADTS モジュールの実体は、global.WebModule.ADTS にあります。  
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.ADTS でもアクセス可能になります。

## API

- [ADTS.parse](#adtsparse) - ADTS+AAC バイナリデータを分解します


## ADTS.parse

ADTS.parse(**source**:Uint8Array, **cursor**:UINT32 = 0):[AACMetaDataObject](AACMetaDataObject) は、バイナリデータを受け取り、ADTS ヘッダと AAC の生データを格納した RDBs の座標を取り出し、それらをまとめた AACMetaDataObject を返します。

```js
var stream = new Uint8Array(...);
var aacMetaData = ADTS.parse(stream);

console.log( aacMetaData.duration );  // -> 5.410249433106576
```


