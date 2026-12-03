# Network

## Resources

### Books

- [Uncurled](https://un.curl.dev): everything I know and learned about running and maintaining Open Source projects for three decades.
- 🌟 [bagder/http3-explained](https://github.com/bagder/http3-explained): A document describing the HTTP/3 and QUIC protocols <https://http3-explained.haxx.se>
- [beejjorgensen/bgnet](https://github.com/beejjorgensen/bgnet): Beej's Guide to Network Programming source <https://beej.us/guide/bgnet/html> <https://beej-zhtw-gitbook.netdpi.net>
  - [beejjorgensen/bgnet0](https://github.com/beejjorgensen/bgnet0): Beej's Guide to Network Concepts source
  - [rogerzhu/-bgnet0-cn](https://github.com/rogerzhu/-bgnet0-cn): Chinese version of https://github.com/beejjorgensen/bgnet0
- 🌟 [Lord of the io_uring](https://unixism.net/loti/): Welcome to Lord of the io_uring
- [syncsynchalt/illustrated-quic](https://github.com/syncsynchalt/illustrated-quic): The Illustrated QUIC Connection: Every byte explained <https://quic.xargs.org>
  - [cangSDARM/illustrate](https://github.com/cangSDARM/illustrate): illustrate QUIC, TLS 1.2, TLS 1.3, DTLS 中文翻译 <https://cangsdarm.github.io/illustrate/>
- 🌟 [gh:SystemsApproach/book](https://github.com/SystemsApproach/book): Computer Networks: A Systems Approach -- Textbook <https://book.systemsapproach.org/>
- [gh:SystemsApproach/7E](https://github.com/SystemsApproach/7E): Working draft for 7th Edition <https://7e.systemsapproach.org>

### Readings

- [https-dev/docs](https://github.com/https-dev/docs/blob/master/list-of-acme-servers.md): List of ACME Servers
- [clowwindy/Awesome-Networking](https://github.com/clowwindy/Awesome-Networking): A curated list of awesome networking libraries, resources and shiny things
- [See this page fetch itself, byte by byte, over TLS](https://subtls.pages.dev/)
- [riba2534/TCP-IP-NetworkNote](https://github.com/riba2534/TCP-IP-NetworkNote): 📘《TCP/IP 网络编程》(韩-尹圣雨)学习笔记
- 🌟🌟🌟 [carlospolop/hacktricks](https://github.com/carlospolop/hacktricks): Welcome to the page where you will find each trick/technique/whatever I have learnt in CTFs, real life apps, and reading researches and news. <http://book.hacktricks.xyz/>
- [networktocode/awesome-network-automation](https://github.com/networktocode/awesome-network-automation): Curated Awesome list about Network Automation
- [espoal/awesome-iouring](https://github.com/espoal/awesome-iouring): Delightful io_uring packages and resources
- [curl/everything-curl](https://github.com/curl/everything-curl): The book documenting the curl project, the curl tool, libcurl and more. Simply put: everything curl. <https://everything.curl.dev/>
- [Linux Network Performance Ultimate Guide | kiennt26](https://ntk148v.github.io/posts/linux-network-performance-ultimate-guide/): Author: Kien Nguyen <kiennt2609@gmail.com> A minimal Hugo theme with Tailwind CSS
- 🌟 [The world in which IPv6 was a good design - apenwarr](https://apenwarr.ca/log/20170810)
- [devanshbatham/Everything-About-DNS](https://github.com/devanshbatham/Everything-About-DNS): DNS Explained : This repo aims to explain the basics of DNS at different levels of complexity for readers with various technical backgrounds.
- 🌟 [dn42](https://dn42.dev/Home): dn42 can be used to learn networking and to connect private networks, such as hackerspaces or community networks. But above all, experimenting with routing in dn42 is fun!
- [Experimenting with TCP Congestion control – Dip Singh – Network Engineer](https://dipsingh.github.io/TCP-Congestion-Experiment/): Introduction I have always found TCP congestion control algorithms fascinating, and at the same time, I know very little about them. As an engineer working on the roads, it’s essential to understand the traffic requirement and service levels. Similarly, It’s good to understand the transport behavior riding our networks. Once in a while, I will feel guilty about it and spend time on the topic with the hope of gaining some new insights.

## Libraries

- [cloudflare/boringtun](https://github.com/cloudflare/boringtun): Userspace WireGuard® Implementation in Rust
- 🌟 [the-tcpdump-group/libpcap](https://github.com/the-tcpdump-group/libpcap): the LIBpcap interface to various kernel packet capture mechanism <https://www.tcpdump.org>
- [microsoft/snocat](https://github.com/microsoft/snocat): Streaming Network Overlay Connection Arbitration Tunnel
- [libpnet/libpnet](https://github.com/libpnet/libpnet): Cross-platform, low level networking using the Rust programming language.
- [DPDK/dpdk](https://github.com/DPDK/dpdk): Data Plane Development Kit
- [real-logic/aeron](https://github.com/real-logic/aeron): Efficient reliable UDP unicast, UDP multicast, and IPC message transport
- 🌟 [quinn-rs/quinn](https://github.com/quinn-rs/quinn): Async-friendly QUIC implementation in Rust
- [cloudflare/quiche](https://github.com/cloudflare/quiche): 🥧 Savoury implementation of the QUIC transport protocol and HTTP/3 <https://docs.quic.tech/quiche/>
- [google/quiche](https://github.com/google/quiche): QUICHE stands for QUIC, Http, Etc. It is Google's production-ready implementation of QUIC, HTTP/2, HTTP/3, and related protocols and tools. It powers Google's servers, Chromium, Envoy, and other projects. It is actively developed and maintained.
- [litespeedtech/lsquic](https://github.com/litespeedtech/lsquic): LiteSpeed QUIC and HTTP/3 Library
- [datenlord/open-rdma](https://github.com/datenlord/open-rdma): RoCE v2 hardware and software implementation
- [gh:RDMA-Rust/sideway](https://github.com/RDMA-Rust/sideway): A better wrapper for using RDMA programming APIs in Rust flavor
- [Nordix/nfqueue-loadbalancer](https://github.com/Nordix/nfqueue-loadbalancer): A load-balancer based on the NFQUEUE iptables target
- [mullvad/gotatun](https://github.com/mullvad/gotatun): Userspace WireGuard® Implementation in Rust
- 🌟 [gh:seladb/PcapPlusPlus](https://github.com/seladb/PcapPlusPlus): PcapPlusPlus is a multiplatform C++ library for capturing, parsing and crafting of network packets. It is designed to be efficient, powerful and easy to use. It provides C++ wrappers for the most popular packet processing engines such as libpcap, Npcap, WinPcap, DPDK, AF_XDP and PF_RING. <https://pcapplusplus.github.io/>
- [gh:xdp-project/xdp-tools](https://github.com/xdp-project/xdp-tools): Utilities and example programs for use with XDP

## Tools

- 🌟 [mitmproxy/mitmproxy](https://github.com/mitmproxy/mitmproxy): An interactive TLS-capable intercepting HTTP proxy for penetration testers and software developers. <https://mitmproxy.org>
- 🌟 [InterceptSuite/InterceptSuite](https://github.com/InterceptSuite/InterceptSuite): MITM proxy for TCP/TLS/DTLS/UDP traffic, with STARTTLS, IoT, Thick Client and more. <https://interceptsuite.com/>
- [jeromesegura/fiddleitm](https://github.com/jeromesegura/fiddleitm): Your Swiss Army knife to analyze malicious web traffic based on mitmproxy.- [bettercap/bettercap](https://github.com/bettercap/bettercap): The Swiss Army knife for 802.11, BLE, IPv4 and IPv6 networks reconnaissance and MITM attacks. <https://www.bettercap.org>
- [dstotijn/hetty](https://github.com/dstotijn/hetty): An HTTP toolkit for security research. <https://hetty.xyz>
- 🌟 [gojue/ecapture](https://github.com/gojue/ecapture): capture SSL/TLS text content without CA cert using eBPF. supports Linux/Android x86_64/Aarch64. <https://ecapture.cc>
- 🌟 [secdev/scapy](https://github.com/secdev/scapy): Scapy: the Python-based interactive packet manipulation program & library. Supports Python 2 & Python 3. <https://scapy.net>
- [beyondcode/expose](https://github.com/beyondcode/expose): A beautiful, fully open-source, tunneling service - written in pure PHP <https://expose.dev>
- [traviscross/mtr](https://github.com/traviscross/mtr): Official repository for mtr, a network diagnostic tool <http://www.bitwizard.nl/mtr>
- [GyulyVGC/sniffnet](https://github.com/GyulyVGC/sniffnet): Cross-platform application to monitor your network traffic with ease
- 🌟 [netsniff-ng/netsniff-ng](https://github.com/netsniff-ng/netsniff-ng): A Swiss army knife for your daily Linux network plumbing. <http://netsniff-ng.org>
- 🌟 [the-tcpdump-group/tcpdump](https://github.com/the-tcpdump-group/tcpdump): the TCPdump network dissector <https://www.tcpdump.org>
- [droe/sslsplit](https://github.com/droe/sslsplit): Transparent SSL/TLS interception <https://www.roe.ch/SSLsplit>
- [ktbyers/netmiko](https://github.com/ktbyers/netmiko): Multi-vendor library to simplify Paramiko SSH connections to network devices
- [vergoh/vnstat](https://github.com/vergoh/vnstat): vnStat - a network traffic monitor for Linux and BSD
- [Zoxc/crusader](https://github.com/Zoxc/crusader): A network bandwidth and latency tester.
- [Mellanox/sockperf](https://github.com/Mellanox/sockperf): Network Benchmarking Utility
- [allinurl/goaccess](https://github.com/allinurl/goaccess): GoAccess is a real-time web log analyzer and interactive viewer that runs in a terminal in \*nix systems or through your browser. <https://goaccess.io>
- [kevwan/tproxy](https://github.com/kevwan/tproxy): A cli tool to proxy and analyze TCP connections. <https://go-zero.dev>
- 🌟 [fujiapple852/trippy](https://github.com/fujiapple852/trippy): A network diagnostic tool <https://trippy.cli.rs>
- [Exa-Networks/exabgp](https://github.com/Exa-Networks/exabgp): The BGP swiss army knife of networking
- [stunnel/static-curl](https://github.com/stunnel/static-curl): static builds cURL with HTTP3
- [plaintextpackets/netprobe_lite](https://github.com/plaintextpackets/netprobe_lite): Simple internet performance tester written in Python
- [xykt/IPQuality](https://github.com/xykt/IPQuality): A script for IP quality detection
- [bytedance/netcap](https://github.com/bytedance/netcap): No description, website, or topics provided.
- [imsnif/bandwhich](https://github.com/imsnif/bandwhich): Terminal bandwidth utilization tool
- 🌟 [nxtrace/NTrace-core](https://github.com/nxtrace/NTrace-core): NextTrace, an open source visual route tracking CLI tool <https://www.nxtrace.org>
  - [nxtrace/nexttraceweb](https://github.com/nxtrace/nexttraceweb): MTR 风格的 NextTrace 网页 WRAPPER <https://nxtrace.github.io/nexttraceweb/>
- [nitefood/asn](https://github.com/nitefood/asn): ASN / RPKI validity / BGP stats / IPv4v6 / Prefix / URL / ASPath / Organization / IP reputation / IP geolocation / IP fingerprinting / Network recon / lookup API server / Web traceroute server
- 🌟 [hengyoush/kyanos](https://github.com/hengyoush/kyanos): Visualize the time packets spend in the kernel, watch & analyze in command line. <https://kyanos.io>
- [drk1wi/portspoof](https://github.com/drk1wi/portspoof): Portspoof <http://drk1wi.github.io/portspoof/>
- [monasticacademy/httptap](https://github.com/monasticacademy/httptap): View HTTP/HTTPS requests made by any Linux program <https://www.monasticacademy.org>
- [abhinavsingh/proxy.py](https://github.com/abhinavsingh/proxy.py): 💫 Ngrok FRP Alternative • ⚡ Fast • 🪶 Lightweight • 0️⃣ Dependency • 🔌 Pluggable • 😈 TLS interception • 🔒 DNS-over-HTTPS • 🔥 Poor Man's VPN • ⏪ Reverse & ⏩ Forward • 👮🏿 "Proxy Server" framework • 🌐 "Web Server" framework • ➵ ➶ ➷ ➠ "PubSub" framework • 👷 "Work" acceptor & executor framework <https://abhinavsingh.com/proxy-py-a-lightweight-single-file-http-proxy-server-in-python/>
- [HMBSbige/NatTypeTester](https://github.com/HMBSbige/NatTypeTester): 测试当前网络的 NAT 类型（STUN）
- 🌟 [cloudflare/ipvs](https://github.com/cloudflare/ipvs): Package ipvs allows you to manage Linux IPVS services and destinations
- [raboof/nethogs](https://github.com/raboof/nethogs): Linux 'net top' tool
- [iptraf-ng/iptraf-ng](https://github.com/iptraf-ng/iptraf-ng): IPTraf-ng is a console-based network monitoring program for Linux that displays information about IP traffic.
- [elesiuta/picosnitch](https://github.com/elesiuta/picosnitch): Monitor Network Traffic Per Executable, Beautifully Visualized <https://elesiuta.github.io/picosnitch/>
- [mikaku/Monitorix](https://github.com/mikaku/Monitorix): Monitorix is a free, open source, lightweight system monitoring tool. <https://www.monitorix.org>
- [NagiosEnterprises/nagioscore](https://github.com/NagiosEnterprises/nagioscore): Nagios Core
- [nitefood/asn](https://github.com/nitefood/asn): ASN / RPKI validity / BGP stats / IPv4v6 / Prefix / URL / ASPath / Organization / IP reputation / IP geolocation / IP fingerprinting / Network recon / lookup API server / Web traceroute server
- [jpr5/ngrep](https://github.com/jpr5/ngrep): ngrep is like GNU grep applied to the network layer. It's a PCAP-based tool that allows you to specify an extended regular or hexadecimal expression to match against data payloads of packets. It understands many kinds of protocols, including IPv4/6, TCP, UDP, ICMPv4/6, IGMP and Raw, across a wide variety of interface types, and understands BPF f… <https://github.com/jpr5/ngrep>
- [xykt/NetQuality](https://github.com/xykt/NetQuality): 网络质量检测脚本 - Network Quality Check Script
- [OWASP/Nettacker](https://github.com/OWASP/Nettacker): Automated Penetration Testing Framework - Open-Source Vulnerability Scanner - Vulnerability Management <https://owasp.org/nettacker>
- [t3l3machus/Villain](https://github.com/t3l3machus/Villain): Villain is a high level stage 0/1 C2 framework that can handle multiple reverse TCP & HoaxShell-based shells, enhance their functionality with additional features (commands, utilities) and share them among connected sibling servers (Villain instances running on different machines).
- 🌟 [frankovo/dns-benchmark-tool](https://github.com/frankovo/dns-benchmark-tool): Fast, comprehensive DNS performance testing with DNSSEC validation, DoH/DoT support, and enterprise features <https://www.buildtools.net/>
- [ycd/dstp](https://github.com/ycd/dstp): 🧪 Run common networking tests against any site.
- [paulmillr/encrypted-dns](https://github.com/paulmillr/encrypted-dns): DNS over HTTPS config profiles for iOS & macOS <https://paulmillr.com/posts/encrypted-dns/>
  - [Paul Miller — iOS 14, Big Sur and DNS over HTTPS](https://paulmillr.com/posts/encrypted-dns/): Paul Miller. I make projects which help developers to build awesome things
- [pouriyajamshidi/tcping](https://github.com/pouriyajamshidi/tcping): Ping TCP ports using tcping. Inspired by Linux's ping utility. Written in Go
- [mkirchner/tcping](https://github.com/mkirchner/tcping): Check if a desired port is reachable via TCP
- [gh:kbandla/dpkt](https://github.com/kbandla/dpkt): fast, simple packet creation / parsing, with definitions for the basic TCP/IP protocols
- [gh:dstotijn/hetty](https://github.com/dstotijn/hetty): An HTTP toolkit for security research. <https://hetty.xyz>
- [gh:Archeb/peer.as](https://github.com/Archeb/peer.as): PEER.AS — explore global BGP routing, IP prefixes, ASNs, AS_PATH, origins and peering. <https://peer.as>
- 🌟🌟🌟 [gh:cilium/pwru](https://github.com/cilium/pwru): Packet, where are you? -- eBPF-based Linux kernel networking debugger
- [gh:Alice39s/xmtr](https://github.com/Alice39s/xmtr): Meet xmtr, a better alternative to mtr. Run probes against multiple targets in parallel and export clean, easy-to-read MTR visualizations in one-click.
- 🌟 [RIR Transfer Monitor](https://db.fo/): Search IPv4, IPv6 and AS number transfers, holder history and delegation changes across AFRINIC, APNIC, ARIN, LACNIC and RIPE NCC.

### Analysis

- [nfstream/nfstream](https://github.com/nfstream/nfstream): NFStream: a Flexible Network Data Analysis Framework. <https://www.nfstream.org>
- [jpr5/ngrep](https://github.com/jpr5/ngrep): ngrep is like GNU grep applied to the network layer. It's a PCAP-based tool that allows you to specify an extended regular or hexadecimal expression to match against data payloads of packets. It understands many kinds of protocols, including IPv4/6, TCP, UDP, ICMPv4/6, IGMP and Raw, across a wide variety of interface types, and understands BPF f… <https://github.com/jpr5/ngrep>
- [pmacct/pmacct](https://github.com/pmacct/pmacct): pmacct is a small set of multi-purpose passive network monitoring tools \[NetFlow IPFIX sFlow libpcap BGP BMP RPKI IGP Streaming Telemetry\]. <http://www.pmacct.net>
- [coder/httpjail](https://github.com/coder/httpjail): Monitor and restrict HTTP/HTTPS requests from processes
  - PoC project. Quite interesting.
- 🌟 [gh:karol-broda/snitch](https://github.com/karol-broda/snitch): a prettier way to inspect network connections
- 🌟 [gh:obdev/littlesnitch-linux](https://github.com/obdev/littlesnitch-linux): Open Source components of Little Snitch for Linux
  - [Little Snitch for Linux](https://obdev.at/products/littlesnitch-linux/index.html)

### Observability

- [netenglabs/suzieq](https://github.com/netenglabs/suzieq): Using network observability to operate and design healthier networks <https://www.stardustsystems.net/suzieq>
- [batfish/batfish](https://github.com/batfish/batfish): Batfish is a network configuration analysis tool that can find bugs and guarantee the correctness of (planned or current) network configurations. It enables network engineers to rapidly and safely evolve their network, without fear of outages or security breaches. <http://www.batfish.org>
- [ivre/ivre](https://github.com/ivre/ivre): Network recon framework. Build your own, self-hosted and fully-controlled alternatives to Shodan / ZoomEye / Censys and GreyNoise, run your Passive DNS service, collect and analyse network intelligence from your sensors, and much more! <>
- [ntop/ntopng](https://github.com/ntop/ntopng): Web-based Traffic and Security Network Traffic Monitoring <http://www.ntop.org>
- [gh:ntop/nDPI](https://github.com/ntop/nDPI): Open Source Deep Packet Inspection Software Toolkit <http://www.ntop.org>
- 🌟 [akvorado/akvorado](https://github.com/akvorado/akvorado): Flow collector, enricher and visualizer <https://demo.akvorado.net>
- [oetiker/SmokePing](https://github.com/oetiker/SmokePing): The Active Monitoring System <http://www.smokeping.org>
- [zeek/zeek](https://github.com/zeek/zeek): Zeek is a powerful network analysis framework that is much different from the typical IDS you may know. <https://www.zeek.org>
- [gh:OISF/suricata](https://github.com/OISF/suricata): Suricata is a network Intrusion Detection System, Intrusion Prevention System and Network Security Monitoring engine developed by the OISF and the Suricata community. <https://suricata.io>
  - [Suricata](https://suricata.io/): Suricata is a high performance, open source network analysis and threat detection software used by most private and public organizations, and embedded by major vendors to protect their assets.
- [mdlayher/corerad](https://github.com/mdlayher/corerad): CoreRAD is an extensible and observable IPv6 Neighbor Discovery Protocol router advertisement daemon. Apache 2.0 Licensed. <https://corerad.net>
- [Orb](https://orb.net/): Understand your Internet Experience. A new app from the creators of Speedtest & Downdetector.
  - not oss project
- [LibreQoE/LibreQoS](https://github.com/LibreQoE/LibreQoS): A Quality of Experience and Smart Queue Management system for ISPs. Leverage CAKE to improve network responsiveness, enforce bandwidth plans, and reduce bufferbloat. <https://libreqos.io/>
- [gh:Kookiejarz/Auto_XDP](https://github.com/Kookiejarz/Auto_XDP): Auto-sync listening ports into XDP/nftables, preserve return traffic, keep host protection alive with fallback. Zero-config, maximum protection. <https://liuu.org/posts/ddos/>
- 📖 [gh:foru17/neko-master](https://github.com/foru17/neko-master): A modern and elegant dashboard for network traffic visualization and analysis.
  - good to learn

## SDN and network simulation

- [gitlab:nsnam/ns-3-dev](https://gitlab.com/nsnam/ns-3-dev): ns-3 development repository <https://www.nsnam.org/>
- [GNS3/gns3-server](https://github.com/GNS3/gns3-server): GNS3 server <https://gns3.com/>
- [mininet/mininet](https://github.com/mininet/mininet): Emulator for rapid prototyping of Software Defined Networks <https://mininet.org>
- [containernet/containernet](https://github.com/containernet/containernet): Mininet fork adding support for container-based (e.g. Docker) emulated hosts. <https://containernet.github.io>
- [srl-labs/containerlab](https://github.com/srl-labs/containerlab): container-based networking labs <https://containerlab.dev>

### RouterOS Automation?

- [napalm-automation/napalm](https://github.com/napalm-automation/napalm): Network Automation and Programmability Abstraction Layer with Multivendor support <https://napalm.readthedocs.io>
- [nornir-automation/nornir](https://github.com/nornir-automation/nornir): Pluggable multi-threaded framework with inventory management to help operate collections of devices <https://nornir.readthedocs.io>

## Proxy

- [mingcheng/socks5lb](https://github.com/mingcheng/socks5lb): A simple socks5 proxy load balance and transparent proxy
- [microsoft/reverse-proxy](https://github.com/microsoft/reverse-proxy): A toolkit for developing high-performance HTTP reverse proxy applications. <https://microsoft.github.io/reverse-proxy>
- [googleforgames/quilkin](https://github.com/googleforgames/quilkin): Quilkin is a non-transparent UDP proxy specifically designed for use with large scale multiplayer dedicated game server deployments, to ensure security, access control, telemetry data, metrics and more.
- [nadoo/glider](https://github.com/nadoo/glider): glider is a forward proxy with multiple protocols support, and also a dns/dhcp server with ipset management features(like dnsmasq).
- [patte/fly-tailscale-exit](https://github.com/patte/fly-tailscale-exit): Run a VPN with global exit nodes with fly.io, tailscale and github! <https://news.ycombinator.com/item?id=36064305>
- [daeuniverse/dae](https://github.com/daeuniverse/dae): A Linux high-performance transparent proxy solution based on eBPF.
- [salarcode/SmartProxy](https://github.com/salarcode/SmartProxy): Firefox/Chrome browser extension. SmartProxy will automatically enable/disable proxy for the sites you visit, based on customizable patterns. <https://addons.mozilla.org/en-US/firefox/addon/smartproxy/>
- [sigoden/proxyfor](https://github.com/sigoden/proxyfor): A lightweight proxy for capturing HTTP(S) and WS(S) traffic.
- 🌟 [xjasonlyu/tun2socks](https://github.com/xjasonlyu/tun2socks): tun2socks - powered by gVisor TCP/IP stack <https://github.com/xjasonlyu/tun2socks/wiki>
- [heiher/hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel): Tun2Socks (Linux/Android/BSD/macOS/iOS/Windows) (IPv4/IPv6/TCP/UDP)
- [doxx/darkflare](https://github.com/doxx/darkflare): DarkFlare Firewall Piercing (TCP over CDN)
- 🌟 [InterceptSuite/ProxyBridge](https://github.com/InterceptSuite/ProxyBridge): Proxifier Alternative to redirect any Windows/MacOS/Linux TCP and UDP traffic to HTTP/Socks5 proxy <https://interceptsuite.com/>
- [gh:tinyproxy/tinyproxy](https://github.com/tinyproxy/tinyproxy): tinyproxy - a light-weight HTTP/HTTPS proxy daemon for POSIX operating systems

## DNS

- [Kea DHCP](https://www.isc.org/kea/): Modern, open source DHCPv4 & DHCPv6 server
- [serverless-dns/serverless-dns](https://github.com/serverless-dns/serverless-dns): The RethinkDNS resolver that deploys to Cloudflare Workers, Deno Deploy, and Fly.io <https://rethinkdns.com/configure>
- [bluejekyll/trust-dns](https://github.com/bluejekyll/trust-dns): A Rust based DNS client, server, and resolver
- [exentriquesolutions/nip.io](https://github.com/exentriquesolutions/nip.io): Dead simple wildcard DNS for any IP Address. <https://nip.io>
  - <https://sslip.io>: `sslip.io` is a DNS service that, when queried with a hostname with an embedded IP address, returns that IP address.
  - <https://local.gd>: The easiest way to serve localhost. DNS that always resolves to 127.0.0.1.
- [Corollarium/localtls](https://github.com/Corollarium/localtls): DNS server for providing TLS to webservices on local addresses
- [ogham/dog](https://github.com/ogham/dog): A command-line DNS client. <https://dns.lookup.dog>
- [zu1k/nali](https://github.com/zu1k/nali): An offline tool for querying IP geographic information and CDN provider. 一个查询 IP 地理信息和 CDN 服务提供商的离线终端工具. <https://github.com/zu1k/nali>
- [devanshbatham/DNSleuth](https://github.com/devanshbatham/DNSleuth): DNSleuth sniffs DNS packets, i.e, allowing you to spy on the DNS queries your machine is making
- [felixonmars/dnsmasq-china-list](https://github.com/felixonmars/dnsmasq-china-list): Chinese-specific configuration to improve your favorite DNS server. Best partner for chnroutes.
- [pymumu/smartdns](https://github.com/pymumu/smartdns): A local DNS server to obtain the fastest website IP for the best Internet experience，一个本地 DNS 服务器，获取最快的网站 IP，获得最佳上网体验。
  - [mokeyish/smartdns-rs](https://github.com/mokeyish/smartdns-rs): A cross platform local DNS server (Dnsmasq like) written in rust to obtain the fastest website IP for the best Internet experience, supports DoT, DoQ, DoH, DoH3.
- [IrineSistiana/mosdns](https://github.com/IrineSistiana/mosdns): 一个 DNS 转发器
- [errantmind/faf-dns-proxy](https://github.com/errantmind/faf-dns-proxy): A DNS-over-TLS (DoT) Proxy, Engineered for Speed
- [rtr7/router7](https://github.com/rtr7/router7): router7 is a small home internet router completely written in Go. It is implemented as a gokrazy appliance. <https://router7.org>
- 🌟 [BrainicHQ/DoHSpeedTest](https://github.com/BrainicHQ/DoHSpeedTest): An intuitive web tool for real-time testing of DNS over HTTPS (DoH) server speeds directly in your browser, designed to enhance and optimize your internet browsing experience.
  - [Fastest DNS Speed Test - Find Optimal DNS Server | No Install](https://dnsspeedtest.online/): Experience the only web-based DNS Speed Test. Find the fastest DNS server for your location without any installations or downloads.
- [xxnuo/dns-benchmark](https://github.com/xxnuo/dns-benchmark): dnspy 是一个批量 DNS 服务器基准测试工具，用于本地测量全世界的 DNS 服务器的可访问性和性能。生成可视化图表。dnspy is a bulk DNS server benchmarking tool used to measure the local accessibility and performance of DNS servers worldwide. It generates visual charts. <https://bench.dash.2020818.xyz/>
- [mullvad/dns-blocklists](https://github.com/mullvad/dns-blocklists): Lists and configuration for our DNS blocking service
- [unfrl/dug](https://github.com/unfrl/dug): A global DNS propagation checker that gives pretty output. Written in dotnet core
- [gh:AdguardTeam/dnsproxy](https://github.com/AdguardTeam/dnsproxy): Simple DNS proxy with DoH, DoT, DoQ and DNSCrypt support
- [gh:DNSCrypt/EtchDNS](https://github.com/DNSCrypt/EtchDNS): A new DNS proxy designed for simplicity, security and extensibility with WebAssembly plugins. <https://etchdns.dnscrypt.info>

## Tunnel

- [anderspitman/awesome-tunneling](https://github.com/anderspitman/awesome-tunneling): List of ngrok alternatives and other ngrok-like tunneling software and services. Focus on self-hosting.
- [openziti/zrok](https://github.com/openziti/zrok): Geo-scale, next-generation sharing platform built on top of OpenZiti. <https://zrok.io>
- [ekzhang/bore](https://github.com/ekzhang/bore): 🕳 bore is a simple CLI tool for making tunnels to localhost <http://bore.pub>
- 🌟 [pgrok/pgrok](https://github.com/pgrok/pgrok): Poor man's ngrok - a multi-tenant HTTP reverse tunnel solution through SSH remote port forwarding
- [rapiz1/rathole](https://github.com/rapiz1/rathole): A lightweight and high-performance reverse proxy for NAT traversal, written in Rust. An alternative to frp and ngrok.
- [rosenpass/rosenpass](https://github.com/rosenpass/rosenpass): Rosenpass is a formally verified, post-quantum secure VPN that uses WireGuard to transport the actual data. <https://rosenpass.eu/>
- [ghostunnel/ghostunnel](https://github.com/ghostunnel/ghostunnel): A simple SSL/TLS proxy with mutual authentication for securing non-TLS services.
- [PurpleI2P/i2pd](https://github.com/PurpleI2P/i2pd): 🛡 I2P: End-to-End encrypted and anonymous Internet <https://i2pd.website>
- [amalshaji/portr](https://github.com/amalshaji/portr): Open source ngrok alternative designed for teams <https://portr.dev>
- [abhinavsingh/proxy.py](https://github.com/abhinavsingh/proxy.py): 💫 Ngrok FRP Alternative • ⚡ Fast • 🪶 Lightweight • 0️⃣ Dependency • 🔌 Pluggable • 😈 TLS interception • 🔒 DNS-over-HTTPS • 🔥 Poor Man's VPN • ⏪ Reverse & ⏩ Forward • 👮🏿 "Proxy Server" framework • 🌐 "Web Server" framework • ➵ ➶ ➷ ➠ "PubSub" framework • 👷 "Work" acceptor & executor framework <https://abhinavsingh.com/proxy-py-a-lightweight-single-file-http-proxy-server-in-python/>
- [jawj/IKEv2-setup](https://github.com/jawj/IKEv2-setup): Set up Ubuntu Server 20.04 (or 18.04) as an IKEv2 VPN server
  - Why not Algo? Feel free to use Algo instead. It has similar aims, and now configures WireGuard too.
- 🌟 [aramperes/onetun](https://github.com/aramperes/onetun): User space WireGuard port-forward in Rust
- [porech/engarde](https://github.com/porech/engarde): A go network utility to create a reliable IP tunnel over multiple connections
  - [hanleym/rengarde](https://github.com/hanleym/rengarde): A rust network utility to create a reliable IP tunnel over multiple connections
- [torilabs/ipsec-prometheus-exporter](https://github.com/torilabs/ipsec-prometheus-exporter): Prometheus exporter for strongSwan IPsec
- [SideStore/StosVPN](https://github.com/SideStore/StosVPN): A VPN that works with SideStore and StikJIT. that supports being offline and much stabler then WireGuard
- [ethack/docker-vpn](https://github.com/ethack/docker-vpn): Conveniently connect to Cisco AnyConnect or OpenVPN endpoints using a docker container
- [alebeck/boring](https://github.com/alebeck/boring): The `boring` SSH tunnel manager
- [OpenNHP/opennhp](https://github.com/OpenNHP/opennhp): A lightweight, cryptography-powered, open-source toolkit built to enforce Zero Trust security for infrastructure, applications, and data in the AI-driven world. <https://opennhp.org/>
- [yosebyte/nodepass](https://github.com/yosebyte/nodepass): A secure, efficient TCP/UDP tunneling solution that delivers fast, reliable access across network restrictions using pre-established TLS/TCP connections. <https://nodepass.eu>
- 🌟 [jpillora/chisel](https://github.com/jpillora/chisel): A fast TCP/UDP tunnel over HTTP
- 🌟 [TrustTunnel/TrustTunnel](https://github.com/TrustTunnel/TrustTunnel): Modern, fast and obfuscated VPN protocol <https://trusttunnel.org/>
- [gh:VirtusLab/sandcat](https://github.com/VirtusLab/sandcat): A Docker & dev container setup for securely running AI agents in `--dangerous` mode. All container traffic is routed through a transparent mitmproxy, enforcing network access rules and injecting secrets.
- [jingkaihe/matchlock](https://github.com/jingkaihe/matchlock): Matchlock secures AI agent workloads with a Linux-based sandbox.
- [gh:vercel-labs/portless](https://github.com/vercel-labs/portless): Replace port numbers with stable, named .localhost URLs. For humans and agents. <https://port1355.dev>
- [gh:NodePassProject/Nowhere](https://github.com/NodePassProject/Nowhere): Split-direction TLS / QUIC relay in Rust <https://nowhere.stdco.de>
- [gh:hrimfaxi/tutuicmptunnel](https://github.com/hrimfaxi/tutuicmptunnel): A BPF-based, zero-MTU-overhead UDP-to-ICMP protocol morpher for hostile networks that discriminate against UDP.
- [gh:jedisct1/dsvpn](https://github.com/jedisct1/dsvpn): A Dead Simple VPN.
  - TCP based
- [gh:jedisct1/twice](https://github.com/jedisct1/twice): A high-performance VPN.
  - UDP based

### Warp

- [rany2/warp.sh](https://github.com/rany2/warp.sh): WARP wireguard config generator in POSIX Shell
- [ViRb3/wgcf](https://github.com/ViRb3/wgcf): 🚤 Cross-platform, unofficial CLI for Cloudflare Warp
- [distillium/warp-native](https://github.com/distillium/warp-native): This script installs Cloudflare WARP in native mode via WireGuard as an interface, without using warp-cli
- [gh:ccbkkb/MicroWARP](https://github.com/ccbkkb/MicroWARP): 🚀 An 800KB RAM ultra-lightweight Cloudflare WARP SOCKS5 proxy in Docker. 仅需 800KB 内存的纯内核态 Cloudflare WARP 代理 - Docker
- [gh:Diniboy1123/usque](https://github.com/Diniboy1123/usque): Open-source reimplementation of the Cloudflare WARP client's MASQUE protocol.

### Mesh network

- [ntop/n2n](https://github.com/ntop/n2n): Peer-to-peer VPN
- [slackhq/nebula](https://github.com/slackhq/nebula): A scalable overlay networking tool with a focus on performance, simplicity and security
- 🌟 [tailscale/tailscale](https://github.com/tailscale/tailscale): The easiest, most secure way to use WireGuard and 2FA. <https://tailscale.com>
  - [tailscale/golink](https://github.com/tailscale/golink): A private shortlink service for tailnets
  - [juanfont/headscale](https://github.com/juanfont/headscale): An open source, self-hosted implementation of the Tailscale control server
  - [gurucomputing/headscale-ui](https://github.com/gurucomputing/headscale-ui): A web frontend for the headscale Tailscale-compatible coordination server
- [gravitl/netmaker](https://github.com/gravitl/netmaker): Netmaker makes networks with WireGuard. Netmaker automates fast, secure, and distributed virtual networks. <https://netmaker.io>
  - [madacluster/netmaker-terraform-provider](https://github.com/madacluster/netmaker-terraform-provider): Terraform Provider Netmaker
- 🌟 [firezone/firezone](https://github.com/firezone/firezone): WireGuard®-based VPN server and firewall <https://firezone.dev>
- Seems good, but they use a custom client cli, which wouldn't be my choice, at least.
  - [netbirdio/netbird](https://github.com/netbirdio/netbird): Connect your devices into a single secure private WireGuard®-based mesh network with SSO/MFA and simple access controls. <https://netbird.io>
    - Open issues for supporting wg client
      - [#2504 Ability to add plain wireguard clients](https://github.com/netbirdio/netbird/issues/2504)
      - [#2627 Generic Wireguard Client Configs for Universal Wireguard support](https://github.com/netbirdio/netbird/issues/2627)
  - [tonarino/innernet](https://github.com/tonarino/innernet): A private network system that uses WireGuard under the hood. <https://blog.tonari.no/introducing-innernet>
- [zerotier/ZeroTierOne](https://github.com/zerotier/ZeroTierOne): A Smart Ethernet Switch for Earth <https://zerotier.com>
- [Twingate](https://www.twingate.com/): Twingate makes Zero Trust Network Access easy to deploy, even easier to use, and always secure.
- [mudler/edgevpn](https://github.com/mudler/edgevpn): ⛵ The immutable, decentralized, statically built p2p VPN without any central server and automatic discovery! Create decentralized introspectable tunnels over p2p with shared tokens <https://mudler.github.io/edgevpn>
- [EasyTier/EasyTier](https://github.com/EasyTier/EasyTier): A simple, decentralized mesh VPN with WireGuard support. <https://easytier.cn>
- 🌟 [fosrl/pangolin](https://github.com/fosrl/pangolin): Tunneled Mesh Reverse Proxy Server with Identity and Access Control and Dashboard UI <https://docs.fossorial.io>
  - [fosrl/newt](https://github.com/fosrl/newt): A tunneling client for Pangolin <https://docs.fossorial.io>
  - [fosrl/gerbil](https://github.com/fosrl/gerbil): A simple WireGuard interface management server written in Go <https://docs.fossorial.io>

STUN / TURN / ICE

- [pradt2/always-online-stun](https://github.com/pradt2/always-online-stun): A list of publicly available STUN servers, refreshed every hour.
- [coturn/coturn](https://github.com/coturn/coturn): coturn TURN server project
- [pion/ice](https://github.com/pion/ice): A Go implementation of ICE <https://pion.ly/>
  - [pion/awesome-pion](https://github.com/pion/awesome-pion): A curated list of awesome things related to Pion <https://pion.ly/>

#### Wireguard

- Resources
  - [HarvsG/WireGuardMeshes](https://github.com/HarvsG/WireGuardMeshes): A text repo to feature-track WireGuard mesh software
  - [mikeroyal/WireGuard-Guide](https://github.com/mikeroyal/WireGuard-Guide): WireGuard Guide. Learn all about WireGuard for Networking and in the Cloud (Microsoft Azure, AWS, and Google Cloud).
  - [pirate/wireguard-docs](https://github.com/pirate/wireguard-docs): 📖 Unofficial WireGuard Documentation: Setup, Usage, Configuration, and full example setups for VPNs supporting both servers & roaming clients. <https://docs.sweeting.me/s/wireguard>
- [k4yt3x/wg-meshconf](https://github.com/k4yt3x/wg-meshconf): WireGuard full mesh configuration generator.
- [its0x08/wg-install](https://github.com/its0x08/wg-install): Wireguard auto-installer for Ubuntu, Debian, CentOS and Fedora
- [ngoduykhanh/wireguard-ui](https://github.com/ngoduykhanh/wireguard-ui): Wireguard web interface
- [donaldzou/WGDashboard](https://github.com/donaldzou/WGDashboard): Simple dashboard for WireGuard VPN written in Python & Vue.js <https://donaldzou.dev/WGDashboard-Documentation/>
- [h44z/wg-portal](https://github.com/h44z/wg-portal): WireGuard Configuration Portal with LDAP connection <https://wgportal.org/>
- [utilitywarehouse/wiresteward](https://github.com/utilitywarehouse/wiresteward): Wireguard peer manager
- [chadgeary/cloudblock](https://github.com/chadgeary/cloudblock): Cloudblock deploys secure ad-blocking and VPN for all devices. Text and video guides included! 6 supported cloud providers, plus Ubuntu and Raspberry Pi. Cloudblock deploys Wireguard VPN, Pi-Hole DNS Ad-blocking, and DNS over HTTPS in a cloud provider - or locally - using Terraform and Ansible.
- 🌟 [wg-easy/wg-easy](https://github.com/wg-easy/wg-easy): The easiest way to run WireGuard VPN + Web-based Admin UI.
- 🌟 [trailofbits/algo](https://github.com/trailofbits/algo): Set up a personal VPN in the cloud <https://blog.trailofbits.com/2016/12/12/meet-algo-the-vpn-that-works/>
- 🌟 [gitlab:Stormblest/mistborn](https://gitlab.com/cyber5k/mistborn): Mistborn is your own virtual private cloud platform and WebUI that manages self hosted services, and secures them with firewall, Wireguard VPN w/ PiHole-DNSCrypt, and IP filtering. Optional...
  - [gitlab:Stormblest/mistborn-cli](https://gitlab.com/cyber5k/mistborn-cli): Command-line interface for mistborn
- [psyhomb/wireguard-tools](https://github.com/psyhomb/wireguard-tools): Wireguard helper scripts <https://gitlab.com/psyhomb/wireguard-tools>
- watchdog (for IP)
  - [immortalwrt - wireguard_watchdog](https://github.com/immortalwrt/immortalwrt/blob/master/package/network/utils/wireguard-tools/files/wireguard_watchdog)
  - [gek64/wgwd](https://github.com/gek64/wgwd): WireGuard watchdog
  - [mattkasun/wg-watchdog.sh](https://gist.github.com/mattkasun/9a0e90d9d31b2c935d3f6d6e71dbece9)
- 🪦 [vx3r/wg-gen-web](https://github.com/vx3r/wg-gen-web): Simple Web based configuration generator for WireGuard <https://wg-gen-web-demo.127-0-0-1.fr>
- 🪦 [complexorganizations/wireguard-manager](https://github.com/complexorganizations/wireguard-manager): ✔️ WireGuard-Manager is an innovative tool designed to streamline the deployment and management of WireGuard VPNs. Emphasizing user-friendliness and security, it simplifies the complexities of VPN configuration, offering a robust yet accessible solution for both personal and professional use.
- 🪦 [perara/wg-manager](https://github.com/perara/wg-manager): A easy to use WireGuard dashboard and management tool
- 🌟🪦 [influxdata/wirey](https://github.com/influxdata/wirey): Manage local wireguard interfaces in a distributed system
- 🌟🪦 [elghazal-a/autowire](https://github.com/elghazal-a/autowire): Automatically configure Wireguard interfaces in distributed system. It supports Consul as backend.
- 🌟🪦 [seashell/drago](https://github.com/seashell/drago): ☁️ Securely connect anything with WireGuard® and manage all your networks from a single place. <https://seashell.github.io/drago>

## Online tools / Services

- [Censys](https://search.censys.io)
- [ipinfo.io](https://ipinfo.io)
- [Is using HTTP3?](https://http3.is)
- [HTTP/3 Check](https://http3check.net)
- [IPLeak.net](https://ipleak.net)
- [DSN leak test](https://www.dnsleaktest.com/)
- Surfshark DNS Leak Test
  - [What is my IP address location?](https://surfshark.com/what-is-my-ip)
  - [Check for DNS leaks](https://surfshark.com/dns-leak-test)
  - [Check for WebRTC leaks](https://surfshark.com/webrtc-leak-test)
- [Globalping](https://www.jsdelivr.com/globalping)
- 🌟 [Web Check](https://web-check.xyz/)
  - [Lissy93/web-check](https://github.com/Lissy93/web-check): 🕵️‍♂️ All-in-one OSINT tool for analysing any website
- [KeyCDN tools](https://tools.keycdn.com)
- [Tabserve](https://tabserve.dev/): A secure & fast HTTPS URL for localhost using your browser as a reverse proxy.
- [domain.glass](https://domain.glass/): DNS / WHOIS Lookup
- [IPADDRESS.COM](https://www.ipaddress.com/)
- [Pinggy](https://pinggy.io/): Public URLs for Localhost. Without downloading any binary!
- [Netify](https://www.netify.ai/): Network Intelligence - Simplified. Netify provides full transparency into what’s happening on the network. Local deep packet network monitoring coupled with cloud-based analytics to deliver exceptional, business-driven results.
- [IP Guide](https://ip.guide/): Your guide to internet numbers
  - `curl -sL ip.guide`
- [jason5ng32/MyIP](https://github.com/jason5ng32/MyIP): A better IP Toolbox. Easy to check what's your IPs, IP informations, check for DNS leaks, examine WebRTC connections, speed test, and test website availability. <https://ipcheck.ing>
- [Cloudflare Speed Test](https://speed.cloudflare.com/)
- [Fast](https://fast.com/)
- [Skk IP Test](https://ip.skk.moe/)
- [IP.SB](https://ip.sb/)
- [Is That Website Legit?](https://www.islegitsite.com/): Best security tool to check if a website is legit or potentially scam.
- 🌟 [SSL Server Test (Powered by Qualys SSL Labs)](https://www.ssllabs.com/ssltest/): A comprehensive free SSL test for your public web servers.
- [Browsing Experience Security Check](https://www.cloudflare.com/ssl/encrypted-sni/)
- [BGP View](https://bgpview.docs.apiary.io)
- [BrowserScan](https://www.browserscan.net/)
- 🌟 [hackclub/how-did-i-get-here](https://github.com/hackclub/how-did-i-get-here): A tool/website/article by @kognise about how routing on the Internet works. <https://how-did-i-get-here.net>
- [DNS Checker](https://dnschecker.org/): CHECK DNS PROPAGATION. DNS records and worldwide DNS propagation checker
- [Test if a site is blocked in China](https://www.comparitech.com/privacy-security-tools/blockedinchina/)
- [Cover Your Tracks](https://coveryourtracks.eff.org/): See how trackers view your browser. Test your browser to see how well you are protected from tracking and fingerprinting.
- [Live Proxy and VPN Detection](https://proxy.incolumitas.com/proxy_detect.html)
- [Private proxy IPv4](https://proxy-ipv4.com): Proxy for Traffic arbitrage, SMM, SEO and PPC activities
- https://iplark.com/
- [ICE Test by atec-systems](https://icetest.atec-systems.com)
- [DNS.Surf](https://dns.surf/): Exploring the Fascinating Journey of DNS Resolution Worldwide!
- [W.is Whois Lookup](https://w.is)
- [IPinfo Lite](https://ipinfo.io/lite): Access the most accurate free IP geolocation and ASN data with IPinfo Lite. Use our API or download the full database in a variety of formats.
- [Ping | Ping.Sx](https://ping.sx/ping): Ping any server from 131 global locations in parallel.
- [Check My NAT](https://www.checkmynat.com/): Online Service for NAT Type Detecting
- [dsgnr/portchecker.io](https://github.com/dsgnr/portchecker.io): portchecker.io is a free online utility to check the port status of a given hostname or IP address. <https://portchecker.io>
- [WebBrowserTools](https://webbrowsertools.com/): The community of open-source projects to help improve the privacy and security of your online appearance
- [qvis: tools and visualizations for QUIC and HTTP/3](https://qvis.quictools.info/#/files): no description found
- [RDAP Whois Query Tool - Domain, IP & ASN Lookup](https://rdap.ss/): Free RDAP-based WHOIS lookup tool for domains, IPv4, IPv6 addresses, and ASN numbers. Fast, accurate, and privacy-focused domain information.
- [GreyNoise IP Check](https://check.labs.greynoise.io/): Check if your IP address has been observed by GreyNoise sensors. Instantly detect malicious activity, compromised devices, and security threats affecting your network.
- [Net.Coffee](https://ip.net.coffee/): 查询本机 IP 地址及归属地，测试 VPN 和代理的分流规则是否生效。
- [DNS Gurus](https://dnsgurus.com/): Free DNS lookup tool to check DNS records for any domain. View A, AAAA, MX, TXT, NS, SOA, CNAME records and more. Fast and reliable DNS checker.
- [Network Test · 网络延迟与速度测试](https://nt.u1.pw/): 一个用于测试网络延迟与下载速度的前端工具。
- snippets with speed.cloudfalre.com
  - `curl -o /dev/null https://speed.cloudflare.com/__down\?bytes=100000000000000 -e speed.cloudflare.com`
  - `curl.exe https://speed.cloudflare.com/__down\?bytes=100000000000000 -e speed.cloudflare.com`
- [Instant Domain Reputation Lookup | Identify Risky Domains](https://www.ipqualityscore.com/domain-reputation/): Perform a free domain reputation test to detect suspicious or compromised domains and access powerful risk insights with IPQS domain reputation API.
- [Ping, mtr, dig, TCP port check and real time BGP looking glass from multiple locations](https://ping.pe/): The Best Ping+MTR combination Ever, plus TCP port checker and DNS diagnostics with dig, plus real time BGP looking glass from multiple locations.
- 🌟 [NetworksDB IP Intelligence, Company to IP, IP address owners, Reverse Whois + DNS, free tools & API](https://networksdb.io/): The free tools below allow to find IP addresses and domains owned by companies and organisations. Mass reverse DNS, reverse Whois, lists of registered domains.
