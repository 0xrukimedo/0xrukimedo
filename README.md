<p align="center">
  <img
    src="https://komarev.com/ghpvc/?username=0xrukimedo&style=flat-square&color=blue"
    alt="Profile views"
  />
</p>

<h1 align="center">Vikram Bhattacharjee</h1>

<p align="center">
  <strong>Senior Engineer, Networking @ Polygon</strong><br />
   Distributed Systems · Blockchain Infrastructure
</p>

I build performance-sensitive Web3 and distributed-systems infrastructure using **Rust, Go and C++**,
with experience across blockchain execution and consensus clients. Before that I worked on AI and embedded systems in **C++ and Python**.

## Technical Focus

- **Blockchain infrastructure:** clients, state synchronization, consensus, execution and data availability
- **Systems engineering:** Go, Rust, C++, Linux, TCP/IP, and packet-level debugging
- **Web2 infrastructure:** Docker, Kafka, PostgreSQL, MongoDB, AWS and GCP
- **P2P networking:** devp2p, libp2p, Kademlia, Gossipsub, RLPx

## Selected Contributions

**Polygon PoS: [bor](https://github.com/0xPolygon/bor), [heimdall-v2](https://github.com/0xPolygon/heimdall-v2), [cometbft](https://github.com/0xPolygon/cometbft)**
- devp2p peer jailing ([bor#2283](https://github.com/0xPolygon/bor/pull/2283)), peer reputation ([bor#2469](https://github.com/0xPolygon/bor/pull/2469)) and silent-peer rotation ([bor#2550](https://github.com/0xPolygon/bor/pull/2550), [bor#2553](https://github.com/0xPolygon/bor/pull/2553))
- Txpool rebroadcast and peer-traffic control ([bor#2418](https://github.com/0xPolygon/bor/pull/2418), [bor#2510](https://github.com/0xPolygon/bor/pull/2510))
- Sync robustness: skeleton classification, peer-set retries, witness sync retries ([bor#2389](https://github.com/0xPolygon/bor/pull/2389), [bor#2391](https://github.com/0xPolygon/bor/pull/2391), [bor#2537](https://github.com/0xPolygon/bor/pull/2537))
- Preconfirmation pipeline and RPC over the sequence store ([bor#2373](https://github.com/0xPolygon/bor/pull/2373))
- P2P observability metrics ([bor#2242](https://github.com/0xPolygon/bor/pull/2242))
- Native serving budgets and peer policy for Heimdall ([heimdall-v2#666](https://github.com/0xPolygon/heimdall-v2/pull/666), [cometbft#49](https://github.com/0xPolygon/cometbft/pull/49))

**Ethereum**
- EIP 8408: eth/73, Indexed Cell Requests ([EIPs#12287](https://github.com/ethereum/EIPs/pull/12287))
- go-ethereum: avoid announcing sparse blob txs to legacy peers ([go-ethereum#35589](https://github.com/ethereum/go-ethereum/pull/35589))

**Avail: [avail-light](https://github.com/availproject/avail-light), [avail-core](https://github.com/availproject/avail-core)**
- Polynomial multiproof integration for light clients ([avail-light#908](https://github.com/availproject/avail-light/pull/908), [avail-core#128](https://github.com/availproject/avail-core/pull/128))
- DHT diagnostics and p2p monitoring APIs ([avail-light#874](https://github.com/availproject/avail-light/pull/874), [avail-light#933](https://github.com/availproject/avail-light/pull/933))

**Rome Protocol: [op-geth](https://github.com/rome-protocol/op-geth)**
- Adapted EVM opcodes such as `NUMBER`, `TIMESTAMP` and `BLOCKHASH` for Solana block context ([op-geth#63](https://github.com/rome-protocol/op-geth/pull/63))
- Integrated Solana block timestamps and updated Engine API payload handling and fork choice ([op-geth#32](https://github.com/rome-protocol/op-geth/pull/32), [op-geth#9](https://github.com/rome-protocol/op-geth/pull/9))
- Fixed base fee, effective gas price, and gas limit handling ([op-geth#48](https://github.com/rome-protocol/op-geth/pull/48), [op-geth#68](https://github.com/rome-protocol/op-geth/pull/68), [op-geth#71](https://github.com/rome-protocol/op-geth/pull/71))
- Added transaction emulation RPC and transaction footprint support ([op-geth#45](https://github.com/rome-protocol/op-geth/pull/45), [op-geth#44](https://github.com/rome-protocol/op-geth/pull/44))

## Research Background

I hold an **M.S. in Electrical and Computer Engineering from Carnegie Mellon
University** and a **B.E. from Jadavpur University**.

I have published 12 papers in power systems, distributed control, and energy
systems.

---

<p align="center">
  <a href="https://scholar.google.com/citations?user=91OsIQYAAAAJ">
    <img
      src="https://img.shields.io/badge/Google%20Scholar-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white"
      alt="Google Scholar"
    />
  </a>
</p>
