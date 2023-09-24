**All text translated by ChatGPT**

<div align="center">
    <h1>Generator</h1>
</div>

[![version](https://img.shields.io/badge/version-v0.2.0-blue)](https://github.com/ChuTian-SCPC/problem_tool)
[![license](https://img.shields.io/badge/license-MIT-green)](https://github.com/ChuTian-SCPC/problem_tool/blob/main/LICENSE)

[中文文档](CN_Home)

[English Wiki](EN_Home)

## What is Generator

Generator is a utility library for problem generation based on the testlib.h library. (Of course, its functionality is not limited to data generation anymore.)

[testlib.h](https://github.com/MikeMirzayanov/testlib) is a Codeforces problem generation utility.

Generator can easily generate test data.

Generator can easily perform local testing with built-in checkers commonly found in testlib.

## How to Use Generator

Requires support for C++11, Python 3. The command `python` should be available locally (on Windows).

Place `testlib.h`, `generator.h`, and the `checker` folder in the same directory. They can be placed in either the **standard library location** or the **working directory**.

## Open Source License

MIT License

## Features Implemented

**Since all tests were conducted on Windows, there may be more issues on Linux.**

- [x] Basic data generation functions

- [x] Generating multiple sets of input and output data

- [ ] Local testing

  - [x] For Windows

  - [ ] For Linux

- [ ] Tree and graph generation functions
