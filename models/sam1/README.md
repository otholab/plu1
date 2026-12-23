# PLU1 akıllı seçim dosyaları

PLU1 bu dosyaları ilk kullanımda bir kez indirir ve SHA-256 ile doğrular. Silmeyin ve değiştirmeyin.

- `encoder.onnx`: MobileSAM görüntü kodlayıcı, Apache-2.0
- `decoder.onnx`: Segment Anything maske çözücü (Meta AI), Apache-2.0
- `ort.wasm`: ONNX Runtime Web 1.20.1, Copyright (c) Microsoft Corporation, MIT

İlk iki dosya değiştirilmeden `@geti-ui/smart-tools` 1.7.1 (Apache-2.0) paketinden alınmıştır. Apache-2.0 metni: `LICENSE-APACHE-2.0.txt`.

## MIT License (ONNX Runtime)

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
