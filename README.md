
 <p align="center">
  &nbsp;&nbsp;
  <br> All donations are welcome and any amount of money will help me to maintain this project 🥰 
</p> 

## Repository moved

> The original GitHub account `zoonderkins` was suspended by GitHub, so `github.com/zoonderkins/blahdns` is no longer reachable.
> This project is now maintained at [github.com/fun-ed/blahdns](https://github.com/fun-ed/blahdns), re-published with the full commit history.
> Issues, gists, and stars from the old account could not be migrated.
>
> 原 GitHub 帳號 `zoonderkins` 遭 GitHub 停權，原 repo 已無法存取；本專案改由 `fun-ed` 帳號重新公開，並保留完整 commit 歷史。舊帳號的 issues、gists 與 stars 無法搬移。

## Announcements

* `.eth` names work again through our own ENS gateway (plain HTTP only, e.g. http://matoken.eth/; [setup guide](client-conf/eth.md)), and the Alfis TLDs are now resolved by our own Alfis node. (2026/10/14)
* Japan, Switzerland and Finland servers were discontinued on 2024-07-15; their old configs are in [Archived/legacy-servers](Archived/legacy-servers/README.md).
* DNS-over-HTTPS accepts POST requests only (RFC 8484 wire format). DNS-over-TLS is served on port 853 only. (2026/10/14)
* Our DNS service has been blocked due to Taiwan RPZ policy
* We had migrated SSL CA from Buypass GO to Google CA. (2025/09/27)
* We had migrated DNS Stack to Knot-resolver + dnsdist
* Beta support `alfis.name` tld. `.anon, .btn, .conf, .index, .merch, .mirror, .mob, .screen, .srv, .ygg`
* Old announcements were kept in issue #36 on the suspended `zoonderkins/blahdns` repository and are no longer available.


## Our features

* Block Trackers, Ads, Malwares, Phishing
* No ECS, DNSSEC ready, No logs, OpenNIC, Eth TLD, Yggdrasil 
* Support http://matoken.eth/ | http://mesh.ygg/ | http://i2pd.ygg/ | http://blahdns.oss/ | https://i❤.ws/
* BlahDNS status: [Status Page](https://stats.blahdns.com)


## How to setup / config DoH DoT Dnscrypt 👇
Config: [HERE for more details](https://github.com/fun-ed/blahdns/tree/master/server-conf)


## Server architecture

Both public resolvers (Germany and Singapore) run the following stack. The four-provider security policy has been active since 2026-12-28.

```mermaid
flowchart LR
  C[Client] -->|DoT 853/tcp| DD[dnsdist<br/>Lua config]
  C -->|DoH HTTP/2 443/tcp<br/>DoH HTTP/3 443/udp| DD
  C -->|DoQ 784/udp| DD
  C -->|DNS over DTLS 853/udp| RD[RouteDNS]
  C -->|DNSCrypt v2 8443 tcp/udp| ED[encrypted-dns-server]
  DD --> F[Filtering layer<br/>blocklists + allowlists]
  RD --> F
  ED --> F
  F -->|Pass| P[RouteDNS security policy]
  P -->|Independent reference| K[Knot Resolver]
  P -->|Authenticated DoT| S[Security DNS providers]
  K -->|recursion + DNSSEC| ICANN[(ICANN DNS)]
  K --> ON[OpenNIC TLDs]
  K --> AL[Alfis TLDs<br/>.ygg .anon ...]
  K --> ETH[.eth<br/>BlahDNS ENS gateway]
```

| Layer | Software | What it does |
|---|---|---|
| Encrypted frontends | [dnsdist](https://dnsdist.org/) (Lua config) | DNS-over-TLS on 853/tcp, DNS-over-HTTPS on 443 (HTTP/2 and HTTP/3, POST only), DNS-over-QUIC on 784/udp. Drops ANY and CHAOS queries, per-client rate limits, packet cache |
| | [RouteDNS](https://github.com/folbricht/routedns) | DNS over DTLS on 853/udp |
| | [encrypted-dns-server](https://github.com/DNSCrypt/encrypted-dns-server) | DNSCrypt v2 on 8443 tcp/udp |
| Filtering layer | blocklists + allowlists | Blocks trackers, ads, malware and phishing using the lists in [hosts/source.txt](hosts/source.txt) plus our own black/whitelists. Blocked names answer `0.0.0.0` / `::`. No query log |
| Security policy | [RouteDNS](https://github.com/folbricht/routedns) | Four independent security DNS providers. Any confirmed security block wins. All four must agree with the independent reference before a normal answer is returned. Uncertain responses return SERVFAIL |
| Recursive resolver | [Knot Resolver](https://github.com/CZ-NIC/knot-resolver) | Independent recursion with DNSSEC validation, no ECS. Special zones below |

Special zones in the resolver:

* **OpenNIC TLDs** (`.oss`, `.geek`, ...): forwarded to OpenNIC.
* **Alfis TLDs** (`.anon .btn .conf .index .merch .mirror .mob .screen .srv .ygg`): resolved by our own [Alfis](https://github.com/Revertron/Alfis) node (blockchain DNS) in Germany; the Singapore resolver forwards these TLDs to Germany over DNS-over-TLS. These names are not DNSSEC-signed. Example: http://mesh.ygg/ (needs a [Yggdrasil](client-conf/yggdrasil.md) connection to open the site).
* **`.eth` (ENS)**: every `.eth` name resolves (A/AAAA only) to the BlahDNS ENS gateway. The gateway reads the name's ENS content hash from Ethereum and serves the IPFS site over **plain HTTP only**: no public CA issues certificates for `.eth`, so `https://<name>.eth` is refused, and there is no HTTPS mirror under `blahdns.com`. Built on eth.limo's open-source [dweb-proxy-api](https://github.com/ethlimo/dweb-proxy-api) and IPFS [Rainbow](https://github.com/ipfs/rainbow). Example: http://matoken.eth/. Browser setup: [client-conf/eth.md](client-conf/eth.md).

The DoT, DoH and DoQ endpoints are also reachable over the [Yggdrasil network](client-conf/yggdrasil.md).

### Proposed architecture for lower resource use

This design is under evaluation. The filtering layer checks local rules first. RouteDNS uses one security DNS provider in the normal path, with bounded failover on errors and independent Knot Resolver validation when a response is ambiguous.

```mermaid
flowchart TD
  C[Client] -->|DoT, DoH, DoQ| D[dnsdist: rate limit and packet cache]
  C -->|DTLS| DT[RouteDNS DTLS]
  C -->|DNSCrypt| DC[encrypted-dns-server]
  D -->|Rate limited| L[Drop or REFUSED]
  D -->|Cache hit| R[DNS response]
  D -->|Cache miss| F[Filtering layer]
  DT --> F
  DC --> F
  F -->|Local block| B[Policy block]
  F -->|Pass| P[RouteDNS]
  P -->|Local or special zone| K[Knot Resolver]
  K -->|Local or validated answer| R
  P -->|Public name| S[Primary security DNS]
  S --> V{Response classification}
  V -->|Valid answer| R
  V -->|Confirmed security block| B
  V -->|DNSSEC failure| E[SERVFAIL]
  V -->|Timeout or SERVFAIL| A[Alternative security DNS]
  V -->|Ambiguous negative or empty answer| Q[Independent Knot validation]
  A --> T{Final classification}
  Q --> T
  T -->|Valid answer| R
  T -->|Confirmed security block| B
  T -->|Unresolved| E
```

A valid DNS negative response is distinct from a security block. A timeout, SERVFAIL, or unexplained empty response triggers bounded recovery. DNSSEC validation failures remain SERVFAIL. The proposed design reduces upstream queries in the normal path, with less coverage than checking all four providers on every uncached query.

## Config file / Client
* Collection of blocklist use in BlahDNS: [Source](https://github.com/fun-ed/blahdns/raw/master/hosts/source.txt) 
* Yggdrasil IPv6 Network: [Setup guide](https://github.com/fun-ed/blahdns/blob/master/client-conf/yggdrasil.md)
* `.eth` (ENS) sites: [Setup guide](https://github.com/fun-ed/blahdns/blob/master/client-conf/eth.md)
* Android DoH/DoT: [Nebulo App](https://play.google.com/store/apps/details?id=com.frostnerd.smokescreen) | [personalDNSfilter App](https://zenz-solutions.de/personaldnsfilter/) | [Intra](https://play.google.com/store/apps/details?id=app.intra)
* iOS Dnscryptv2/DoH: [Dnscloak](https://itunes.apple.com/app/dnscloak-secure-dns-client/id1452162351)
* Dnscryptv2: [dnscrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy)
* Config files: [ Client config example ](https://github.com/fun-ed/blahdns/tree/master/client-conf)

## Awesome dns-resolver
The previous list was a gist on the suspended `zoonderkins` account and is no longer available.

## Huge thanks to those OSS and ORG
1. [Knot-resolver](https://github.com/CZ-NIC/knot-resolver)
2. [DNSPrivacy.org](https://dnsprivacy.org)

## Buy me some coffee :coffee: 

<p align="center">  
  <a href="https://www.paypal.com/paypalme/okz5289tw?locale.x=en_GB"><img alt="Donate using Paypal" src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif"></a>
  &nbsp;&nbsp;
  <a href='https://ko-fi.com/cestsibon00' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://cdn.blahdns.com/kofi4.png' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>
</p>

## DISCLAIMER
* This is a HOBBY service. The operator does not guarantee in any way the access, availability and continuity of the functioning of this service. 
* Use at your own risk. Under no circumstances will the operator be held responsible or liable in any way for any claims, damages, losses, expenses, costs or liabilities whatsoever (including, without limitation, any direct or indirect damages for loss of profits, business interruption or loss of information) resulting or arising directly or indirectly from accessing or otherwise using this service (Blahdns server).
* By using this website and service you consent to the disclaimer and agree to its terms and conditions.

[![Stargazers over time](https://starchart.cc/fun-ed/blahdns.svg)](https://starchart.cc/fun-ed/blahdns)
