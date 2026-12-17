# Third-party notices

The [MIT License](LICENSE) covers the original software and software documentation by the TimeSeriesForecasting Team. It does not grant rights to third-party components, the manuscript, datasets, benchmark records, model weights, model derivatives, model outputs or user files. Preserve the notices in individual files. Packages installed by Python and R retain their own terms.

## Demo software and external code

The notebook bundles five univariate and thirteen multivariate Python files from the [benchmark repository](https://anonymous.4open.science/r/TimeSeriesForecasting-8ECE/) and verifies their hashes before use. These include implementations from [TFB](https://github.com/decisionintelligence/TFB) and [Time-Series-Library](https://github.com/thuml/Time-Series-Library). See the upstream MIT notices below. For the panel attention layer, see also [Informer2020](https://github.com/zhouhaoyi/Informer2020) and the [Apache License 2.0](LICENSES/Apache-2.0.txt). The N-BEATS loss utility in the full benchmark is outside the notebook's file list.

## Sample data

Selected records from the Monash Time Series Forecasting Archive by Rakshitha Godahewa, Christoph Bergmeir, Geoff Webb, Rob Hyndman and Pablo Montero-Manso are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The demo selects series, preserves observation order and values and uses a step index for CSV exports. NN5 uses the filled version and two of 111 channels.

- [M4 Hourly](https://doi.org/10.5281/zenodo.4656589), [M4 Weekly](https://doi.org/10.5281/zenodo.4656522) and [M4 Quarterly](https://doi.org/10.5281/zenodo.4656410)
- [Tourism Monthly](https://doi.org/10.5281/zenodo.4656096)
- [NN5 Daily](https://doi.org/10.5281/zenodo.4656117)

## Pretrained models

The software distribution does not include pretrained weights. If you select a foundation model, your runtime downloads it from its provider.

- [TimesFM 3.0](https://huggingface.co/google/timesfm-3.0-pytorch/blob/main/LICENSE) has separate noncommercial, non-production terms. These restrict use of its outputs and prohibit redistribution of the model and its derivatives. Review those terms before running it. The default all-method univariate selection includes TimesFM 3.0.
- [Chronos-2](https://huggingface.co/amazon/chronos-2) lists the [Apache License 2.0](LICENSES/Apache-2.0.txt).

## Upstream MIT notices

- [TFB](https://github.com/decisionintelligence/TFB/blob/master/LICENSE) — Copyright (c) 2024 Huawei Technologies Co., Ltd
- [Time-Series-Library](https://github.com/thuml/Time-Series-Library/blob/main/LICENSE) — Copyright (c) 2021 THUML @ Tsinghua University

The following MIT terms apply separately to each notice above.

```text
MIT License

Copyright (c) 2024 Huawei Technologies Co., Ltd
Copyright (c) 2021 THUML @ Tsinghua University

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
