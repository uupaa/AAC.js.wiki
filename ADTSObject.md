```js
- ADTSObject
    - duration:             Number,                 // duration.
    - durationString:       String,                 // "(1 / samplingRate) * samples * frameCount)"
    - frames:               [ADTSFrameObjectArray](ADTSFrameObjectArray),   // [ADTSFrameObject, ...]
    - rawDataBlocks:        UINT32Array,            // Raw Data Block position pairs. [<ADTSFrame[0].rawDataBlockBegin, ADTSFrame[0].rawDataBlockEnd>, ...]
    - headerBytes:          UINT32,                 // Total ADTS Header bytes
    - bodyBytes:            UINT32,                 // Total ADTS Raw Data Block bytes
    - errorBytes:           UINT32,                 //
    - contamination:        Boolean,                // difference between the latest properties.

```