# Conversion Tests

## TL;DR
I've performed some conversion tests to assess the conversion success rate of `pdf2archive` depending on the Ghostscript version used. These are the results, based on the conversion of 764 random PDF files:

| GS Version | PASS         | FAIL       | ERROR  |
|------------|--------------|------------|--------|
| 9.14       | 716 (93,72%) | 48 (6,28%) | 0 (0%) |
| 9.15       | 716 (93,72%) | 48 (6,28%) | 0 (0%) |
| 9.16       | 716 (93,72%) | 48 (6,28%) | 0 (0%) |
| 9.18       | 716 (93,72%) | 48 (6,28%) | 0 (0%) |
| 9.19       | 716 (93,72%) | 48 (6,28%) | 0 (0%) |
| 9.20       | 716 (93,72%) | 48 (6,28%) | 0 (0%) |
| 9.21       | 688 (90,05%) | 76 (9,95%) | 0 (0%) |
| 9.22       | 703 (92,02%) | 61 (7,98%) | 0 (0%) |

Only the tests related to Ghostscript versions that give at least 50% of success are shown. The meaning of the results is the following:
+ **PASS**: The resulting PDF file is a valid PDF/A-1B file.
+ **FAIL**: The resulting PDF file is not a valid PDF/A-1B file.
+ **ERROR**: An error occurred in the workflow (Ghostscript met an unrecognized option, failed to produce a PDF file, crashed, etc. or veraPDF crashed)


## Methods
All the tests were done by using `pdf2archive v0.1-1` on different GNU/Linux x86_64 machines. The Ghostscript GNU/Linux binaries from `gs v9.04`to `gs v9.22` were downloaded from the official site; the ones from `gs v8.63`to `gs v9.02` were compiled by myself. The files used for the test were randomly selected PDF files from the ArXiv. The validation was done with `veraPDF v1.8.4`.

## Details of the tests
### Test #01
#### Settings
| Setting      | Value                                                                                |
|--------------|--------------------------------------------------------------------------------------|
| Linux Kernel | 4.10.0 (x86_64)                                                                      |
| Java Version | Java(TM) SE "1.8.0_151"                                                              |
| Test Files   | 69 PDF files in [arXiv_src_1309_007](https://archive.org/details/arXiv_src_1309_007) |
#### Results
| GS Version | PASS | FAIL | ERROR |
|------------|------|------|-------|
| 8.63       | 0    | 0    | 69    |
| 8.64       | 0    | 0    | 69    |
| 8.70       | 0    | 69   | 0     |
| 8.71       | 0    | 69   | 0     |
| 9.00       | 0    | 69   | 0     |
| 9.01       | 0    | 69   | 0     |
| 9.02       | 0    | 69   | 0     |
| 9.04       | 0    | 0    | 69    |
| 9.05       | 0    | 69   | 0     |
| 9.06       | 0    | 69   | 0     |
| 9.07       | 0    | 69   | 0     |
| 9.09       | 0    | 69   | 0     |
| 9.10       | 0    | 69   | 0     |
| 9.14       | 68   | 1    | 0     |
| 9.15       | 68   | 1    | 0     |
| 9.16       | 68   | 1    | 0     |
| 9.18       | 68   | 1    | 0     |
| 9.19       | 68   | 1    | 0     |
| 9.20       | 68   | 1    | 0     |
| 9.21       | 52   | 17   | 0     |
| 9.22       | 67   | 2    | 0     |