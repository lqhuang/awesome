# System Programming

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?theme=dark&i=linux,debian">
  <img alt="linux,debian" src="https://skillicons.dev/icons?theme=light&i=linux,debian">
</picture>

## Resources

### Links

- [gh:domargan/awesome-numa](https://github.com/domargan/awesome-numa): A community-oriented list of useful NUMA-related libraries, tools, and other resources
- [dbartolini/data-oriented-design](https://github.com/dbartolini/data-oriented-design): A curated list of data oriented design resources.
- [System and Service Manager](https://systemd.io/): systemd is a suite of basic building blocks for a Linux system. It provides a system and service manager that runs as PID 1 and starts the rest of the system.
- [gh:labex-labs/linuxjourney](https://github.com/labex-labs/linuxjourney): Courses and lesson content for linuxjourney.com <https://linuxjourney.com/>
- 🌟 [Best Paper Awards in Computer Science](https://jeffhuang.com/best_paper_awards/): Collection of best paper awards for 32 computer science conferences since 1996
- 🌟 [Linux System Call Tables by Architecture · syscall.sh](https://syscall.sh/): The Linux syscall table for 27 architectures: every system call number, argument and register, with a table per architecture, from Linux 3.3 to 7.3.
- [LLVM Weekly](https://llvmweekly.org/): a weekly newsletter covering developments in LLVM, Clang and more

### Readings

- [0xAX/linux-insides](https://github.com/0xAX/linux-insides): A little bit about a linux kernel <https://0xax.gitbooks.io/linux-insides/content/index.html>
- [brazzy/floating-point-gui.de](https://github.com/brazzy/floating-point-gui.de): Website that provides concise answers to common questions about floating-point numbers. <http://floating-point-gui.de>
  - [Chinese Trsanlation: 《关于浮点运算：作为程序员都应该了解什么？》](https://github.com/cnrv/floating-point-guide)
- [sysprog21/cpumemory-zhtw](https://github.com/sysprog21/cpumemory-zhtw): Traditional Chinese translation of "What Every Programmer Should Know About Memory" <https://sysprog21.github.io/cpumemory-zhtw>
- [Memory Deep Dive: Memory Subsystem Bandwidth](https://frankdenneman.nl/2015/02/19/memory-deep-dive-memory-subsystem-bandwidth/)
- [Introduction 2016 NUMA Deep Dive Series](https://frankdenneman.nl/2016/07/06/introduction-2016-numa-deep-dive-series/)
- [dendibakh/perf-ninja](https://github.com/dendibakh/perf-ninja): This is an online course where you can learn and master the skill of low-level performance analysis and tuning.
  - [grahamking/perf-ninja-rs](https://github.com/grahamking/perf-ninja-rs): Rust port of dendibakh/perf-ninja
- [nviennot/core-to-core-latency](https://github.com/nviennot/core-to-core-latency): Measures the latency between CPU cores
- 🌟 [The Deadlock Empire](https://deadlockempire.github.io/): Slay dragons, master concurrency!
  - An interactive programming game!
- [parallel101/simdtutor](https://github.com/parallel101/simdtutor): x86-64 SIMD 矢量优化系列教程
- [Binary Search Tree with SIMD](https://clement-jean.github.io/simd_binary_search_tree/)
- 🌟 [The Lost Art of Structure Packing](http://www.catb.org/esr/structure-packing/)
- 🌟 [Book: An Introduction to libuv](https://nikhilm.github.io/uvbook/index.html)
- 🌟 [A Universal I/O Abstraction for C++ | cor3ntin](https://cor3ntin.github.io/posts/iouring/)
  - P2052 - Making modern C++ i/o a consistent API experience from bottom to top.
  - > Sender-Receiver is genius in my opinion. It’s so damn simple people can’t see just how game changing it is: it makes possible fully deterministic, ultra high performance, extensible, composable, asynchronous standard i/o. That’s huge. No other contemporary systems programming language would have that: not Rust, not Go, not even Erlang.
  - [A Universal Async Abstraction for C++ | cor3ntin](https://cor3ntin.github.io/posts/executors/)
- [What the Hell Is a Target Triple?](https://mcyoung.xyz/2025/04/14/target-triples/)
  - > Generally, there is no "ground truth" for what a target triple is. There isn’t some standards body that assigns these names.
  - Please notice that `gcc` and `clang` have different target triple.
  - `gcc -dumpmachine` -> `x86_64-linux-gnu`
  - `clang -dumpmachine` -> `x86_64-pc-linux-gnu`
- [The Kernel in the Mind](https://www.linkedin.com/pulse/kernel-mind-moon-hee-lee-miwze/): Understanding Linux Kernel Before Code This isn’t a guide to writing kernel code. It’s an effort to understand how the Linux kernel thinks.
  - [心中的内核 - 在阅读内核代码之前先理解内核](https://cppguide.cn/pages/the-kernel-in-the-mind-contents/)
- [Latency, Throughput, and Port Usage Information](https://uops.info/index.html): This website provides more than 700,000 pages with detailed latency, throughput, and port usage data for most instructions on many recent x86 microarchitectures.
- [Memory, Cache, CPU optimization resources.md](https://gist.github.com/ocornut/cb980ea183e848685a36)
- 🌟 [Memory Management Reference](https://www.memorymanagement.org/): This is a resource for programmers and computer scientists interested in memory management and garbage collection.
- 🌟 [Low-Level Software Security for Compiler Developers](https://llsoftsec.github.io/llsoftsecbook/)
- [Glibc Heap Internals](https://www.deep-kondah.com/glibc-heap-internals/)
- ["The Unix-Haters Handbook" WWW Page](https://web.archive.org/web/20210507143515/http://homes.cs.washington.edu/~weise/unix-haters.html)
  - [Unix 痛恨者手册中文版 | FreeBSD 中文社区](https://book.bsdcn.org/wen-zhang/unix-tong-hen-zhe-shou-ce)
- [Putting the "You" in CPU](https://cpu.land/): Curious exactly what happens when you run a program on your computer? Learn how multiprocessing works, what system calls really are, how computers manage memory with hardware interrupts, and how Linux loads executables.
- [gh:corkami/pics](https://github.com/corkami/pics): File formats dissections and more...
- [Beginner's Guide to Linkers](https://www.lurklurk.org/linkers/linkers.html)
- 🌟 [ELF & Dynamic Linking (EN)](https://fmdlc.github.io/tty0/articles/linux-elf-dynamic-linking/Linux_ELF_Dynamic_linking_EN.html)
  - must read series
- 🌟 [Modern Microprocessors - A 90-Minute Guide!](https://www.lighterra.com/papers/modernmicroprocessors/): A brief, pulls-no-punches, fast-paced introduction to the main design aspects of modern processor microarchitecture.
- [gh:ianw/bottomupcs](https://github.com/ianw/bottomupcs): Bottom Up Computer Science <http://www.bottomupcs.com>
- [Dive into Systems](https://diveintosystems.org/): The Dive into Systems project develops and evaluates teaching resources specifically for introductory computer systems, computer organization, and parallel computing courses.
- [The Garbage Collection Handbook](https://gchandbook.org/index.html)
- 🌟 [Software optimization resources - Agner](https://www.agner.org/optimize/)
- [gh:ibogosavljevic/johnysswlab](https://github.com/ibogosavljevic/johnysswlab)
- 🌟 [Your executable is a SQLite database | Farid Zakaria's Blog](https://fzakaria.com/2026/08/23/your-executable-is-a-sqlite-database)
  - Fun but full of insights
- [gh:yangwenbo99/csapp-global-errata](https://github.com/yangwenbo99/csapp-global-errata): Unofficial errata for the global edition of Computer System: A Programmer's Perspective.
- [The Deadlock Empire](https://deadlockempire.github.io/): Slay dragons, learn concurrency! Play the cunning Scheduler, exploit flawed programs and defeat the armies of the Parallel Wizard.
- [Data Compression Explained](https://mattmahoney.net/dc/dce.html): This book is for the reader who wants to understand how data compression works, or who wants to write data compression software.
- [TCP Congestion Control: A Systems Approach](https://tcpcc.systemsapproach.org/): A book by Peterson, Brakmo, and Davie
- [gh:ianw/bottomupcs](https://github.com/ianw/bottomupcs): Bottom Up Computer Science <https://www.bottomupcs.com>

## Compiler

- [llvm/llvm-project](https://github.com/llvm/llvm-project): The LLVM Project is a collection of modular and reusable compiler and toolchain technologies. <http://llvm.org>
- 🌟 [vnmakarov/mir](https://github.com/vnmakarov/mir): A lightweight JIT compiler based on MIR (Medium Internal Representation) and C11 JIT compiler and interpreter based on MIR
- 🌟 [DoctorWkt/acwj](https://github.com/DoctorWkt/acwj): A Compiler Writing Journey
- [backengineering/llvm-msvc](https://github.com/backengineering/llvm-msvc): LLVM fork with explicit compatibility with MSVC 2022 features.

## Toolchains

### Linker

- [Benchmarking Wild vs Mold | David Lattimore](https://davidlattimore.github.io/posts/2026/09/18/benchmarking-wild-vs-mold.html)
- [rui314/mold](https://github.com/rui314/mold): mold: Mold: A Modern Linker 🦠
- [kubkon/bold](https://github.com/kubkon/bold): bold: the bold linker
- [davidlattimore/wild](https://github.com/davidlattimore/wild): A very fast linker for Linux

### Fuzzing

- [AFLplusplus/AFLplusplus](https://github.com/AFLplusplus/AFLplusplus): The fuzzer afl++ is afl with community patches, qemu 5.1 upgrade, collision-free coverage, enhanced laf-intel & redqueen, AFLfast++ power schedules, MOpt mutators, unicorn_mode, and a lot more! <https://aflplus.plus>
  - [rust-fuzz/afl.rs](https://github.com/rust-fuzz/afl.rs): 🐇 Fuzzing Rust code with American Fuzzy Lop <https://rust-fuzz.github.io/book/afl.html>
  - [jwilk/python-afl](https://github.com/jwilk/python-afl): American Fuzzy Lop fork server and instrumentation for pure-Python code <https://jwilk.net/software/python-afl>
- [libFuzzer – a library for coverage-guided fuzz testing. — LLVM 22.0.0git documentation](https://llvm.org/docs/LibFuzzer.html)
- [google/oss-fuzz](https://github.com/google/oss-fuzz): OSS-Fuzz - continuous fuzzing for open source software. <https://google.github.io/oss-fuzz>
- [gh:google/syzkaller](https://github.com/google/syzkaller): syzkaller is an unsupervised coverage-guided kernel fuzzer

### Tools

- [ziglang/libc-abi-tools](https://github.com/ziglang/libc-abi-tools): A repository that collects libc ABI files for multiple versions and a tool to combine them into one dataset.
- [sourceware:libabigail](https://sourceware.org/git/libabigail.git): The Git repository of the Libabigail Project
  - [libabigail: The ABI Generic Analysis and Instrumentation Library](https://sourceware.org/libabigail/)
- [PVS‑Studio is a solution to enhance code quality, security (SAST), and safety](https://pvs-studio.com/en/): A static analyzer for C, C++, C#, and Java code. Works on Windows, Linux, and macOS. Analyzes code for 32-bit, 64-bit, and ARM embedded platforms.
- [gh:bootlin/elixir](https://github.com/bootlin/elixir): The Elixir Cross Referencer
  - an interesting src viewer for low level system libs (e.g.: linux, LLVM, etc)
- 🌟 [gh:pkgconf/pkgconf](https://github.com/pkgconf/pkgconf): package compiler and linker metadata toolkit
  - [Guide to pkg-config](https://people.freedesktop.org/~dbn/pkg-config-guide.html)

### Regex

- [gruhn/regex-utils](https://github.com/gruhn/regex-utils): TypeScript library for regex equivalence, intersection, complement and other utilities that go beyond string matching. <https://gruhn.github.io/regex-utils/>
- 🌟 [gh:Bowen7/regex-vis](https://github.com/Bowen7/regex-vis): 🎨 Regex visualizer & editor <https://regex-vis.com>
- [Under the Hood: Regular Expressions](https://reindeereffect.github.io/2018/06/24/index.html)

## Memory allocator

- 🌟 [microsoft/mimalloc](https://github.com/microsoft/mimalloc): mimalloc is a compact general purpose allocator with excellent performance.
- [MaskRay/mimalloc-lite](https://github.com/MaskRay/mimalloc-lite): mimalloc is a compact general purpose allocator with excellent performance. <https://microsoft.github.io/mimalloc>
- 🌟 [microsoft/snmalloc](https://github.com/microsoft/snmalloc): Message passing based allocator
- [google/tcmalloc](https://github.com/google/tcmalloc): TCMalloc is Google's customized implementation of C's `malloc()` and C++'s `operator new` used for memory allocation within our C and C++ code. TCMalloc is a fast, multi-threaded malloc implementation.
- [foonathan/memory](https://github.com/foonathan/memory): STL compatible C++ memory allocator library using a new RawAllocator concept that is similar to an Allocator but easier to use and write. <https://memory.foonathan.net>
- [mjansson/rpmalloc](https://github.com/mjansson/rpmalloc): Public domain cross platform lock free thread caching 16-byte aligned memory allocator implemented in C
- [jemalloc/jemalloc](https://github.com/jemalloc/jemalloc):
  - [jemalloc Postmortem](https://jasone.github.io/2025/06/12/jemalloc-postmortem/): The jemalloc memory allocator was first conceived in early 2004, and hasbeen in public use for about 20 years now. Thanks to the nature of open source software licensing, `jemalloc` will remain publicly available indefinitely. But active upstream development has come to anend.
  - > So sad 🥹
  - Highlights:
    - Facebook's internal telemetry is a wonder to behold, and it is a massive boon to have performance data from myriad services informing memory allocator development. I don’t think it’s an accident that two of the fastest memory allocators of the past decade (tcmalloc and jemalloc) benefit from such data.
    - The nature of jemalloc development noticeably shifted around the time that Facebook rebranded itself as Meta. Facebook infrastructure engineering reduced investment in core technology, instead emphasizing _return_ on investment.
    - Corporate cultures shift in compliance with both external and internal pressures.
    - In above sections I mentioned several phase-specific failures, but there were some generic failures that surprised me despite a career focused on open source development.
      - As mentioned, removing Valgrind caused some bad sentiment. But the root of the problem is lack of awareness about external uses and needs.
      - Even though jemalloc development remained completely out in the open (not siloed inside Facebook), the project never grew to retain primary contributors from other organizations.
      - ... but jemalloc needed more than open development to thrive as an independent project.
- [ivmai/bdwgc](https://github.com/ivmai/bdwgc): The Boehm-Demers-Weiser conservative C/C++ Garbage Collector (bdwgc, also known as bdw-gc, boehm-gc, libgc) <https://www.hboehm.info/gc/>
- [gh:plasma-umass/Mesh](https://github.com/plasma-umass/Mesh): A memory allocator that automatically reduces the memory footprint of C/C++ applications.

## Debugger

- [cyrus-and/gdb-dashboard](https://github.com/cyrus-and/gdb-dashboard): Modular visual interface for GDB in Python
- [gh:pwndbg/pwndbg](https://github.com/pwndbg/pwndbg): Exploit Development and Reverse Engineering with GDB & LLDB Made Easy <https://pwndbg.re/>

## Performance profile / tracing

- [sharkdp/hyperfine](https://github.com/sharkdp/hyperfine): A command-line benchmarking tool
- 🌟 [andrewrk/poop](https://github.com/andrewrk/poop): Performance Optimizer Observation Platform
- [brendangregg/perf-tools](https://github.com/brendangregg/perf-tools): Performance analysis tools based on Linux perf_events (aka perf) and ftrace
- 🌟 [iovisor/bcc](https://github.com/iovisor/bcc): BCC - Tools for BPF-based Linux IO analysis, networking, monitoring, and more
- [inspektor-gadget/inspektor-gadget](https://github.com/inspektor-gadget/inspektor-gadget): The eBPF tool and systems inspection framework for Kubernetes, containers and Linux hosts. <https://www.inspektor-gadget.io>
- [koute/bytehound](https://github.com/koute/bytehound): A memory profiler for Linux.
- [rubrikinc/wachy](https://github.com/rubrikinc/wachy): A UI for eBPF-based performance debugging
- [janestreet/magic-trace](https://github.com/janestreet/magic-trace): magic-trace collects and displays high-resolution traces of what a process is doing <https://magic-trace.org>
- [Intel® VTune™ Profile](https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler.html): Use advanced sampling and profiling methods to quickly analyze code, isolate issues, and deliver performance insight on modern CPUs, GPUs, and FPGAs.
- [intel/perfmon](https://github.com/intel/perfmon): Intel Performance Monitoring Units (PMUs) <https://perfmon-events.intel.com/>
  - [andikleen/pmu-tools](https://github.com/andikleen/pmu-tools): Intel PMU profiling tools
- [KDAB/hotspot](https://github.com/KDAB/hotspot): The Linux perf GUI for performance analysis.
- [twitter/rezolus](https://github.com/twitter/rezolus): Systems performance telemetry
- [google/perfetto](https://github.com/google/perfetto): Production-grade client-side tracing, profiling, and analysis for complex software systems. <https://www.perfetto.dev>
- 🌟 [sirupsen/napkin-math](https://github.com/sirupsen/napkin-math): Techniques and numbers for estimating system's performance from first-principles <https://www.youtube.com/watch?v=IxkSlnrRFqc>
- 🌟 [namhyung/uftrace](https://github.com/namhyung/uftrace): Function graph tracer for C/C++/Rust <https://uftrace.github.io/slide>
- [masonr/yet-another-bench-script](https://github.com/masonr/yet-another-bench-script): YABS - a simple bash script to estimate Linux server performance using fio, iperf3, & Geekbench
- 🌟 [jlfwong/speedscope](https://github.com/jlfwong/speedscope): 🔬 A fast, interactive web-based viewer for performance profiles. <https://www.speedscope.app>
- [mstange/samply](https://github.com/mstange/samply): Command-line sampling profiler for macOS and Linux
- [ColinIanKing/stress-ng](https://github.com/ColinIanKing/stress-ng): This is the stress-ng upstream project git repository. stress-ng will stress test a computer system in various selectable ways. It was designed to exercise various physical subsystems of a computer as well as the various operating system kernel interfaces. <https://github.com/ColinIanKing/stress-ng>
- [bsc-mem/PROFET](https://github.com/bsc-mem/PROFET): Analytical model that quantifies the impact of the main memory on application performance and system power and energy consumption.
- [intel/pcm](https://github.com/intel/pcm): Intel® Performance Counter Monitor (Intel® PCM)
- [davidmarkclements/0x](https://github.com/davidmarkclements/0x): 🔥 single-command flamegraph profiling 🔥
- [HewlettPackard/LinuxKI](https://github.com/HewlettPackard/LinuxKI): LinuxKI Toolset (Trace-based performance analysis tool)
- [indragiek/uniprof](https://github.com/indragiek/uniprof): Universal CPU profiler designed for humans and AI agents <https://uniprof.sh>
- 🌟 [YS-L/flamelens](https://github.com/YS-L/flamelens): Flamegraph viewer in the terminal
- [microsoft/SysmonForLinux](https://github.com/microsoft/SysmonForLinux): Sysmon for Linux
- 🌟 [wolfpld/tracy](https://github.com/wolfpld/tracy): Frame profiler <https://tracy.nereid.pl/>
- 🌟 [gh:google/bloaty](https://github.com/google/bloaty): Bloaty: a size profiler for binaries
- 🌟🌟🌟 [gh:perfwiki/main](https://github.com/perfwiki/main): perf: Linux profiling with performance counters <https://perf.wiki.kernel.org>
- perf c2c
  - [C2C - False Sharing Detection in Linux Perf](https://joemario.github.io/blog/2016/09/01/c2c-blog/)
- [gh:RRZE-HPC/likwid](https://github.com/RRZE-HPC/likwid): Performance monitoring and benchmarking suite <https://hpc.fau.de/research/tools/likwid/>
- [gh:jakebailey/pprof-it](https://github.com/jakebailey/pprof-it): A handy pprof wrapper for Node.js
- [gh:jdx/tak](https://github.com/jdx/tak): Experimental: benchmark CLIs and track performance over time. Do not use.

## Linux Tuning

- [Linux Performance](https://www.brendangregg.com/linuxperf.html): Brendan Gregg's homepage
- [leandromoreira/linux-network-performance-parameters](https://github.com/leandromoreira/linux-network-performance-parameters): Learn where some of the network sysctl variables fit into the Linux/Kernel network flow. Translations: 🇷🇺 <https://github.com/leandromoreira/linux-network-performance-parameters>
- [intel/PerfSpect](https://github.com/intel/PerfSpect): system performance characterization tool based on linux perf
- [baidu/dperf](https://github.com/baidu/dperf): dperf is a DPDK based 100Gbps network performance and load testing software.
- [sysprog21/lkmpg](https://github.com/sysprog21/lkmpg): The Linux Kernel Module Programming Guide (updated for 5.0+ kernels) <https://sysprog21.github.io/lkmpg/>
- 🌟 [dendibakh/perf-book](https://github.com/dendibakh/perf-book): The book "Performance Analysis and Tuning on Modern CPU" <https://book.easyperf.net/perf_book>
- [tanelpoder/0xtools](https://github.com/tanelpoder/0xtools): 0x.Tools: X-Ray vision for Linux systems <https://tanelpoder.com/posts/xcapture-v3-alpha-ebpf-performance-analysis-with-duckdb/>
- 🌟 [dzaima/intrinsics-viewer](https://github.com/dzaima/intrinsics-viewer): x86-64, ARM, and RVV intrinsics viewer <https://dzaima.github.io/intrinsics-viewer/>
- [openSUSE/snapper](https://github.com/openSUSE/snapper): Manage filesystem snapshots and allow undo of system modifications <http://snapper.io/>
- [rfjakob/earlyoom](https://github.com/rfjakob/earlyoom): earlyoom - Early OOM Daemon for Linux
  - If you hope to disable SWAP, please at lesat enable earlyoom to let you have a good sleep.
- [facebookincubator/oomd](https://github.com/facebookincubator/oomd): A userspace out-of-memory killer
- [dev-sec/linux-baseline](https://github.com/dev-sec/linux-baseline): DevSec Linux Baseline - InSpec Profile <https://dev-sec.io/baselines/linux/>
- [zampierilucas/scx_horoscope](https://github.com/zampierilucas/scx_horoscope): Astrological CPU Scheduler

## Filesystem

- [gh:erofs](https://github.com/erofs): EROFS filesystem project.
- [gh:mhx/dwarfs](https://github.com/mhx/dwarfs): A fast high-compression read-only file system for Linux, FreeBSD, macOS and Windows
- [gh:multikernel/daxfs](https://github.com/multikernel/daxfs): Disaggregated filesystem for CXL and multikernel shared memory

## BPF

Tutorials

- [gh:libbpf/libbpf-bootstrap](https://github.com/libbpf/libbpf-bootstrap): Scaffolding for BPF application development with libbpf and BPF CO-RE
  - [Building BPF applications with libbpf-bootstrap](https://nakryiko.com/posts/libbpf-bootstrap/)
- [gh:brendangregg/bpf-perf-tools-book](https://github.com/brendangregg/bpf-perf-tools-book): Official repository for the BPF Performance Tools book
- [gh:nevermosby/linux-bpf-learning](https://github.com/nevermosby/linux-bpf-learning): learn how to use BPF/eBPF
- [gh:lizrice/ebpf-beginners](https://github.com/lizrice/ebpf-beginners): The beginner's guide to eBPF
- [gh:eunomia-bpf/bpf-developer-tutorial](https://github.com/eunomia-bpf/bpf-developer-tutorial): Learn eBPF by examples | eBPF 开发者教程与知识库：通过小工具和示例一步步学习 eBPF，包含性能、网络、安全等多种应用场景 <https://tutorial.eunomia.dev/>
- [gh:DavadDi/bpf_study](https://github.com/DavadDi/bpf_study): bpf 学习仓库
- [gh:parttimenerd/hello-ebpf](https://github.com/parttimenerd/hello-ebpf): Hello eBPF world! Hello Java world! Let's discover eBPF together and write Java user-land library along the way. <https://mostlynerdless.de/blog/tag/ebpf/>
- [xdp-project/xdp-tutorial](https://github.com/xdp-project/xdp-tutorial): XDP tutorial

Libraries & Tools

- 🌟 [eunomia-bpf/bpftime](https://github.com/eunomia-bpf/bpftime): Userspace eBPF runtime for fast Uprobe & Syscall hook & Plugins <https://eunomia.dev/bpftime/>
  - [Eunomia - Unlock the potential of eBPF](https://eunomia.dev/)
- [gh:libbpf/bpftool](https://github.com/libbpf/bpftool): Automated upstream mirror for bpftool stand-alone build.
- [gh:bpftrace/bpftrace](https://github.com/bpftrace/bpftrace): High-level tracing language for Linux <https://bpftrace.org/>
  - [`bpftrace` Cheat Sheet | Brendan Gregg](https://www.brendangregg.com/BPF/bpftrace-cheat-sheet.html)
- [Netflix/bpftop](https://github.com/Netflix/bpftop): bpftop provides a dynamic real-time view of running eBPF programs. It displays the average runtime, events per second, and estimated total CPU % for each program.
- 🌟 [bpfman/bpfman](https://github.com/bpfman/bpfman): An eBPF Manager for Linux and Kubernetes <https://bpfman.io>
- [furkanonder/DnsTrace](https://github.com/furkanonder/DnsTrace): Monitor DNS queries by host processes using eBPF!
- [bpfsnoop/bpfsnoop](https://github.com/bpfsnoop/bpfsnoop): Modernized kernel functions, kernel tracepoints and bpf progs tracing tool for the bpf era. <https://bpfsnoop.com>
- [netblue30/firejail](https://github.com/netblue30/firejail): Linux namespaces and seccomp-bpf sandbox <https://firejail.wordpress.com>
- 🪦 [foniod/redbpf](https://github.com/foniod/redbpf): Rust library for building and running BPF/eBPF modules
- [aya-rs/aya](https://github.com/aya-rs/aya): Aya is an eBPF library for the Rust programming language, built with a focus on developer experience and operability. <https://aya-rs.dev/book>
- [kunai-project/kunai](https://github.com/kunai-project/kunai): Threat-hunting tool for Linux <https://why.kunai.rocks>
- [DavidVentura/ebpf.party](https://github.com/DavidVentura/ebpf.party): Code for ebpf.party <https://ebpf.party/>
- [tw4452852/zbpf](https://github.com/tw4452852/zbpf): Writing eBPF in Zig
- [gh:pandaadir05/snoop](https://github.com/pandaadir05/snoop): A modern syscall tracer built on eBPF. Think strace, but with a real TUI, smart filters, TLS decryption, and output that's actually readable.
- [gh:immanuwell/pktz](https://github.com/immanuwell/pktz): pktz — eBPF-powered network traffic monitor — per process, per connection, live
- [gh:jfernandez/bpftop](https://github.com/jfernandez/bpftop): bpftop provides a dynamic real-time view of running eBPF programs. It displays the average runtime, events per second, and estimated total CPU % for each program. <https://bpftop.sh>
- [gh:Alan-Jowett/bpf_conformance](https://github.com/Alan-Jowett/bpf_conformance): Measures the conformance of a BPF runtime to the ISA.
- [gh:anakryiko/retsnoop](https://github.com/anakryiko/retsnoop): Investigate kernel error call stacks
  - [Tracing Linux kernel with retsnoop](https://nakryiko.com/posts/retsnoop-intro/)
- [gh:aquasecurity/btfhub](https://github.com/aquasecurity/btfhub): BTFhub, in collaboration with the BTFhub Archive repository, supplies BTF files for all published kernels that lack native support for embedded BTF. This joint effort ensures that even kernels without built-in BTF support can effectively leverage the benefits of eBPF programs, promoting compatibility across various kernel versions.

## Compression

- [gh:google/brotli](https://github.com/google/brotli): Brotli compression format
- [gh:google/snappy](https://github.com/google/snappy): A fast compressor/decompressor <https://github.com/google/snappy>
- [gh:madler/pigz](https://github.com/madler/pigz): A parallel implementation of gzip for modern multi-processor, multi-core machines. <http://zlib.net/pigz>
- [gh:Blosc/c-blosc2](https://github.com/Blosc/c-blosc2): A fast, compressed, persistent binary data store library for C. <https://www.blosc.org>
- [gh:hellobertrand/zxc](https://github.com/hellobertrand/zxc): High-performance asymmetric lossless compression. 40%+ faster decompression than LZ4 on ARM64 with better compression ratios. Optimized for Game Assets, Firmware & App Bundles.
- [gh:inikep/lzbench](https://github.com/inikep/lzbench): lzbench is an in-memory benchmark of open-source compressors
- [gh:manjaroman2/compression_algo_comparision](https://github.com/manjaroman2/compression_algo_comparision): LZTURBO vs ZSTD vs BROTLI vs LZMA vs ZPAQ
- [gh:ebiggers/libdeflate](https://github.com/ebiggers/libdeflate): Heavily optimized library for DEFLATE/zlib/gzip compression and decompression

## Misc

- 🌟 [orhun/binsider](https://github.com/orhun/binsider): Analyze ELF binaries like a boss 😼🕵️‍♂️ <https://binsider.dev/>
- [google/nsjail](https://github.com/google/nsjail): A lightweight process isolation tool that utilizes Linux namespaces, cgroups, rlimits and seccomp-bpf syscall filters, leveraging the Kafel BPF language for enhanced security. <https://nsjail.dev>
- [gh:lief-project/LIEF](https://github.com/lief-project/LIEF): LIEF - Library to Instrument Executable Formats (C++, Python, Rust) <https://lief.re>

## WASM Runtime

- [WebAssembly: Yes, but for What? - ACM Queue](https://queue.acm.org/detail.cfm?id=3746171): The keys to a successful Wasm deployment
  - Review article for WebAssembly in the first 10 years
- [wasm3/wasm3](https://github.com/wasm3/wasm3): 🚀 The fastest WebAssembly interpreter, and the most universal runtime
- 🌟 [gh:bytecodealliance/wasmtime](https://github.com/bytecodealliance/wasmtime): Standalone JIT-style runtime for WebAssembly, using Cranelift
- [wasmerio/wasmer](https://github.com/wasmerio/wasmer): 🚀 The leading WebAssembly Runtime supporting WASI and Emscripten
- [wasmerio/wasmer-python](https://github.com/wasmerio/wasmer-python): 🐍🕸 WebAssembly runtime for Python
- [pyodide/pyodide](https://github.com/pyodide/pyodide): Pyodide is a Python distribution for the browser and Node.js based on WebAssembly
- [fermyon/spin](https://github.com/fermyon/spin): Spin is an open source framework for building and running fast, secure, and composable cloud microservices with WebAssembly
- [rustwasm/wasm-pack](https://github.com/rustwasm/wasm-pack): 📦✨ your favorite rust -> wasm workflow tool! <https://rustwasm.github.io/wasm-pack>
- [lunatic-solutions/lunatic](https://github.com/lunatic-solutions/lunatic): Lunatic is an Erlang-inspired runtime for WebAssembly <https://lunatic.solutions>
- [extism/extism](https://github.com/extism/extism): Extend anything with WebAssembly. <https://extism.org>
- [Effect Handlers for WebAssembly](https://wasmfx.dev/)
- [spinkube/spin-operator](https://github.com/spinkube/spin-operator): Spin Operator is a Kubernetes operator that empowers platform engineers to deploy Spin applications as custom resources to their Kubernetes clusters <https://www.spinkube.dev/docs/spin-operator/>
- [zksecurity/wasmati](https://github.com/zksecurity/wasmati): Write low-level WebAssembly, from JavaScript
- [bytecodealliance/registry](https://github.com/bytecodealliance/registry): WebAssembly Registry (Warg)
- [topheman/webassembly-component-model-experiments](https://github.com/topheman/webassembly-component-model-experiments): WebAssembly Component Model based REPL with sandboxed multi-language plugin system - unified codebase runs in CLI (Rust) and web (TypeScript) <https://topheman.github.io/webassembly-component-model-experiments/>
- [bytecodealliance/wizer](https://github.com/bytecodealliance/wizer): The WebAssembly Pre-Initializer
- [tyoma/micro-profiler](https://github.com/tyoma/micro-profiler): Cross-platform low-footprint realtime C/C++ Profiler <https://visualstudiogallery.msdn.microsoft.com/133d5764-b32b-4ec9-8ee8-5546eca64584>
- [gh:spinframework/runtime-class-manager](https://github.com/spinframework/runtime-class-manager): A Kubernetes operator to manage Runtime Classes

### The WebAssembly Component Model

Spec: [WebAssembly/component-model](https://github.com/WebAssembly/component-model): Repository for design and specification of the Component Model

- [gh:bytecodealliance/wit-bindgen](https://github.com/bytecodealliance/wit-bindgen): A language binding generator for WebAssembly interface types
- [gh:bytecodealliance/componentize-py](https://github.com/bytecodealliance/componentize-py): No description, website, or topics provided.
- [gh:yoshuawuyts/awesome-wasm-components](https://github.com/yoshuawuyts/awesome-wasm-components): A curated list of WebAssembly Component tooling and ready-to-use components.

### Languages

- [gh:WebAssembly/wasi-sdk](https://github.com/WebAssembly/wasi-sdk): WASI-enabled WebAssembly C/C++ toolchain
- [gh:bytecodealliance/jco](https://github.com/bytecodealliance/jco): JavaScript toolchain for working with WebAssembly Components <https://bytecodealliance.github.io/jco/>
- [gh:andreiltd/componentize-qjs](https://github.com/andreiltd/componentize-qjs): Convert JavaScript to WebAssembly components using QuickJS
