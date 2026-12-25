# File

> A tool to build custom file formats and manipulate buffers

## Installation

```sh
npm install @dldc/file
```

## Usage

```ts
import {
  readEncodedString,
  reader,
  readUint8,
  readUint16,
  seqRead,
  seqWrite,
  writeEncodedString,
  writer,
  writeUint8,
  writeUint16,
} from "@dldc/file";

const file = writer();
file.write(writeUint8, 12);
file.write(writeUint16, 3110);
file.write(writeEncodedString, "hello world");

const buffer = file.getArrayBuffer();

const file2 = reader(buffer);
const a = file2.read(readUint8); // 12
const b = file2.read(readUint16); // 3110
const c = file2.read(readEncodedString); // "hello world"
file2.readEof();

const writeBlock = seqWrite(writeUint8, writeUint16, writeEncodedString);
const readBlock = seqRead(readUint8, readUint16, readEncodedString);

const file3 = writer();
file3.write(writeBlock, [12, 3110, "hello world"]);
const [x, y, z] = reader(file3.getArrayBuffer()).read(readBlock);
```
