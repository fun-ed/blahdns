## Blocklist use on BlahDNS

BlahDNS applies DNS blocklists and allowlists before resolution. See the [server architecture](../README.md#server-architecture).

* [Block list sources](https://github.com/fun-ed/blahdns/raw/master/hosts/source.txt)

* xiaomi-list: the gist is no longer available.

## Allowlist sources

The [BlahDNS whitelist](whitelist.txt) includes ten individually selected compatibility entries from the [Cats-Team AdRules DNS allowlist](https://github.com/Cats-Team/AdRules/blob/script/mod/rules/dns-allowlist.txt) ([0BSD license](https://github.com/Cats-Team/AdRules/blob/script/LICENSE)). These entries cover reported login, media, mail and app compatibility issues. Both Full and Lite use the curated entries through the custom allowlist inputs. The full upstream allowlist is not subscribed. See the published [Full whitelist](https://oooo.b-cdn.net/blahdns/blahdns_whitelist.txt) and [Lite whitelist](https://oooo.b-cdn.net/blahdns/lite_whitelist.txt) for the currently released rules.

## Filter list releases

* [Manifest](https://oooo.b-cdn.net/blahdns/manifest.json) — build ID, Full and Lite profiles, artifact formats, source attribution, counts and SHA-256 hashes.
* [Index](https://oooo.b-cdn.net/blahdns/index.json) — identical to the manifest for discovery by automated clients.
* [SHA256SUMS](https://oooo.b-cdn.net/blahdns/SHA256SUMS) — SHA-256 checksums using the published filenames.
* [AI agent telemetry DNS rules](ai-agent-telemetry.txt) — separate exact-host list for AI coding agent telemetry. See [sources and scope](ai-agent-telemetry.md).

The metadata describes the validated build. Download the required files and verify their checksums before using them. The file URLs are stable and each file is updated individually, so retry if a download and its manifest disagree during an update.

The repository's `blacklist.txt` contains one FQDN per line. Consumers that interpret it as an exact-domain list block only the listed names. The general Datadog policy uses suffix rules for `datadoghq.com`, `datadoghq.eu`, `datadoghq-browser-agent.com`, and `ddog-gov.com` in the live generator's ABP source. These rules cover each apex and its descendants. Use the published Full or Lite ABP artifacts for suffix coverage and verify that the current release contains the rules before subscribing. The repository's AI agent telemetry list remains an exact-host subscription.

## Block list (may different from BlahDNS)

* [hosts](https://oooo.b-cdn.net/blahdns/blahdns_hosts.txt)
  
* [ABP DNS rules](https://oooo.b-cdn.net/blahdns/blahdns_adguardhome.txt)

* [DomainName](https://oooo.b-cdn.net/blahdns/blahdns_domains.txt) `DNSCrypt`

* [RPZ](https://oooo.b-cdn.net/blahdns/blahdns_rpz.txt) `Knot-resolver, Bind9, PowerDNS`

* [Unbound](https://oooo.b-cdn.net/blahdns/blahdns_unbound.conf) 

* [DNSmasq](https://oooo.b-cdn.net/blahdns/blahdns_dnsmasq.conf)

* [lite host w Ipv4](https://oooo.b-cdn.net/blahdns/lite_host.txt)

* [lite adblocker](https://oooo.b-cdn.net/blahdns/lite_adblocker.txt)

* [lite domain](https://oooo.b-cdn.net/blahdns/lite_domain.txt) 


## Useful blocklist (not included) 
1. [blocklistproject/Lists](https://github.com/blocklistproject/Lists)
2. [Perflyst/PiHoleBlocklist](https://github.com/Perflyst/PiHoleBlocklist)
3. [tspprs.com/dl/torrent](https://tspprs.com/dl/torrent)
4. [ngosang/trackerslist/trackers](https://github.com/ngosang/trackerslist/blob/master/trackers_all.txt) | [ngosang/trackerslist/blacklist](https://github.com/ngosang/trackerslist/blob/master/blacklist.txt)
5. [nickspaargaren/no-google](https://raw.githubusercontent.com/nickspaargaren/no-google/master/pihole-google.txt)
6. [Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat/): [Full adblock list](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/reject-list.txt) | [Windows spyware / tracker list](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/win-spy.txt) | [Windows spyware extra list](https://raw.githubusercontent.com/Loyalsoldier/v2ray-rules-dat/release/win-extra.txt)

## AirVPN blocklist

```
https://airvpn.org/api/dns_lists/?code=air_malware&block=0.0.0.0&style=domains
https://airvpn.org/api/dns_lists/?code=air_cryptojacking&block=0.0.0.0&style=domains
https://airvpn.org/api/dns_lists/?code=air_ads&block=0.0.0.0&style=domains
```

## Personal
```
# Web browser ABP style, uBlock Origin
https://raw.githubusercontent.com/217heidai/adblockfilters/main/rules/adblockfilters.txt # Recommend
https://raw.githubusercontent.com/Cats-Team/AdRules/main/adblock.txt
https://raw.githubusercontent.com/Cats-Team/AdRules/main/adblock_plus.txt

# ABP DNS filtering rules
https://raw.githubusercontent.com/217heidai/adblockfilters/main/rules/adblockdnslite.txt # Lite
https://raw.githubusercontent.com/217heidai/adblockfilters/main/rules/adblockdns.txt # Recommend
https://raw.githubusercontent.com/Cats-Team/AdRules/refs/heads/main/dns.txt # Host style

# Pihole | Hosts
https://raw.githubusercontent.com/217heidai/adblockfilters/main/rules/adblockhosts.txt # Recommend
https://raw.githubusercontent.com/217heidai/adblockfilters/main/rules/adblockhostslite.txt

# Mobile + Browser (ios adguard, android adguard)
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.mini.txt # Recommend
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/pro.mini-onlydomains.txt # Host style
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.plus.mini.txt
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/pro.plus.mini-onlydomains.txt # Host style

# Other DNS filtering lists
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/fake.txt # Recommend
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/tif.mini.txt # Recommend
https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/wildcard/tif.mini-onlydomains.txt # Hosts style

```


