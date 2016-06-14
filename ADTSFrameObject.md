```js
- ADTSFrameObject:  - https://github.com/uupaa/AAC.js/wiki/ADTSFrameObject
    - mpegVersion:          UINT8,              // MPEG Version. 2 (MPEG-2) or 4 (MPEG-4)
    - crcProtection:        Boolean,            // has CRC value
    - audioObjectType:      String,             // "AAC-LC"
    - samplingRate:         UINT32,             // sampling rate (Sampling frequency)
    - channels:             Number,             // 1(mono) or 2(L/R)
    - adtsFrameLength:      UINT16,             // ADTS Frame length. (= adtsHeaderLength + crcLength)
    - adtsHeaderLength:     UINT16,             // ADTS Header length. every 7
    - rawDataBlockLength:   UINT16,             // Raw Data Block length (= end - begin)
    - rawDataBlockBegin:    UINT32,             // Raw Data Block begin position
    - rawDataBlockEnd:      UINT32,             // Raw Data Block end position
    - bufferFullness:       UINT16,             // adts_buffer_fullness
    - rdbsInFrame:          UINT8,              // number_of_raw_data_blocks_in_frame
    - crcLength:            UINT8,              // CRC length (0 or 2)
    - crc1:                 UINT16,             // CRC16 value
    - crc2:                 UINT16,             // calcurate CRC16 value
    - error:                Boolean,
```