# Third-party notices

The [MIT License](LICENSE) covers the original software and software documentation by the TimeSeriesForecasting Team. It does not grant rights to third-party components, the manuscript, datasets, benchmark records, model weights, model derivatives, model outputs or user files. Preserve the notices in individual files. Packages installed by Python and R retain their own terms.

## Benchmark source

The project builds on [TFB](https://github.com/decisionintelligence/TFB), including benchmark infrastructure, configurations and experiment scripts. Baselines in `ts_benchmark/baselines/time_series_library/` and `dl_library/` contain implementations or adaptations from [Time-Series-Library](https://github.com/thuml/Time-Series-Library) and [iTransformer](https://github.com/thuml/iTransformer). The MIT notices below apply to their respective portions. Individual files can have different terms.

- `ts_benchmark/baselines/time_series_library/utils/losses.py` contains [N-BEATS](https://github.com/ServiceNow/N-BEATS) utility code, copyright 2020 Element AI Inc. Its header specifies [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Commercial use requires separate permission. This file is outside the team's MIT grant.
- `ts_benchmark/baselines/time_series_library/utils/timefeatures.py` includes time features from [GluonTS](https://github.com/awslabs/gluonts), copyright 2018 Amazon.com, Inc. or its affiliates, under the [Apache License 2.0](LICENSES/Apache-2.0.txt).
- `ts_benchmark/baselines/dl_library/layers/SelfAttention_Family.py` includes attention implementations adapted from [FlashAttention-PyTorch](https://github.com/shreyansh26/FlashAttention-PyTorch) (MIT) and [Informer2020](https://github.com/zhouhaoyi/Informer2020) ([Apache License 2.0](LICENSES/Apache-2.0.txt)).

## Data and research materials

The sample at `characteristics_extractor/Demo dataset/m4_hourly_dataset_11.csv` is series T11 from [M4 Hourly](https://doi.org/10.5281/zenodo.4656589), Monash Time Series Forecasting Archive, Rakshitha Godahewa, Christoph Bergmeir, Geoff Webb, Rob Hyndman and Pablo Montero-Manso, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It is reformatted as a TFB long table. Refer to the respective providers for any other datasets. The manuscript and analysis inputs and results have no software license grant.

## Pretrained models

The software distribution does not include pretrained weights. If you select a foundation model, your runtime downloads it from its provider.

- [TimesFM 3.0](https://huggingface.co/google/timesfm-3.0-pytorch/blob/main/LICENSE) has separate noncommercial, non-production terms. These restrict use of its outputs and prohibit redistribution of the model and its derivatives. Review those terms before running it. The default all-method univariate selection includes TimesFM 3.0.
- [Chronos-2](https://huggingface.co/amazon/chronos-2) lists the [Apache License 2.0](LICENSES/Apache-2.0.txt).

## Upstream MIT notices

- [TFB](https://github.com/decisionintelligence/TFB/blob/master/LICENSE) — Copyright (c) 2024 Huawei Technologies Co., Ltd
- [Time-Series-Library](https://github.com/thuml/Time-Series-Library/blob/main/LICENSE) — Copyright (c) 2021 THUML @ Tsinghua University
- [iTransformer](https://github.com/thuml/iTransformer/blob/main/LICENSE) — Copyright (c) 2022 THUML @ Tsinghua University
- [FlashAttention-PyTorch](https://github.com/shreyansh26/FlashAttention-PyTorch/blob/master/LICENSE) — Copyright (c) 2023 Shreyansh Singh

The following MIT terms apply separately to each notice above.

```text
MIT License

Copyright (c) 2024 Huawei Technologies Co., Ltd
Copyright (c) 2021 THUML @ Tsinghua University
Copyright (c) 2022 THUML @ Tsinghua University
Copyright (c) 2023 Shreyansh Singh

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
