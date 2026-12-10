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
- EIP: eth/73, Indexed Cell Requests ([EIPs#12287](https://github.com/ethereum/EIPs/pull/12287))
- go-ethereum: avoid announcing sparse blob txs to legacy peers ([go-ethereum#35589](https://github.com/ethereum/go-ethereum/pull/35589))

**Avail: [avail-light](https://github.com/availproject/avail-light), [avail-core](https://github.com/availproject/avail-core)**
- Polynomial multiproof integration for light clients ([avail-light#908](https://github.com/availproject/avail-light/pull/908), [avail-core#128](https://github.com/availproject/avail-core/pull/128))
- DHT diagnostics and p2p monitoring APIs ([avail-light#874](https://github.com/availproject/avail-light/pull/874), [avail-light#933](https://github.com/availproject/avail-light/pull/933))

<details>
<summary><strong>Rome Protocol · 53 pull requests (42 merged)</strong></summary>

I worked on Rome’s OP Geth execution client, including Solana block timestamps and fork choice, gas accounting, transaction pool behavior, and RPC support for transaction emulation. The list includes merged PRs and PRs closed without a merge.

#### [op-geth](https://github.com/rome-protocol/op-geth) (52)

| PR | Contribution | Status |
| --- | --- | --- |
| [#72](https://github.com/rome-protocol/op-geth/pull/72) | fix timestamps | Merged |
| [#71](https://github.com/rome-protocol/op-geth/pull/71) | Gas limit fix | Merged |
| [#70](https://github.com/rome-protocol/op-geth/pull/70) | Rome Forwarder | Closed without merge |
| [#69](https://github.com/rome-protocol/op-geth/pull/69) | feat: fix remove tx | Merged |
| [#68](https://github.com/rome-protocol/op-geth/pull/68) | fix: add effective gas price | Merged |
| [#67](https://github.com/rome-protocol/op-geth/pull/67) | Mempool heartbeat fix | Closed without merge |
| [#66](https://github.com/rome-protocol/op-geth/pull/66) | fix timestamps | Closed without merge |
| [#65](https://github.com/rome-protocol/op-geth/pull/65) | Remove tstore and increase size limit | Merged |
| [#64](https://github.com/rome-protocol/op-geth/pull/64) | use latest block timestamp | Merged |
| [#63](https://github.com/rome-protocol/op-geth/pull/63) | Add opcode related changes | Merged |
| [#62](https://github.com/rome-protocol/op-geth/pull/62) | Revert "Opcode related updates (#61)" | Merged |
| [#61](https://github.com/rome-protocol/op-geth/pull/61) | Opcode fixes | Merged |
| [#60](https://github.com/rome-protocol/op-geth/pull/60) | tx status check | Closed without merge |
| [#59](https://github.com/rome-protocol/op-geth/pull/59) | Halborn PR comments | Merged |
| [#58](https://github.com/rome-protocol/op-geth/pull/58) | Opcode fixes | Closed without merge |
| [#57](https://github.com/rome-protocol/op-geth/pull/57) | Expose panic env | Merged |
| [#54](https://github.com/rome-protocol/op-geth/pull/54) | fix overlaps on journal state | Merged |
| [#53](https://github.com/rome-protocol/op-geth/pull/53) | Halborn Assessment | Merged |
| [#52](https://github.com/rome-protocol/op-geth/pull/52) | Remove unwanted footprint calculation | Merged |
| [#51](https://github.com/rome-protocol/op-geth/pull/51) | Payable fixes | Merged |
| [#50](https://github.com/rome-protocol/op-geth/pull/50) | Add balance check and hash in footprint logs | Closed without merge |
| [#49](https://github.com/rome-protocol/op-geth/pull/49) | fix base fee base case | Merged |
| [#48](https://github.com/rome-protocol/op-geth/pull/48) | basefee, effective gas price fixes | Merged |
| [#47](https://github.com/rome-protocol/op-geth/pull/47) | Remove tip cap calculations | Closed without merge |
| [#45](https://github.com/rome-protocol/op-geth/pull/45) | add emulate tx method on op-geth | Merged |
| [#44](https://github.com/rome-protocol/op-geth/pull/44) | add tx footprint field on op-geth | Merged |
| [#43](https://github.com/rome-protocol/op-geth/pull/43) | Add insufficient gas check | Merged |
| [#42](https://github.com/rome-protocol/op-geth/pull/42) | Use max values for gas remaining | Merged |
| [#39](https://github.com/rome-protocol/op-geth/pull/39) | Reflect gas price changes from romeGasUsed | Merged |
| [#37](https://github.com/rome-protocol/op-geth/pull/37) | Add estimate gas to send raw tx API | Merged |
| [#36](https://github.com/rome-protocol/op-geth/pull/36) | fix gas price deviation | Merged |
| [#35](https://github.com/rome-protocol/op-geth/pull/35) | add otel package | Merged |
| [#34](https://github.com/rome-protocol/op-geth/pull/34) | Remove code size limit | Merged |
| [#32](https://github.com/rome-protocol/op-geth/pull/32) | Accept block timestamp from solana | Merged |
| [#31](https://github.com/rome-protocol/op-geth/pull/31) | Fix incorrect gas value on tx receipt rpc | Merged |
| [#30](https://github.com/rome-protocol/op-geth/pull/30) | Cleanup | Closed without merge |
| [#29](https://github.com/rome-protocol/op-geth/pull/29) | Update gas limit checks | Merged |
| [#28](https://github.com/rome-protocol/op-geth/pull/28) | Remove tx transfer balance check | Merged |
| [#26](https://github.com/rome-protocol/op-geth/pull/26) | Logs enabled | Merged |
| [#25](https://github.com/rome-protocol/op-geth/pull/25) | Update mempool logic to remove pending txns | Merged |
| [#24](https://github.com/rome-protocol/op-geth/pull/24) | Add logs on tx pool/remove verify header tx pool | Merged |
| [#23](https://github.com/rome-protocol/op-geth/pull/23) | Cancun upgrades | Merged |
| [#22](https://github.com/rome-protocol/op-geth/pull/22) | Cancun upgrades | Closed without merge |
| [#21](https://github.com/rome-protocol/op-geth/pull/21) | add logs on APIs | Closed without merge |
| [#20](https://github.com/rome-protocol/op-geth/pull/20) | set default timestamp on txpool on main | Merged |
| [#18](https://github.com/rome-protocol/op-geth/pull/18) | remove gas limit check | Merged |
| [#16](https://github.com/rome-protocol/op-geth/pull/16) | Add default execution gas for call, create methods | Merged |
| [#11](https://github.com/rome-protocol/op-geth/pull/11) | Rome gasometer block env route | Merged |
| [#9](https://github.com/rome-protocol/op-geth/pull/9) | Rome gasometer payload V2 route and forkchoice fixes | Merged |
| [#7](https://github.com/rome-protocol/op-geth/pull/7) | Debug | Merged |
| [#6](https://github.com/rome-protocol/op-geth/pull/6) | Remove short circuit | Merged |
| [#4](https://github.com/rome-protocol/op-geth/pull/4) | Rome fork choice update | Merged |

#### [rome-solidity](https://github.com/rome-protocol/rome-solidity) (1)

| PR | Contribution | Status |
| --- | --- | --- |
| [#12](https://github.com/rome-protocol/rome-solidity/pull/12) | feat: add wormhole adapter | Closed without merge |

</details>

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
