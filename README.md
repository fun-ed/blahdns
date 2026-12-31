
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

Both public resolvers (Germany and Singapore) use the following request flow. The filtering layer applies blocklists and allowlists before forwarding queries for resolution and validation. Ordinary queries that enter the security checks use fresh DNS requests that omit client EDNS Client Subnet (ECS).

```mermaid
flowchart LR
  C[Client] -->|DoT 853/tcp| DD[dnsdist<br/>Lua config]
  C -->|DoH HTTP/2 443/tcp<br/>DoH HTTP/3 443/udp| DD
  C -->|DoQ 784/udp| DD
  C -->|DNS over DTLS 853/udp| RD[RouteDNS]
  C -->|DNSCrypt v2 8443 tcp/udp| ED[encrypted-dns-server]
  DD -->|Cache miss| F[DNS filtering layer<br/>blocklists + allowlists]
  DD -->|Cache hit| R[DNS response]
  RD --> F
  ED --> F
  F -->|Local block or rewrite| R
  F -->|Pass| P[RouteDNS<br/>query routing and validation]
  P -->|Independent reference| K[Knot Resolver]
  P -->|Security checks| SV[Two security DNS resolvers]
  K -->|Recursive queries and DNSSEC| ICANN[(DNS hierarchy)]
  P --> R
  K --> ON[OpenNIC TLDs]
  K --> AL[Alfis TLDs<br/>.ygg .anon ...]
  K --> ETH[.eth<br/>BlahDNS ENS gateway]
```

| Layer | Software | What it does |
|---|---|---|
| Encrypted frontends | [dnsdist](https://dnsdist.org/) (Lua config) | DNS-over-TLS on 853/tcp, DNS-over-HTTPS on 443 (HTTP/2 and HTTP/3, POST only), DNS-over-QUIC on 784/udp. Drops ANY and CHAOS queries, per-client rate limits, packet cache |
| | [RouteDNS](https://github.com/folbricht/routedns) | DNS over DTLS on 853/udp |
| | [encrypted-dns-server](https://github.com/DNSCrypt/encrypted-dns-server) | DNSCrypt v2 on 8443 tcp/udp |
| Filtering layer | DNS blocklists and allowlists | Filters ads, trackers, malware, and phishing. Blocked A and AAAA queries return `0.0.0.0` and `::`, respectively. Query logging is disabled. See [public list sources](hosts/source.txt). |
| Query routing | [RouteDNS](https://github.com/folbricht/routedns) | Checks responses against two security resolvers and an independent recursive reference. Confirmed blocks take precedence. Uncertain security results receive one retry. |
| Recursive resolver | [Knot Resolver](https://github.com/CZ-NIC/knot-resolver) | Recursive DNS resolution with DNSSEC validation and support for special zones. |

Special zones in the resolver:

* **OpenNIC TLDs** (`.oss`, `.geek`, ...): forwarded to OpenNIC.
* **Alfis TLDs** (`.anon .btn .conf .index .merch .mirror .mob .screen .srv .ygg`): resolved using our own [Alfis](https://github.com/Revertron/Alfis) node (blockchain DNS). These names are not DNSSEC-signed. Example: http://mesh.ygg/ (needs a [Yggdrasil](client-conf/yggdrasil.md) connection to open the site).
* **`.eth` (ENS)**: every `.eth` name resolves (A/AAAA only) to the BlahDNS ENS gateway. The gateway reads the name's ENS content hash from Ethereum and serves the IPFS site over **plain HTTP only**: no public CA issues certificates for `.eth`, so `https://<name>.eth` is refused, and there is no HTTPS mirror under `blahdns.com`. Built on eth.limo's open-source [dweb-proxy-api](https://github.com/ethlimo/dweb-proxy-api) and IPFS [Rainbow](https://github.com/ipfs/rainbow). Example: http://matoken.eth/. Browser setup: [client-conf/eth.md](client-conf/eth.md).

The DoT, DoH and DoQ endpoints are also reachable over the [Yggdrasil network](client-conf/yggdrasil.md).

A legitimate DNS negative response may return NXDOMAIN or NODATA. Normal positive answers can contain different IP addresses because CDNs select regional destinations, even without ECS. The resolver returns the independent recursive answer when the security checks clear it. A positive A response carrying only EDE 18 (Prohibited) qualifies for a narrow consistency exception when all three resolvers agree on one valid direct A record, all authority sections are empty, and the other security resolver clears it without an EDE. DNSSEC validation failures and unresolved security or resolution errors return SERVFAIL. See the [FAQ](FAQ.md#dns-response-status) for troubleshooting.

## Filter list generation and releases

BlahDNS runs a daily filter-list build using Python and a small shell entry point. Full and Lite use independently curated source sets. The build retrieves sources over HTTPS, checks accepted cached content when conditional requests are available, normalizes DNS rules, applies namespace and allowlist policy, and validates the resulting artifacts before release.

```mermaid
flowchart TD
  S[Configured filter sources] --> F[HTTPS fetch and accepted cache]
  F --> P[Parse, normalize and apply policy]
  P --> B[Full and Lite build]
  B --> V[Format, count and SHA-256 validation]
  V --> U[Upload and verify list files]
  U --> C[Refresh CDN cache]
  C --> M[Publish checksums, manifest and index]
  M --> L[Public list subscriptions]
```

The release contains 19 data artifacts and three metadata objects. The [manifest](https://oooo.b-cdn.net/blahdns/manifest.json) describes the validated build, source attribution, rule counts, artifact sizes and SHA-256 hashes. The [index](https://oooo.b-cdn.net/blahdns/index.json) contains the same metadata. [SHA256SUMS](https://oooo.b-cdn.net/blahdns/SHA256SUMS) uses the stable public filenames. Each CDN object is updated individually. Clients downloading several files should verify checksums and retry when versions differ during a release.

See the [filter list formats and subscriptions](hosts/README.md). The [AI agent telemetry blocklist](hosts/ai-agent-telemetry.md) is also available as a separate exact-host subscription with documented evidence and scope.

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
