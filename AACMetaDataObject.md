```js
var AACMetaDataObject = {
    version:            UINT8,                  // MPEG Version. 2 (MPEG-2) or 4 (MPEG-4)
    profile:            String,                 // "Main" or "LC" or "SSR"
    channels:           Number,                 // 1 / 2 / 3 / 4 / 5 / 5.1 / 7.1
    duration:           Number,                 // duration.
    frameCount:         frameCount,             // frame count.
    samplingRate:       UINT32,                 // sampling rate (Sampling frequency)
    header:             ADTSHeaderObjectArray,  // ADTS header. [ADTSHeaderObject, ...]
    bufferRange:        UINT32Array,            // AAC buffer ranges. [<begin, end>, ...]
    totalBufferLength:  UINT32,                 // total buffer length.
};
```