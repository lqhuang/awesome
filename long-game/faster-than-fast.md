# Every speed optimization counts

`fffdn` - faster than fast foundation 🤔

Daniel Lemire is dominating this field 😄.

## Reading

- [Optimization adventures: making a parallel Rust workload even faster with data-oriented design (and other tricks) | Blog | Guillaume Endignoux](https://gendignoux.com/blog/2024/12/02/rust-data-oriented-design.html): This post is the second part of my adventures to optimize a Rust workload running on multiple threads.In the first post, I explored how the rayon parallelism framework works, and explained how I designed a faster replacement for my use case.
- [Performance Speed Limits | Performance Matters](https://travisdowns.github.io/blog/2019/06/11/speed-limits.html): A laundry list of speed limits that your code can’t exceed.
- [penberg/awesome-low-latency](https://github.com/penberg/awesome-low-latency): Patterns and resources of low latency programming.
- [Is Parallel Programming Hard, And, If So, What Can You Do About It?](https://mirrors.edge.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.html)
<!-- - [gh:raygervais/awesome-blazingly-fast](https://github.com/raygervais/awesome-blazingly-fast): A (satire) awesome list which lists all projects which are described as `blazingly fast` -->

## Algorithmica

- [algorithmica-org/algorithmica](https://github.com/algorithmica-org/algorithmica): A computer science textbook <https://algorithmica.org/>
- [sslotin/amh-code](https://github.com/sslotin/amh-code): Complete implementations from "Algorithms for Modern Hardware" <https://en.algorithmica.org/hpc>
- [djiangtw/data-structures-in-practice-public](https://github.com/djiangtw/data-structures-in-practice-public): A hardware-aware guide to data structures for system software engineers.

## GOAT

- [google/nsync](https://github.com/google/nsync): nsync is a C library that exports various synchronization primitives, such as mutexes
- [gh:Cyan4973/xxHash](https://github.com/Cyan4973/xxHash): Extremely fast non-cryptographic hash algorithm <http://www.xxhash.com/>
  - [gh:desmondyeung/scala-hashing](https://github.com/desmondyeung/scala-hashing): Fast non-cryptographic hash functions for Scala
  - [gh:pioner92/react-native-xxhash](https://github.com/pioner92/react-native-xxhash): 💪 A high-performance React Native library for generating xxHash hashes using C++ and JSI
  - [gh:ktrongnhan/xxhash-addon](https://github.com/ktrongnhan/xxhash-addon): Yet another xxhash addon for Node.js which can be x50 times faster than crypto MD5
  - [gh:OpenHFT/Zero-Allocation-Hashing](https://github.com/OpenHFT/Zero-Allocation-Hashing): Zero-allocation hashing for Java
  - [gh:redspah/xxhash_cpp](https://github.com/redspah/xxhash_cpp): Port of the xxhash library to C++17.
  - [gh:ifduyue/python-xxhash](https://github.com/ifduyue/python-xxhash): Python Binding for xxHash <https://pypi.org/project/xxhash/>
- [gh:XiangpengHao/bbtree](https://github.com/XiangpengHao/bbtree): Fastest concurrent ordered map <https://bbtree.xiangpeng.systems>

## json

simdjson family

> On-Demand parser (DOM based parser)
>
> there also another approach called schema-based parser

- [simdjson/simdjson](https://github.com/simdjson/simdjson): Parsing gigabytes of JSON per second : used by Facebook/Meta Velox, the Node.js runtime, ClickHouse, WatermelonDB, Apache Doris, Milvus, StarRocks <https://simdjson.org>
- [simd-lite/simd-json](https://github.com/simd-lite/simd-json): Rust port of simdjson
- [TkTech/pysimdjson](https://github.com/TkTech/pysimdjson): Python bindings for the simdjson project. <https://pysimdjson.tkte.ch>
- [plokhotnyuk/jsoniter-scala](https://github.com/plokhotnyuk/jsoniter-scala): Scala macros for compile-time generation of safe and ultra-fast JSON codecs

sourcemeta

- [sourcemeta/jsonbinpack](https://github.com/sourcemeta/jsonbinpack): A binary JSON serialization format based on JSON Schema 2020-12 with a strong focus on space-efficiency <https://jsonbinpack.sourcemeta.com/>
- [sourcemeta/blaze](https://github.com/sourcemeta/blaze): The ultra high-performance JSON Schema validator, providing validation in the nano-second range, along with perfect compliance scores. Supports Draft 4, Draft 6, Draft 7, 2019-09 and 2020-12 <http://blaze.sourcemeta.com/>
- [sourcemeta/jsontoolkit](https://github.com/sourcemeta/jsontoolkit): A swiss-army knife for expressive JSON programming in modern C++. Covers JSON, JSON Pointer, JSONL, and JSON Schema <https://jsontoolkit.sourcemeta.com/>

yyjson

- [ibireme/yyjson](https://github.com/ibireme/yyjson): The fastest JSON library in C <https://ibireme.github.io/yyjson/doc/doxygen/html/>
  - [TkTech/py_yyjson](https://github.com/TkTech/py_yyjson): Fast and flexible Python JSON parsing (and manipulation!) built on the excellent yyjson project. <http://tkte.ch/py_yyjson/>

???

- [gh:AutomataLab/cuJSON](https://github.com/AutomataLab/cuJSON): cuJSON: A Highly Parallel JSON Parser for GPUs
- [gh:Brooooooklyn/metal-json](https://github.com/Brooooooklyn/metal-json): JSON parsing on the Apple Silicon GPU.

## UTF

- [simdutf/simdutf](https://github.com/simdutf/simdutf): Unicode routines (UTF8, UTF16, UTF32) and Base64: billions of characters per second using SSE2, AVX2, NEON, AVX-512, RISC-V Vector Extension. Part of Node.js, WebKit/Safari, Ladybird, Cloudflare Workers and Bun. <https://simdutf.github.io/simdutf/>
- [ashvardanian/StringWars](https://github.com/ashvardanian/StringWars): Comparing performance-oriented string-processing libraries for substring search, multi-pattern matching, hashing, edit-distances, sketching, and sorting across CPUs and GPUs in Rust 🦀 and Python 🐍 <https://ashvardanian.com/posts/stringwars-on-gpus/>
- [soasis/text](https://github.com/soasis/text): A spicy text library for C++ that has the explicit goal of enabling the entire ecosystem to share in proper forward progress towards a bright Unicode future. <https://ztdtext.readthedocs.io/en/latest/>

## Strings

- [dtolnay/ryu](https://github.com/dtolnay/ryu): Fast floating point to string conversion
- [jk-jeon/dragonbox](https://github.com/jk-jeon/dragonbox): Reference implementation of Dragonbox in C++
- [vitaut/zmij](https://github.com/vitaut/zmij): A double-to-string conversion algorithm based on Schubfach
  - [Faster double-to-string conversion](https://vitaut.net/posts/2025/faster-dtoa/)
- [xjb714/xjb](https://github.com/xjb714/xjb): fast float to string algorithm.
- [gh:kolemannix/ffc.h](https://github.com/kolemannix/ffc.h): Single-header c99 accelerated float/double parsing. Port of the fast_float library.
  - Daniel Lemire says it is the fastest float parser nowadays.
- [gh:google/double-conversion](https://github.com/google/double-conversion): Efficient binary-decimal and decimal-binary conversion routines for IEEE doubles.

## Speed up Python

- [MagicStack/httptools](https://github.com/MagicStack/httptools): Fast HTTP parser
- [TkTech/can_ada](https://github.com/TkTech/can_ada): Python bindings for Ada, a fast and spec-compliant URL parser.
- [google/re2](https://github.com/google/re2): RE2 is a fast, safe, thread-friendly alternative to backtracking regular expression engines like those used in PCRE, Perl, and Python. It is a C++ library.
  - [PyPI: google-re2](https://pypi.org/project/google-re2/)
- [Ezibenroc/PyRoaringBitMap](https://github.com/Ezibenroc/PyRoaringBitMap): Python library for handling efficiently sorted integer sets.
- [glitzflitz/pyxorfilter](https://github.com/glitzflitz/pyxorfilter): Python bindings for xorfilter(faster and smaller than bloom and cuckoo filters)
- [gh:lemire/fastconstmap](https://github.com/lemire/fastconstmap): Fast, immutable, compact map from strings to 64-bit integers — for Python. <https://pypi.org/project/fastconstmap/>
- [gh:lemire/fastrand](https://github.com/lemire/fastrand): Fast random number generation in an interval in Python: Up to 10x faster than random.randint.

## Numerical

- 🌟 [fastfloat/fast_float](https://github.com/fastfloat/fast_float): Fast and exact implementation of the C++ from_chars functions for number types: 4x to 10x faster than strtod, part of GCC 12 and WebKit/Safari
  - [aldanor/fast-float-rust](https://github.com/aldanor/fast-float-rust): Super-fast float parser in Rust (now part of Rust core) <https://docs.rs/fast-float>
- [fast-pack/FastPFOR](https://github.com/fast-pack/FastPFOR): The FastPFOR C++ library: Fast integer compression
- [fast-pack/JavaFastPFOR](https://github.com/fast-pack/JavaFastPFOR): A simple integer compression library in Java
- [gh:lemire/fastrange](https://github.com/lemire/fastrange): A fast alternative to the modulo reduction

## Rapids AI

- [cupy/cupy](https://github.com/cupy/cupy): NumPy & SciPy for GPU <https://cupy.dev>
  - [nv-legate/cupynumeric](https://github.com/nv-legate/cupynumeric): An Aspiring Drop-In Replacement for NumPy at Scale <https://docs.nvidia.com/cupynumeric>
- [rapidsai/cudf](https://github.com/rapidsai/cudf): cuDF - GPU DataFrame Library <http://rapids.ai>
- [rapidsai/cuml](https://github.com/rapidsai/cuml): cuML - RAPIDS Machine Learning Library
- [rapidsai/cugraph](https://github.com/rapidsai/cugraph): cuGraph - RAPIDS Graph Analytics Library
  - [rapidsai/nx-cugraph](https://github.com/rapidsai/nx-cugraph): GPU Accelerated Backend for NetworkX
- [rapidsai/cucim](https://github.com/rapidsai/cucim): cuCIM - RAPIDS GPU-accelerated image processing library <https://docs.rapids.ai/api/cucim/stable/>
- [rapidsai/cuvs](https://github.com/rapidsai/cuvs): cuVS - a library for vector search and clustering on the GPU <https://rapids.ai>
- [rapidsai/devcontainers](https://github.com/rapidsai/devcontainers): This repository contains features and workflows for building development containers to support local dev and CI for NVIDIA RAPIDS, CCCL, and Legate.
- [rapidsai/cuxfilter](https://github.com/rapidsai/cuxfilter): GPU accelerated cross filtering with cuDF. <https://docs.rapids.ai/api/cuxfilter/stable/>
