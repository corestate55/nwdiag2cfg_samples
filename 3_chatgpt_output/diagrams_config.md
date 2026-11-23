# 物理・論理合成図からのコンフィグ書き起こし

対象は diagrams.drawio.svg の「物理・論理合成図_4C」。作成日 2026-11-23。機器別のレビュー用コンフィグは configs/ に格納。スイッチ14台、FW 2台、拠点間ルーター2台、AP 4台。APは調達機種および無線設計待ちの設定雛形。回線終端装置、サーバー、VM、端末はコンフィグ対象外。

**要確認**　VLAN 9のCIDR誤記は論理構成図で補正（R-001）。VLAN 2はFWとRTの二重接続、コア間Po1が閉路を形成し得るため、両リンク、VLAN 2のSVI／ゲートウェイ、コア間VLAN 2の許可と関連経路をコメントへ移した（R-008/R-013）。Internet・拠点間回線のIPとnext-hopは未確定。実機構文検査・疎通検証は未実施。

## 1. 機種判定

| 機器 | 図の機種欄 | 判定 | 採用した記法 | 判定理由・確認事項 | 冗長相手 |
| --- | --- | --- | --- | --- | --- |
| tk1-core01 | C社 L3switch 9000-24 | 架空型番 | Catalyst 9000系 IOS-XE | Te/Gi/Po、SVI、VRRP、LAG。実機のIF番号・ライセンス・VRRP対応を要照合 | tk1-core02 |
| tk1-core02 | C社 L3switch 9000-24 | 架空型番 | Catalyst 9000系 IOS-XE | Te/Gi/Po、SVI、VRRP、LAG。実機のIF番号・ライセンス・VRRP対応を要照合 | tk1-core01 |
| tk1-fw01 | C社 Firewall 3000 | 架空型番 | Cisco Secure Firewall ASA 9.x（routed mode） | GRT・INET・単一EXTに2ポート。routed BVIの対応、IF名、ACL/NATを要確認 | — |
| tk1-rt01 | C社 Router 1000 | 架空型番 | IOS-XE（EVC/BDI対応ルーター） | GRT・回線・同一EXT。EVC/BDIは対応機種の候補。実機のIF名・ブリッジ機能を要確認 | — |
| os1-core01 | C社 L3switch 9000-24 | 架空型番 | Catalyst 9000系 IOS-XE | Te/Gi/Po、SVI、VRRP、LAG。実機のIF番号・ライセンス・VRRP対応を要照合 | os1-core02 |
| os1-core02 | C社 L3switch 9000-24 | 架空型番 | Catalyst 9000系 IOS-XE | Te/Gi/Po、SVI、VRRP、LAG。実機のIF番号・ライセンス・VRRP対応を要照合 | os1-core01 |
| os1-fw01 | C社 Firewall 3000 | 架空型番 | Cisco Secure Firewall ASA 9.x（routed mode） | GRT・INET・単一EXTに2ポート。routed BVIの対応、IF名、ACL/NATを要確認 | — |
| os1-rt01 | C社 Router 1000 | 架空型番 | IOS-XE（EVC/BDI対応ルーター） | GRT・回線・同一EXT。EVC/BDIは対応機種の候補。実機のIF名・ブリッジ機能を要確認 | — |
| tk1-sr1acc01 | C社 L2switch 3000-24 | 架空型番 | Catalyst 9200/9300系 IOS-XE | Te/Gi/Po、VLAN、STP、管理VRF。実機IF、PoE、管理VRF名を要照合 | tk1-sr1acc02 |
| tk1-sr1acc02 | C社 L2switch 3000-24 | 架空型番 | Catalyst 9200/9300系 IOS-XE | Te/Gi/Po、VLAN、STP、管理VRF。実機IF、PoE、管理VRF名を要照合 | tk1-sr1acc01 |
| tk1-sr2acc01 | C社 L2switch 3000-24 | 架空型番 | Catalyst 9200/9300系 IOS-XE | Te/Gi/Po、VLAN、STP、管理VRF。実機IF、PoE、管理VRF名を要照合 | tk1-sr2acc02 |
| tk1-sr2acc02 | C社 L2switch 3000-24 | 架空型番 | Catalyst 9200/9300系 IOS-XE | Te/Gi/Po、VLAN、STP、管理VRF。実機IF、PoE、管理VRF名を要照合 | tk1-sr2acc01 |
| tk1-mgmt01 | C社 L2switch 1000-48 | 架空型番 | Catalyst 9200/9300系 IOS-XE | Te/Gi/Po、VLAN、STP、管理VRF。実機IF、PoE、管理VRF名を要照合 | tk1-mgmt02 |
| tk1-mgmt02 | C社 L2switch 1000-48 | 架空型番 | Catalyst 9200/9300系 IOS-XE | Te/Gi/Po、VLAN、STP、管理VRF。実機IF、PoE、管理VRF名を要照合 | tk1-mgmt01 |
| tk1-fnacc01 | C社 L2switch 1000-24 | 架空型番 | Catalyst 9200/9300系 IOS-XE | Te/Gi/Po、VLAN、STP、管理VRF。実機IF、PoE、管理VRF名を要照合 | tk1-fnacc02 |
| tk1-fnacc02 | C社 L2switch 1000-24 | 架空型番 | Catalyst 9200/9300系 IOS-XE | Te/Gi/Po、VLAN、STP、管理VRF。実機IF、PoE、管理VRF名を要照合 | tk1-fnacc01 |
| os1-fmacc01 | C社 L2switch 1000-24 | 架空型番 | Catalyst 9200/9300系 IOS-XE | Te/Gi/Po、VLAN、STP、管理VRF。実機IF、PoE、管理VRF名を要照合 | os1-fmacc02 |
| os1-fmacc02 | C社 L2switch 1000-24 | 架空型番 | Catalyst 9200/9300系 IOS-XE | Te/Gi/Po、VLAN、STP、管理VRF。実機IF、PoE、管理VRF名を要照合 | os1-fmacc01 |
| tk1-f6ap01 | Wifi AP | 一般名のみ | 設定項目の雛形 | 型番・OS・コントローラ方式の記載なし。形式確定後にコマンド化 | — |
| tk1-f6ap02 | Wifi AP | 一般名のみ | 設定項目の雛形 | 型番・OS・コントローラ方式の記載なし。形式確定後にコマンド化 | — |
| os1-fmap01 | Wifi AP | 一般名のみ | 設定項目の雛形 | 型番・OS・コントローラ方式の記載なし。形式確定後にコマンド化 | — |
| os1-fmap02 | Wifi AP | 一般名のみ | 設定項目の雛形 | 型番・OS・コントローラ方式の記載なし。形式確定後にコマンド化 | — |

## 2. 抽出サマリ

主ページのほか、物理・論理合成図_1Cをラベル比較、論理構成図_4CをCIDRと経路、物理構成図_4Cを機器名と設置・配線の参照に使用。収録ページは「全体概要図_1C」「論理構成図_1C」「論理構成図_4C」「物理構成図_1C」「物理構成図_4C」「物理・論理合成図_1C」「物理・論理合成図_4C」。抽出ツールの警告をXMLの接続端点・座標・描画色と照合し、描画上のラベル接続も個別に判定した。凡例と東京コア、大阪のEXTとサーバー区間は図形・結線の再描画で目視確認した。draw.io純正描画と実機での確認は未実施。

| 凡例の記号 | 解釈 |
| --- | --- |
| 細線・丸なし | RJ45 / 1000BASE-T（Cat6a） |
| 細線・白丸 | Te側SFP+/RJ45モジュールで1000BASE-Tを収容 |
| 細線・黒丸 | SFP/LC / 1000BASE-SX（OM3） |
| 太線・黒丸 | SFP+/LC / 10GBASE-SR（OM3） |
| 太い半透明線とvip | VRRPペアとVIP |
| ポートをまたぐPo箱 | リンクアグリゲーション |

### セグメント台帳

| 拠点 | 色 | セグメント | VLAN | CIDR | IPバッジ・VIP | 根拠 |
| --- | --- | --- | --- | --- | --- | --- |
| 東京 | 赤 | EXT | 2 | 172.17.0.0/27 | FW .1 / RT .2 / コア .4,.5 / VIP .6 | 【図】R-009/R-013 |
| 大阪 | 赤 | EXT | 2 | 172.18.0.0/27 | FW .1 / RT .2 / コア .4,.5 / VIP .6 | 【図】R-008/R-013 |
| 東京 | 紫 | MGMT | 9 | 172.17.1.0/24 | コア .1,.2 / VIP .3 / 管理ポート .x | 【論】CIDR補正 R-001 |
| 大阪 | 紫 | MGMT | 9 | 172.18.1.0/24 | コア .1,.2 / VIP .3 / 機器 .x | 【論】CIDR補正 R-001 |
| 東京 | 橙 | DMZ | 10 | 172.17.2.0/24 | コア .1,.2 / VIP .3 | 【図】 |
| 東京 | 青 | COMMON | 11 | 172.17.3.0/24 | コア .1,.2 / VIP .3 | 【図】 |
| 大阪 | 橙 | DMZ | 10 | 172.18.2.0/24 | コア .1,.2 / VIP .3 | 【図】 |
| 大阪 | 青 | COMMON | 11 | 172.18.3.0/24 | コア .1,.2 / VIP .3 | 【図】 |
| 東京 | 濃緑 | APx_PROD | 100–199 | 172.17.128.0/18 | コア .1,.2 / 共通VIP .3 の候補。個別TBD | 【図】R-010 |
| 東京 | 黄緑 | APx_DEV | 200–299 | 172.17.192.0/18 | コア .1,.2 / 共通VIP .3 の候補。個別TBD | 【図】R-010 |
| 東京 | オリーブ | OFFICE | 300–399 | 172.17.64.0/18 | コア .x/.x+1。VIP含め保留 | 【図】【論】個別/24、前半/28を機器予約。R-010/R-012 |
| 大阪 | オリーブ | OFFICE | 300–399 | 172.18.64.0/18 | コア .x/.x+1。VIP含め保留 | 【図】【論】個別/24、前半/28を機器予約。R-010/R-012 |
| 東京 | マゼンタ | TK-INET | — | 198.51.100.0/25 | FW .x | 【図】 |
| 大阪 | マゼンタ | OS-INET | — | 203.0.113.0/25 | FW .x | 【図】 |
| 東京・大阪 | 青紫 | INTER-BLDG | — | 172.16.0.0/24 | 両拠点RT .x | 【図】L3サービス R-026 |

### 結線表

| A機器／ポート | A端点 | B機器／ポート | B端点 | 媒体 | Po（A/B） | 図セルID |
| --- | --- | --- | --- | --- | --- | --- |
| tk1-sr2acc01 Te0/1 | ● | tk1-core01 Te0/5 | ● | 10GBASE-SR | 2/3 | 9BYiFAK1cGA9hBdD1Cum-468 |
| tk1-core01 Te0/6 | ● | tk1-sr2acc01 Te0/2 | ● | 10GBASE-SR | 3/2 | 9BYiFAK1cGA9hBdD1Cum-470 |
| tk1-core01 Te0/2 | ○ | tk1-rt01 Gi0/2 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-22 |
| tk1-sr1acc01 Te0/24 | ● | tk1-sr1acc02 Te0/24 | ● | 10GBASE-SR | 1/1 | 9BYiFAK1cGA9hBdD1Cum-31 |
| tk1-sr1acc01 Te0/23 | ● | tk1-sr1acc02 Te0/23 | ● | 10GBASE-SR | 1/1 | 9BYiFAK1cGA9hBdD1Cum-32 |
| tk1-sr1acc01 Te0/1 | ● | tk1-core01 Te0/3 | ● | 10GBASE-SR | 2/2 | 9BYiFAK1cGA9hBdD1Cum-33 |
| tk1-sr1acc01 Te0/2 | ● | tk1-core01 Te0/4 | ● | 10GBASE-SR | 2/2 | 9BYiFAK1cGA9hBdD1Cum-36 |
| tk1-sr1acc02 Te0/1 | ● | tk1-core02 Te0/3 | ● | 10GBASE-SR | 2/2 | 9BYiFAK1cGA9hBdD1Cum-41 |
| tk1-sr1acc02 Te0/2 | ● | tk1-core02 Te0/4 | ● | 10GBASE-SR | 2/2 | 9BYiFAK1cGA9hBdD1Cum-43 |
| tk1-rt01 Gi0/1 | – | 回線終端装置  | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-64 |
| 回線終端装置  | ● | tk1-fw01 Te0/1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-70 |
| tk1-fnacc01 Gi0/1 | – | tk1-f6ap01 Gi0/1 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-74 |
| tk1-fnacc02 Gi0/1 | – | tk1-f6ap02 Gi0/1 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-79 |
| os1-fw01 Te0/1 | ● | 回線終端装置  | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-92 |
| os1-rt01 Gi0/1 | – | 回線終端装置  | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-97 |
| os1-rt01 Gi0/3 | – | os1-core02 Te0/2 | ○ | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-101 |
| os1-core01 Te0/24 | ● | os1-core02 Te0/24 | ● | 10GBASE-SR | 1/1 | 9BYiFAK1cGA9hBdD1Cum-106 |
| os1-core01 Te0/23 | ● | os1-core02 Te0/23 | ● | 10GBASE-SR | 1/1 | 9BYiFAK1cGA9hBdD1Cum-108 |
| tk1-core01 Te0/24 | ● | tk1-core02 Te0/24 | ● | 10GBASE-SR | 1/1 | 9BYiFAK1cGA9hBdD1Cum-184 |
| tk1-core01 Te0/23 | ● | tk1-core02 Te0/23 | ● | 10GBASE-SR | 1/1 | 9BYiFAK1cGA9hBdD1Cum-186 |
| tk1-core01 Mgmt | – | tk1-mgmt01 Gi0/1 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-200 |
| tk1-svr101 BMC | – | tk1-mgmt01 Gi0/5 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-303 |
| tk1-svr102 BMC | – | tk1-mgmt01 Gi0/6 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-305 |
| tk1-svr108 BMC | – | tk1-mgmt01 Gi0/12 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-307 |
| tk1-svr208 BMC | – | tk1-mgmt02 Gi0/12 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-327 |
| tk1-svr202 BMC | – | tk1-mgmt02 Gi0/6 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-329 |
| tk1-mgmt01 Gi0/47 | – | tk1-mgmt02 Gi0/47 | – | 1000BASE-T | 1/1 | 9BYiFAK1cGA9hBdD1Cum-334 |
| tk1-sr1acc01 Mgmt | – | tk1-mgmt01 Gi0/3 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-338 |
| tk1-sr2acc02 Mgmt | – | tk1-mgmt02 Gi0/4 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-347 |
| tk1-core01 Te0/22 | ○ | tk1-mgmt01 Gi0/2 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-350 |
| tk1-fnacc01 Gi0/3-20 | – | オフィス固定端末 x5-10  | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-385 |
| tk1-fnacc02 Gi0/3-20 | – | オフィス固定端末 x5-10  | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-386 |
| tk1-sr2acc01 Te0/24 | ● | tk1-sr2acc02 Te0/24 | ● | 10GBASE-SR | 1/1 | 9BYiFAK1cGA9hBdD1Cum-395 |
| tk1-sr2acc01 Te0/23 | ● | tk1-sr2acc02 Te0/23 | ● | 10GBASE-SR | 1/1 | 9BYiFAK1cGA9hBdD1Cum-396 |
| tk1-sr2acc01 Te0/3 | ● | tk1-svr201 eth1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-448 |
| tk1-sr2acc02 Te0/3 | ● | tk1-svr201 eth2 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-450 |
| tk1-sr2acc02 Te0/4 | ● | tk1-svr202 eth2 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-451 |
| tk1-svr208 eth2 | ● | tk1-sr2acc02 Te0/10 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-452 |
| tk1-sr2acc02 Te0/2 | ● | tk1-core02 Te0/6 | ● | 10GBASE-SR | 2/3 | 9BYiFAK1cGA9hBdD1Cum-469 |
| tk1-core02 Te0/5 | ● | tk1-sr2acc02 Te0/1 | ● | 10GBASE-SR | 3/2 | 9BYiFAK1cGA9hBdD1Cum-471 |
| tk1-fnacc01 Gi0/23 | – | tk1-fnacc02 Gi0/23 | – | 1000BASE-T | 1/1 | 9BYiFAK1cGA9hBdD1Cum-499 |
| tk1-fnacc01 Gi0/24 | – | tk1-fnacc02 Gi0/24 | – | 1000BASE-T | 1/1 | 9BYiFAK1cGA9hBdD1Cum-500 |
| tk1-mgmt01 Gi0/48 | – | tk1-mgmt02 Gi0/48 | – | 1000BASE-T | 1/1 | 9BYiFAK1cGA9hBdD1Cum-502 |
| os1-fmacc01 Gi0/1 | – | os1-fmap01 Gi0/1 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-507 |
| os1-fmacc02 Gi0/1 | – | os1-fmap02 Gi0/1 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-511 |
| os1-fmacc01 Gi0/3-20 | – | オフィス固定端末 x5-10  | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-527 |
| os1-fmacc02 Gi0/3-20 | – | オフィス固定端末 x5-10  | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-528 |
| os1-fmacc01 Gi0/23 | – | os1-fmacc02 Gi0/23 | – | 1000BASE-T | 1/1 | 9BYiFAK1cGA9hBdD1Cum-543 |
| os1-fmacc01 Gi0/24 | – | os1-fmacc02 Gi0/24 | – | 1000BASE-T | 1/1 | 9BYiFAK1cGA9hBdD1Cum-544 |
| os1-fw01 Te0/2 | ● | os1-core01 Te0/1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-580 |
| os1-core02 Te0/5 | ● | os1-fmacc02 Te0/1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-582 |
| os1-core01 Te0/2 | ○ | os1-rt01 Gi0/2 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-754 |
| os1-fw01 Te0/3 | ● | os1-core02 Te0/1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-755 |
| tk1-fnacc01 Te0/1 | ● | tk1-core01 Te0/7 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-756 |
| os1-core01 Te0/4 | ● | Osaka-server-2 eth1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-757 |
| os1-core01 Te0/5 | ● | os1-fmacc01 Te0/1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-759 |
| Osaka-server-1 eth1 | ● | os1-core01 Te0/3 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-760 |
| tk1-sr1acc02 Te0/3 | ● | tk1-svr101 eth2 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-762 |
| tk1-sr1acc01 Te0/4 | ● | tk1-svr102 eth1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-763 |
| tk1-sr1acc02 Te0/4 | ● | tk1-svr102 eth2 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-764 |
| tk1-svr108 eth2 | ● | tk1-sr1acc02 Te0/10 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-765 |
| tk1-sr1acc01 Te0/10 | ● | tk1-svr108 eth1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-766 |
| tk1-sr1acc01 Te0/3 | ● | tk1-svr101 eth1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-767 |
| tk1-core02 Te0/7 | ● | tk1-fnacc02 Te0/1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-768 |
| tk1-rt01 Gi0/3 | – | tk1-core02 Te0/2 | ○ | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-68 |
| tk1-core01 Te0/1 | ● | tk1-fw01 Te0/2 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-309 |
| tk1-fw01 Te0/3 | ● | tk1-core02 Te0/1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-66 |
| tk1-sr2acc01 Mgmt | – | tk1-mgmt01 Gi0/4 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-440 |
| tk1-sr1acc02 Mgmt | – | tk1-mgmt02 Gi0/3 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-313 |
| tk1-core02 Mgmt | – | tk1-mgmt02 Gi0/1 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-345 |
| tk1-core02 Te0/22 | ○ | tk1-mgmt02 Gi0/2 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-357 |
| tk1-svr201 BMC | – | tk1-mgmt02 Gi0/5 | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-331 |
| tk1-sr2acc01 Te0/4 | ● | tk1-svr202 eth1 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-449 |
| tk1-svr208 eth1 | ● | tk1-sr2acc01 Te0/10 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-453 |
| os1-core02 Te0/4 | ● | Osaka-server-2 eth2 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-758 |
| Osaka-server-1 eth2 | ● | os1-core02 Te0/3 | ● | 10GBASE-SR | –/– | 9BYiFAK1cGA9hBdD1Cum-761 |
| os1-fmacc01 Gi0/21 | – | Osaka-server-1 BMC | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-604 |
| os1-fmacc02 Gi0/21 | – | Osaka-server-2 BMC | – | 1000BASE-T | –/– | 9BYiFAK1cGA9hBdD1Cum-605 |

### ポート所属表

| 機器 | ポート/Po | モード | VLAN | 状態 |
| --- | --- | --- | --- | --- |
| tk1-core01 | Te0/1 | access | 2 | コメント雛形 |
| tk1-core01 | Te0/2 | access | 2 | コメント雛形 |
| tk1-core01 | Po1 | trunk | 10,11,100-399 | 設定案 |
| tk1-core01 | Te0/23 | trunk | 10,11,100-399 | 設定案 |
| tk1-core01 | Te0/24 | trunk | 10,11,100-399 | 設定案 |
| tk1-core01 | Po2 | trunk | 10,11,100-299 | 設定案 |
| tk1-core01 | Te0/3 | trunk | 10,11,100-299 | 設定案 |
| tk1-core01 | Te0/4 | trunk | 10,11,100-299 | 設定案 |
| tk1-core01 | Po3 | trunk | 10,11,100-299 | 設定案 |
| tk1-core01 | Te0/5 | trunk | 10,11,100-299 | 設定案 |
| tk1-core01 | Te0/6 | trunk | 10,11,100-299 | 設定案 |
| tk1-core01 | Te0/7 | trunk | 9,300-399 | 設定案 |
| tk1-core01 | Te0/22 | access | 9 | 設定案 |
| tk1-core02 | Te0/1 | access | 2 | コメント雛形 |
| tk1-core02 | Te0/2 | access | 2 | コメント雛形 |
| tk1-core02 | Po1 | trunk | 10,11,100-399 | 設定案 |
| tk1-core02 | Te0/23 | trunk | 10,11,100-399 | 設定案 |
| tk1-core02 | Te0/24 | trunk | 10,11,100-399 | 設定案 |
| tk1-core02 | Po2 | trunk | 10,11,100-299 | 設定案 |
| tk1-core02 | Te0/3 | trunk | 10,11,100-299 | 設定案 |
| tk1-core02 | Te0/4 | trunk | 10,11,100-299 | 設定案 |
| tk1-core02 | Po3 | trunk | 10,11,100-299 | 設定案 |
| tk1-core02 | Te0/5 | trunk | 10,11,100-299 | 設定案 |
| tk1-core02 | Te0/6 | trunk | 10,11,100-299 | 設定案 |
| tk1-core02 | Te0/7 | trunk | 9,300-399 | 設定案 |
| tk1-core02 | Te0/22 | access | 9 | 設定案 |
| os1-core01 | Te0/1 | access | 2 | コメント雛形 |
| os1-core01 | Te0/2 | access | 2 | コメント雛形 |
| os1-core01 | Po1 | trunk | 9-11,300-399 | 設定案 |
| os1-core01 | Te0/23 | trunk | 9-11,300-399 | 設定案 |
| os1-core01 | Te0/24 | trunk | 9-11,300-399 | 設定案 |
| os1-core01 | Te0/3 | trunk | 10,11 | 設定案 |
| os1-core01 | Te0/4 | trunk | 10,11 | 設定案 |
| os1-core01 | Te0/5 | trunk | 9,300-399 | 設定案 |
| os1-core02 | Te0/1 | access | 2 | コメント雛形 |
| os1-core02 | Te0/2 | access | 2 | コメント雛形 |
| os1-core02 | Po1 | trunk | 9-11,300-399 | 設定案 |
| os1-core02 | Te0/23 | trunk | 9-11,300-399 | 設定案 |
| os1-core02 | Te0/24 | trunk | 9-11,300-399 | 設定案 |
| os1-core02 | Te0/3 | trunk | 10,11 | 設定案 |
| os1-core02 | Te0/4 | trunk | 10,11 | 配線確認待ち、shutdown |
| os1-core02 | Te0/5 | trunk | 9,300-399 | 設定案 |
| tk1-sr1acc01 | Po1 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc01 | Te0/23 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc01 | Te0/24 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc01 | Po2 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc01 | Te0/1 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc01 | Te0/2 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc01 | Te0/3 | trunk | 10,11 | 設定案 |
| tk1-sr1acc01 | Te0/4 | trunk | 100-199 | 設定案 |
| tk1-sr1acc01 | Te0/10 | trunk | 200-299 | 設定案 |
| tk1-sr1acc02 | Po1 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc02 | Te0/23 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc02 | Te0/24 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc02 | Po2 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc02 | Te0/1 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc02 | Te0/2 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr1acc02 | Te0/3 | trunk | 10,11 | 設定案 |
| tk1-sr1acc02 | Te0/4 | trunk | 100-199 | 設定案 |
| tk1-sr1acc02 | Te0/10 | trunk | 200-299 | 設定案 |
| tk1-sr2acc01 | Po1 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc01 | Te0/23 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc01 | Te0/24 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc01 | Po2 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc01 | Te0/1 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc01 | Te0/2 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc01 | Te0/3 | trunk | 10,11 | 設定案 |
| tk1-sr2acc01 | Te0/4 | trunk | 100-199 | 設定案 |
| tk1-sr2acc01 | Te0/10 | trunk | 200-299 | 設定案 |
| tk1-sr2acc02 | Po1 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc02 | Te0/23 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc02 | Te0/24 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc02 | Po2 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc02 | Te0/1 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc02 | Te0/2 | trunk | 10,11,100-299 | 設定案 |
| tk1-sr2acc02 | Te0/3 | trunk | 10,11 | 設定案 |
| tk1-sr2acc02 | Te0/4 | trunk | 100-199 | 設定案 |
| tk1-sr2acc02 | Te0/10 | trunk | 200-299 | 設定案 |
| tk1-mgmt01 | Gi0/1 | access | 9 | 設定案 |
| tk1-mgmt01 | Gi0/2 | access | 9 | 設定案 |
| tk1-mgmt01 | Gi0/3 | access | 9 | 設定案 |
| tk1-mgmt01 | Gi0/4 | access | 9 | 設定案 |
| tk1-mgmt01 | Gi0/5 | access | 9 | 設定案 |
| tk1-mgmt01 | Gi0/6 | access | 9 | 設定案 |
| tk1-mgmt01 | Gi0/12 | access | 9 | 設定案 |
| tk1-mgmt01 | Po1 | access | 9 | 設定案 |
| tk1-mgmt01 | Gi0/47 | access | 9 | 設定案 |
| tk1-mgmt01 | Gi0/48 | access | 9 | 設定案 |
| tk1-mgmt02 | Gi0/1 | access | 9 | 設定案 |
| tk1-mgmt02 | Gi0/2 | access | 9 | 設定案 |
| tk1-mgmt02 | Gi0/3 | access | 9 | 設定案 |
| tk1-mgmt02 | Gi0/4 | access | 9 | 設定案 |
| tk1-mgmt02 | Gi0/5 | access | 9 | 設定案 |
| tk1-mgmt02 | Gi0/6 | access | 9 | 設定案 |
| tk1-mgmt02 | Gi0/12 | access | 9 | 設定案 |
| tk1-mgmt02 | Po1 | access | 9 | 設定案 |
| tk1-mgmt02 | Gi0/47 | access | 9 | 設定案 |
| tk1-mgmt02 | Gi0/48 | access | 9 | 設定案 |
| tk1-fnacc01 | Te0/1 | trunk | 9,300-399 | 設定案 |
| tk1-fnacc01 | Po1 | trunk | 9,300-399 | 設定案 |
| tk1-fnacc01 | Gi0/23 | trunk | 9,300-399 | 設定案 |
| tk1-fnacc01 | Gi0/24 | trunk | 9,300-399 | 設定案 |
| tk1-fnacc01 | Gi0/3-20 | access | <TBD_OFFICE_VID> | コメント雛形 |
| tk1-fnacc02 | Te0/1 | trunk | 9,300-399 | 設定案 |
| tk1-fnacc02 | Po1 | trunk | 9,300-399 | 設定案 |
| tk1-fnacc02 | Gi0/23 | trunk | 9,300-399 | 設定案 |
| tk1-fnacc02 | Gi0/24 | trunk | 9,300-399 | 設定案 |
| tk1-fnacc02 | Gi0/3-20 | access | <TBD_OFFICE_VID> | コメント雛形 |
| os1-fmacc01 | Te0/1 | trunk | 9,300-399 | 設定案 |
| os1-fmacc01 | Po1 | trunk | 9,300-399 | 設定案 |
| os1-fmacc01 | Gi0/23 | trunk | 9,300-399 | 設定案 |
| os1-fmacc01 | Gi0/24 | trunk | 9,300-399 | 設定案 |
| os1-fmacc01 | Gi0/3-20 | access | <TBD_OFFICE_VID> | コメント雛形 |
| os1-fmacc01 | Gi0/21 | access | 9 | 設定案 |
| os1-fmacc02 | Te0/1 | trunk | 9,300-399 | 設定案 |
| os1-fmacc02 | Po1 | trunk | 9,300-399 | 設定案 |
| os1-fmacc02 | Gi0/23 | trunk | 9,300-399 | 設定案 |
| os1-fmacc02 | Gi0/24 | trunk | 9,300-399 | 設定案 |
| os1-fmacc02 | Gi0/3-20 | access | <TBD_OFFICE_VID> | コメント雛形 |
| os1-fmacc02 | Gi0/21 | access | 9 | 設定案 |

## 3. 機器別コンフィグと根拠

### tk1-core01

~~~text
! tk1-core01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-core01
!
vrf definition Mgmt-vrf
 address-family ipv4
 exit-address-family
!
ip routing
fhrp version vrrp v3
!
spanning-tree mode rapid-pvst
!
spanning-tree vlan 9-11,100-399 root primary
!
vlan 2
 name EXT
!
vlan 9
 name MGMT
!
vlan 10
 name DMZ
!
vlan 11
 name COMMON
!
vlan 100-199
!
vlan 200-299
!
vlan 300-399
!
! interface Vlan2
!  description EXT
!  ip address 172.17.0.4 255.255.255.224
!  vrrp 2 address-family ipv4
!   address 172.17.0.6 primary
!   priority 110
!   exit-vrrp
!  no shutdown
!
interface Vlan9
 ip address 172.17.1.1 255.255.255.0
 vrrp 9 address-family ipv4
  address 172.17.1.3 primary
  priority 110
  exit-vrrp
 no shutdown
!
interface Vlan10
 ip address 172.17.2.1 255.255.255.0
 vrrp 10 address-family ipv4
  address 172.17.2.3 primary
  priority 110
  exit-vrrp
 no shutdown
!
interface Vlan11
 ip address 172.17.3.1 255.255.255.0
 vrrp 11 address-family ipv4
  address 172.17.3.3 primary
  priority 110
  exit-vrrp
 no shutdown
!
! interface Vlan<TBD_PROD_VID>
!  description APx_PROD
!  ip address <TBD_PROD_LOCAL_IP_1> <TBD_PROD_MASK>
!  vrrp <TBD_PROD_VID> address-family ipv4
!   address <TBD_PROD_VIP> primary
!   priority 110
!   exit-vrrp
!  no shutdown
!
! interface Vlan<TBD_DEV_VID>
!  description APx_DEV
!  ip address <TBD_DEV_LOCAL_IP_1> <TBD_DEV_MASK>
!  vrrp <TBD_DEV_VID> address-family ipv4
!   address <TBD_DEV_VIP> primary
!   priority 110
!   exit-vrrp
!  no shutdown
!
! interface Vlan<TBD_OFFICE_VID>
!  description OFFICE_FLOOR
!  ip address <TBD_OFFICE_IP_1> 255.255.255.0
!  ip helper-address <TBD_DHCP_SERVER>
!  vrrp <TBD_OFFICE_VRID> address-family ipv4
!   address <TBD_OFFICE_VIP> primary
!   priority 110
!   exit-vrrp
!  no shutdown
!
! interface TenGigabitEthernet0/1
!  description to tk1-fw01 Te0/2 [10GBASE-SR]
!  switchport
!  switchport mode access
!  switchport access vlan 2
!  no shutdown
!
! interface TenGigabitEthernet0/2
!  description to tk1-rt01 Gi0/2 [1000BASE-T]
!  switchport
!  switchport mode access
!  switchport access vlan 2
!  no shutdown
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-399
 no shutdown
!
interface TenGigabitEthernet0/23
 description to tk1-core02 Te0/23 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-399
 channel-group 1 mode active
 no shutdown
!
interface TenGigabitEthernet0/24
 description to tk1-core02 Te0/24 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-399
 channel-group 1 mode active
 no shutdown
!
! interface Port-channel1
!  switchport trunk allowed vlan add 2
! interface TenGigabitEthernet0/23
!  switchport trunk allowed vlan add 2
! interface TenGigabitEthernet0/24
!  switchport trunk allowed vlan add 2
!
interface Port-channel2
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/3
 description to tk1-sr1acc01 Te0/1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface TenGigabitEthernet0/4
 description to tk1-sr1acc01 Te0/2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface Port-channel3
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/5
 description to tk1-sr2acc01 Te0/1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 3 mode active
 no shutdown
!
interface TenGigabitEthernet0/6
 description to tk1-sr2acc01 Te0/2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 3 mode active
 no shutdown
!
interface TenGigabitEthernet0/7
 description to tk1-fnacc01 Te0/1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
interface TenGigabitEthernet0/22
 description to tk1-mgmt01 Gi0/2 [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 no shutdown
!
interface GigabitEthernet0/0
 description OOB-MGMT (diagram Mgmt)
 vrf forwarding Mgmt-vrf
 ! ip address <TBD_OOB_IP_tk1-core01> 255.255.255.0
 shutdown
!
! ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3
!
! ip route 0.0.0.0 0.0.0.0 172.17.0.1
! ip route 172.18.0.0 255.255.0.0 172.17.0.2
!
! ntp server <TBD_NTP_SERVER>
! logging host <TBD_SYSLOG_SERVER>
! ip name-server <TBD_DNS_SERVER>
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-core01 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-148 | 設定案 |
| vrf definition Mgmt-vrf | 【推測】Mgmtは専用VRF。R-016 | 設定案 |
| ip routing | 【図】GRT・VRRP凡例。【推測】IOS-XE VRRPv3 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| spanning-tree vlan 9-11,100-399 root primary | 【推測】01/02をルート/予備ルートに選択。VLAN2のSTPは保留 | 設定案 |
| vlan 2 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 9 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 10 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 11 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 100-199 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| vlan 200-299 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| vlan 300-399 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Vlan2 | 【図】EXT IP .4/.5、VIP .6。【指定】VLAN2全通過経路を保留 | コメント雛形 |
| interface Vlan9 | 【論】MGMT CIDR補正 R-001。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan10 | 【図】DMZラベル。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan11 | 【図】COMMONラベル。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan<TBD_PROD_VID> | 【図】172.17.128.0/18 / VLAN100-199。合成図の .1 / VIP .3 を候補に維持。論理図の払い出し規則と相違 R-010 | コメント雛形 |
| interface Vlan<TBD_DEV_VID> | 【図】172.17.192.0/18 / VLAN200-299。合成図の .1 / VIP .3 を候補に維持。論理図の払い出し規則と相違 R-010 | コメント雛形 |
| interface Vlan<TBD_OFFICE_VID> | 【図】VLAN300–399、合成図 .x/.x+1 と VIP .3 表現。【論】フロアごとに/24。VIP規則の衝突 R-010/R-012 | コメント雛形 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-309。【指定】EXT両リンクは雛形 R-013。 | コメント雛形 |
| interface TenGigabitEthernet0/2 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-22。【指定】EXT両リンクは雛形 R-013。 | コメント雛形 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface TenGigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-186。【推測】LACP active。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface TenGigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-184。【推測】LACP active。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface Port-channel1 | 【図】【指定】VLAN2所属線。EXT設計確定後の追加候補 | コメント雛形 |
| interface Port-channel2 | 【図】LAG箱・所属線または図注記。【図】サーバーラック1向け。 | 設定案 |
| interface TenGigabitEthernet0/3 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-33。【推測】LACP active。【図】サーバーラック1向け。 | 設定案 |
| interface TenGigabitEthernet0/4 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-36。【推測】LACP active。【図】サーバーラック1向け。 | 設定案 |
| interface Port-channel3 | 【図】LAG箱・所属線または図注記。【図】サーバーラック2向け。 | 設定案 |
| interface TenGigabitEthernet0/5 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-468。【推測】LACP active。【図】サーバーラック2向け。 | 設定案 |
| interface TenGigabitEthernet0/6 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-470。【推測】LACP active。【図】サーバーラック2向け。 | 設定案 |
| interface TenGigabitEthernet0/7 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-756。【図】VLAN9とOFFICE。 | 設定案 |
| interface TenGigabitEthernet0/22 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-350。【図】10GBASE-Tモジュールで1G銅接続。 | 設定案 |
| interface GigabitEthernet0/0 | 【図】Mgmtの結線。コアは【推測】管理VRF分離（R-016）。実機既定VRF名を採用 | 設定案 |
| ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3 | 【推測】管理VLANのVIP。OOBアドレス確定後に有効化 | コメント雛形 |
| ip route 0.0.0.0 0.0.0.0 172.17.0.1 | 【論】default→FW、対拠点→拠点間RT。【推測】拠点/16集約。【指定】EXTと合わせて保留 | コメント雛形 |
| ntp server <TBD_NTP_SERVER> | 【論】管理サービスの候補。運用先・VRFを要確認 | コメント雛形 |

### tk1-core02

~~~text
! tk1-core02 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-core02
!
vrf definition Mgmt-vrf
 address-family ipv4
 exit-address-family
!
ip routing
fhrp version vrrp v3
!
spanning-tree mode rapid-pvst
!
spanning-tree vlan 9-11,100-399 root secondary
!
vlan 2
 name EXT
!
vlan 9
 name MGMT
!
vlan 10
 name DMZ
!
vlan 11
 name COMMON
!
vlan 100-199
!
vlan 200-299
!
vlan 300-399
!
! interface Vlan2
!  description EXT
!  ip address 172.17.0.5 255.255.255.224
!  vrrp 2 address-family ipv4
!   address 172.17.0.6 primary
!   priority 100
!   exit-vrrp
!  no shutdown
!
interface Vlan9
 ip address 172.17.1.2 255.255.255.0
 vrrp 9 address-family ipv4
  address 172.17.1.3 primary
  priority 100
  exit-vrrp
 no shutdown
!
interface Vlan10
 ip address 172.17.2.2 255.255.255.0
 vrrp 10 address-family ipv4
  address 172.17.2.3 primary
  priority 100
  exit-vrrp
 no shutdown
!
interface Vlan11
 ip address 172.17.3.2 255.255.255.0
 vrrp 11 address-family ipv4
  address 172.17.3.3 primary
  priority 100
  exit-vrrp
 no shutdown
!
! interface Vlan<TBD_PROD_VID>
!  description APx_PROD
!  ip address <TBD_PROD_LOCAL_IP_2> <TBD_PROD_MASK>
!  vrrp <TBD_PROD_VID> address-family ipv4
!   address <TBD_PROD_VIP> primary
!   priority 100
!   exit-vrrp
!  no shutdown
!
! interface Vlan<TBD_DEV_VID>
!  description APx_DEV
!  ip address <TBD_DEV_LOCAL_IP_2> <TBD_DEV_MASK>
!  vrrp <TBD_DEV_VID> address-family ipv4
!   address <TBD_DEV_VIP> primary
!   priority 100
!   exit-vrrp
!  no shutdown
!
! interface Vlan<TBD_OFFICE_VID>
!  description OFFICE_FLOOR
!  ip address <TBD_OFFICE_IP_2> 255.255.255.0
!  ip helper-address <TBD_DHCP_SERVER>
!  vrrp <TBD_OFFICE_VRID> address-family ipv4
!   address <TBD_OFFICE_VIP> primary
!   priority 100
!   exit-vrrp
!  no shutdown
!
! interface TenGigabitEthernet0/1
!  description to tk1-fw01 Te0/3 [10GBASE-SR]
!  switchport
!  switchport mode access
!  switchport access vlan 2
!  no shutdown
!
! interface TenGigabitEthernet0/2
!  description to tk1-rt01 Gi0/3 [1000BASE-T]
!  switchport
!  switchport mode access
!  switchport access vlan 2
!  no shutdown
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-399
 no shutdown
!
interface TenGigabitEthernet0/23
 description to tk1-core01 Te0/23 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-399
 channel-group 1 mode active
 no shutdown
!
interface TenGigabitEthernet0/24
 description to tk1-core01 Te0/24 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-399
 channel-group 1 mode active
 no shutdown
!
! interface Port-channel1
!  switchport trunk allowed vlan add 2
! interface TenGigabitEthernet0/23
!  switchport trunk allowed vlan add 2
! interface TenGigabitEthernet0/24
!  switchport trunk allowed vlan add 2
!
interface Port-channel2
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/3
 description to tk1-sr1acc02 Te0/1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface TenGigabitEthernet0/4
 description to tk1-sr1acc02 Te0/2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface Port-channel3
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/5
 description to tk1-sr2acc02 Te0/1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 3 mode active
 no shutdown
!
interface TenGigabitEthernet0/6
 description to tk1-sr2acc02 Te0/2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 3 mode active
 no shutdown
!
interface TenGigabitEthernet0/7
 description to tk1-fnacc02 Te0/1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
interface TenGigabitEthernet0/22
 description to tk1-mgmt02 Gi0/2 [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 no shutdown
!
interface GigabitEthernet0/0
 description OOB-MGMT (diagram Mgmt)
 vrf forwarding Mgmt-vrf
 ! ip address <TBD_OOB_IP_tk1-core02> 255.255.255.0
 shutdown
!
! ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3
!
! ip route 0.0.0.0 0.0.0.0 172.17.0.1
! ip route 172.18.0.0 255.255.0.0 172.17.0.2
!
! ntp server <TBD_NTP_SERVER>
! logging host <TBD_SYSLOG_SERVER>
! ip name-server <TBD_DNS_SERVER>
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-core02 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-147 | 設定案 |
| vrf definition Mgmt-vrf | 【推測】Mgmtは専用VRF。R-016 | 設定案 |
| ip routing | 【図】GRT・VRRP凡例。【推測】IOS-XE VRRPv3 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| spanning-tree vlan 9-11,100-399 root secondary | 【推測】01/02をルート/予備ルートに選択。VLAN2のSTPは保留 | 設定案 |
| vlan 2 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 9 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 10 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 11 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 100-199 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| vlan 200-299 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| vlan 300-399 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Vlan2 | 【図】EXT IP .4/.5、VIP .6。【指定】VLAN2全通過経路を保留 | コメント雛形 |
| interface Vlan9 | 【論】MGMT CIDR補正 R-001。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan10 | 【図】DMZラベル。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan11 | 【図】COMMONラベル。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan<TBD_PROD_VID> | 【図】172.17.128.0/18 / VLAN100-199。合成図の .2 / VIP .3 を候補に維持。論理図の払い出し規則と相違 R-010 | コメント雛形 |
| interface Vlan<TBD_DEV_VID> | 【図】172.17.192.0/18 / VLAN200-299。合成図の .2 / VIP .3 を候補に維持。論理図の払い出し規則と相違 R-010 | コメント雛形 |
| interface Vlan<TBD_OFFICE_VID> | 【図】VLAN300–399、合成図 .x/.x+1 と VIP .3 表現。【論】フロアごとに/24。VIP規則の衝突 R-010/R-012 | コメント雛形 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-66。【指定】EXT両リンクは雛形 R-013。 | コメント雛形 |
| interface TenGigabitEthernet0/2 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-68。【指定】EXT両リンクは雛形 R-013。 | コメント雛形 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface TenGigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-186。【推測】LACP active。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface TenGigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-184。【推測】LACP active。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface Port-channel1 | 【図】【指定】VLAN2所属線。EXT設計確定後の追加候補 | コメント雛形 |
| interface Port-channel2 | 【図】LAG箱・所属線または図注記。【図】サーバーラック1向け。 | 設定案 |
| interface TenGigabitEthernet0/3 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-41。【推測】LACP active。【図】サーバーラック1向け。 | 設定案 |
| interface TenGigabitEthernet0/4 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-43。【推測】LACP active。【図】サーバーラック1向け。 | 設定案 |
| interface Port-channel3 | 【図】LAG箱・所属線または図注記。【図】サーバーラック2向け。 | 設定案 |
| interface TenGigabitEthernet0/5 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-471。【推測】LACP active。【図】サーバーラック2向け。 | 設定案 |
| interface TenGigabitEthernet0/6 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-469。【推測】LACP active。【図】サーバーラック2向け。 | 設定案 |
| interface TenGigabitEthernet0/7 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-768。【図】VLAN9とOFFICE。 | 設定案 |
| interface TenGigabitEthernet0/22 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-357。【図】10GBASE-Tモジュールで1G銅接続。 | 設定案 |
| interface GigabitEthernet0/0 | 【図】Mgmtの結線。コアは【推測】管理VRF分離（R-016）。実機既定VRF名を採用 | 設定案 |
| ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3 | 【推測】管理VLANのVIP。OOBアドレス確定後に有効化 | コメント雛形 |
| ip route 0.0.0.0 0.0.0.0 172.17.0.1 | 【論】default→FW、対拠点→拠点間RT。【推測】拠点/16集約。【指定】EXTと合わせて保留 | コメント雛形 |
| ntp server <TBD_NTP_SERVER> | 【論】管理サービスの候補。運用先・VRFを要確認 | コメント雛形 |

### tk1-fw01

~~~text
! tk1-fw01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-fw01
!
interface TenGigabitEthernet0/1
 description to provider-demarc [10GBASE-SR]
 nameif outside
 security-level 0
 ! ip address <TBD_tk1_INET_IP> 255.255.255.128
 shutdown
!
! interface BVI2
!  nameif ext
!  security-level <TBD_EXT_SECURITY_LEVEL>
!  ip address 172.17.0.1 255.255.255.224
! interface TenGigabitEthernet0/2
!  description to tk1-core01 Te0/1 [10GBASE-SR]
!  nameif ext_link1
!  security-level <TBD_EXT_MEMBER_SECURITY_LEVEL>
!  bridge-group 2
!  no shutdown
! interface TenGigabitEthernet0/3
!  description to tk1-core02 Te0/1 [10GBASE-SR]
!  nameif ext_link2
!  security-level <TBD_EXT_MEMBER_SECURITY_LEVEL>
!  bridge-group 2
!  no shutdown
!
! route outside 0.0.0.0 0.0.0.0 <TBD_ISP_GW> 1
! route ext 172.17.0.0 255.255.0.0 172.17.0.6 1
! route ext 172.18.0.0 255.255.0.0 172.17.0.2 1
!
! object network <TBD_NAT_SOURCE_OBJECT>
!  subnet <TBD_NAT_SOURCE_NET> <TBD_NAT_SOURCE_MASK>
!  nat (ext,outside) dynamic interface
! access-list <TBD_ACL_NAME> extended <TBD_ACL_RULE>
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-fw01 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-145 | 設定案 |
| interface TenGigabitEthernet0/1 | 【図】INET 198.51.100.0/25、Te0/1。WAN値未確定 | 設定案 |
| interface BVI2 | 【図】両EXTポートが単一L2＋.1。【推測】ASA routed mode BVI。【指定】両リンク保留 R-013 | コメント雛形 |
| route outside 0.0.0.0 0.0.0.0 <TBD_ISP_GW> 1 | 【論】FW→ISP、ローカル→VRRP VIP、対拠点→拠点間RT。【推測】拠点/16。トラフィック要件とEXT確定後に有効化 | コメント雛形 |
| object network <TBD_NAT_SOURCE_OBJECT> | 【一般】ASAのNAT・ACL雛形。許可条件・NAT対象は設計入力 | コメント雛形 |

### tk1-rt01

~~~text
! tk1-rt01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-rt01
!
interface GigabitEthernet0/1
 description to provider-demarc [1000BASE-T]
 ! ip address <TBD_tk1_INTER_BLDG_IP> 255.255.255.0
 shutdown
!
! interface BDI2
!  ip address 172.17.0.2 255.255.255.224
!  no shutdown
! interface GigabitEthernet0/2
!  description to tk1-core01 Te0/2 [1000BASE-T]
!  no ip address
!  service instance 2 ethernet
!   encapsulation untagged
!   bridge-domain 2
!  exit
!  no shutdown
! interface GigabitEthernet0/3
!  description to tk1-core02 Te0/2 [1000BASE-T]
!  no ip address
!  service instance 2 ethernet
!   encapsulation untagged
!   bridge-domain 2
!  exit
!  no shutdown
!
! ip route 172.17.0.0 255.255.0.0 172.17.0.6
! ip route 172.18.0.0 255.255.0.0 <TBD_INTER_BLDG_NEXT_HOP>
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-rt01 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-146 | 設定案 |
| interface GigabitEthernet0/1 | 【図】INTER-BLDG 172.16.0.0/24、Gi0/1 | 設定案 |
| interface BDI2 | 【図】両EXTポートと .2（東京はドット欠落 R-009）。【推測】対応IOS-XEのEVC/BDI実装候補。【指定】両リンク保留 R-013 | コメント雛形 |
| ip route 172.17.0.0 255.255.0.0 172.17.0.6 | 【論】自拠点はコアVIP、対拠点はL3接続サービス。【推測】拠点/16。対拠点WANのnext-hopは回線契約次第 | コメント雛形 |

### os1-core01

~~~text
! os1-core01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname os1-core01
!
ip routing
fhrp version vrrp v3
!
spanning-tree mode rapid-pvst
!
spanning-tree vlan 9-11,300-399 root primary
!
vlan 2
 name EXT
!
vlan 9
 name MGMT
!
vlan 10
 name DMZ
!
vlan 11
 name COMMON
!
vlan 300-399
!
! interface Vlan2
!  description EXT
!  ip address 172.18.0.4 255.255.255.224
!  vrrp 2 address-family ipv4
!   address 172.18.0.6 primary
!   priority 110
!   exit-vrrp
!  no shutdown
!
interface Vlan9
 ip address 172.18.1.1 255.255.255.0
 vrrp 9 address-family ipv4
  address 172.18.1.3 primary
  priority 110
  exit-vrrp
 no shutdown
!
interface Vlan10
 ip address 172.18.2.1 255.255.255.0
 vrrp 10 address-family ipv4
  address 172.18.2.3 primary
  priority 110
  exit-vrrp
 no shutdown
!
interface Vlan11
 ip address 172.18.3.1 255.255.255.0
 vrrp 11 address-family ipv4
  address 172.18.3.3 primary
  priority 110
  exit-vrrp
 no shutdown
!
! interface Vlan<TBD_OFFICE_VID>
!  description OFFICE_FLOOR
!  ip address <TBD_OFFICE_IP_1> 255.255.255.0
!  ip helper-address <TBD_DHCP_SERVER>
!  vrrp <TBD_OFFICE_VRID> address-family ipv4
!   address <TBD_OFFICE_VIP> primary
!   priority 110
!   exit-vrrp
!  no shutdown
!
! interface TenGigabitEthernet0/1
!  description to os1-fw01 Te0/2 [10GBASE-SR]
!  switchport
!  switchport mode access
!  switchport access vlan 2
!  no shutdown
!
! interface TenGigabitEthernet0/2
!  description to os1-rt01 Gi0/2 [1000BASE-T]
!  switchport
!  switchport mode access
!  switchport access vlan 2
!  no shutdown
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9-11,300-399
 no shutdown
!
interface TenGigabitEthernet0/23
 description to os1-core02 Te0/23 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9-11,300-399
 channel-group 1 mode active
 no shutdown
!
interface TenGigabitEthernet0/24
 description to os1-core02 Te0/24 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9-11,300-399
 channel-group 1 mode active
 no shutdown
!
! interface Port-channel1
!  switchport trunk allowed vlan add 2
! interface TenGigabitEthernet0/23
!  switchport trunk allowed vlan add 2
! interface TenGigabitEthernet0/24
!  switchport trunk allowed vlan add 2
!
interface TenGigabitEthernet0/3
 description to Osaka-server-1 eth1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11
 spanning-tree portfast trunk
 no shutdown
!
interface TenGigabitEthernet0/4
 description to Osaka-server-2 eth1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11
 spanning-tree portfast trunk
 no shutdown
!
interface TenGigabitEthernet0/5
 description to os1-fmacc01 Te0/1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
! ip route 0.0.0.0 0.0.0.0 172.18.0.1
! ip route 172.17.0.0 255.255.0.0 172.18.0.2
!
! ntp server <TBD_NTP_SERVER>
! logging host <TBD_SYSLOG_SERVER>
! ip name-server <TBD_DNS_SERVER>
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname os1-core01 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-162 | 設定案 |
| ip routing | 【図】GRT・VRRP凡例。【推測】IOS-XE VRRPv3 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| spanning-tree vlan 9-11,300-399 root primary | 【推測】01/02をルート/予備ルートに選択。VLAN2のSTPは保留 | 設定案 |
| vlan 2 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 9 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 10 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 11 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 300-399 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Vlan2 | 【図】EXT IP .4/.5、VIP .6。【指定】VLAN2全通過経路を保留 | コメント雛形 |
| interface Vlan9 | 【論】MGMT CIDR補正 R-001。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan10 | 【図】DMZラベル。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan11 | 【図】COMMONラベル。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan<TBD_OFFICE_VID> | 【図】VLAN300–399、合成図 .x/.x+1 と VIP .3 表現。【論】フロアごとに/24。VIP規則の衝突 R-010/R-012 | コメント雛形 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-580。【指定】EXT両リンクは雛形 R-013。 | コメント雛形 |
| interface TenGigabitEthernet0/2 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-754。【指定】EXT両リンクは雛形 R-013。 | コメント雛形 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface TenGigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-108。【推測】LACP active。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface TenGigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-106。【推測】LACP active。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface Port-channel1 | 【推測】【指定】VLAN2はPo1への結線未確認。EXT設計確定後の追加候補 R-008 | コメント雛形 |
| interface TenGigabitEthernet0/3 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-760。 | 設定案 |
| interface TenGigabitEthernet0/4 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-757。 | 設定案 |
| interface TenGigabitEthernet0/5 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-759。【図】VLAN9とOFFICE。 | 設定案 |
| ip route 0.0.0.0 0.0.0.0 172.18.0.1 | 【論】default→FW、対拠点→拠点間RT。【推測】拠点/16集約。【指定】EXTと合わせて保留 | コメント雛形 |
| ntp server <TBD_NTP_SERVER> | 【論】管理サービスの候補。運用先・VRFを要確認 | コメント雛形 |

### os1-core02

~~~text
! os1-core02 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname os1-core02
!
ip routing
fhrp version vrrp v3
!
spanning-tree mode rapid-pvst
!
spanning-tree vlan 9-11,300-399 root secondary
!
vlan 2
 name EXT
!
vlan 9
 name MGMT
!
vlan 10
 name DMZ
!
vlan 11
 name COMMON
!
vlan 300-399
!
! interface Vlan2
!  description EXT
!  ip address 172.18.0.5 255.255.255.224
!  vrrp 2 address-family ipv4
!   address 172.18.0.6 primary
!   priority 100
!   exit-vrrp
!  no shutdown
!
interface Vlan9
 ip address 172.18.1.2 255.255.255.0
 vrrp 9 address-family ipv4
  address 172.18.1.3 primary
  priority 100
  exit-vrrp
 no shutdown
!
interface Vlan10
 ip address 172.18.2.2 255.255.255.0
 vrrp 10 address-family ipv4
  address 172.18.2.3 primary
  priority 100
  exit-vrrp
 no shutdown
!
interface Vlan11
 ip address 172.18.3.2 255.255.255.0
 vrrp 11 address-family ipv4
  address 172.18.3.3 primary
  priority 100
  exit-vrrp
 no shutdown
!
! interface Vlan<TBD_OFFICE_VID>
!  description OFFICE_FLOOR
!  ip address <TBD_OFFICE_IP_2> 255.255.255.0
!  ip helper-address <TBD_DHCP_SERVER>
!  vrrp <TBD_OFFICE_VRID> address-family ipv4
!   address <TBD_OFFICE_VIP> primary
!   priority 100
!   exit-vrrp
!  no shutdown
!
! interface TenGigabitEthernet0/1
!  description to os1-fw01 Te0/3 [10GBASE-SR]
!  switchport
!  switchport mode access
!  switchport access vlan 2
!  no shutdown
!
! interface TenGigabitEthernet0/2
!  description to os1-rt01 Gi0/3 [1000BASE-T]
!  switchport
!  switchport mode access
!  switchport access vlan 2
!  no shutdown
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9-11,300-399
 no shutdown
!
interface TenGigabitEthernet0/23
 description to os1-core01 Te0/23 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9-11,300-399
 channel-group 1 mode active
 no shutdown
!
interface TenGigabitEthernet0/24
 description to os1-core01 Te0/24 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9-11,300-399
 channel-group 1 mode active
 no shutdown
!
! interface Port-channel1
!  switchport trunk allowed vlan add 2
! interface TenGigabitEthernet0/23
!  switchport trunk allowed vlan add 2
! interface TenGigabitEthernet0/24
!  switchport trunk allowed vlan add 2
!
interface TenGigabitEthernet0/3
 description to Osaka-server-1 eth2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11
 spanning-tree portfast trunk
 no shutdown
!
interface TenGigabitEthernet0/4
 description to Osaka-server-2 eth2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11
 spanning-tree portfast trunk
 shutdown
!
interface TenGigabitEthernet0/5
 description to os1-fmacc02 Te0/1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
! ip route 0.0.0.0 0.0.0.0 172.18.0.1
! ip route 172.17.0.0 255.255.0.0 172.18.0.2
!
! ntp server <TBD_NTP_SERVER>
! logging host <TBD_SYSLOG_SERVER>
! ip name-server <TBD_DNS_SERVER>
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname os1-core02 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-142 | 設定案 |
| ip routing | 【図】GRT・VRRP凡例。【推測】IOS-XE VRRPv3 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| spanning-tree vlan 9-11,300-399 root secondary | 【推測】01/02をルート/予備ルートに選択。VLAN2のSTPは保留 | 設定案 |
| vlan 2 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 9 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 10 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 11 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 300-399 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Vlan2 | 【図】EXT IP .4/.5、VIP .6。【指定】VLAN2全通過経路を保留 | コメント雛形 |
| interface Vlan9 | 【論】MGMT CIDR補正 R-001。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan10 | 【図】DMZラベル。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan11 | 【図】COMMONラベル。【図】.1/.2 と vip .3。【推測】VRID=VLAN、優先度 | 設定案 |
| interface Vlan<TBD_OFFICE_VID> | 【図】VLAN300–399、合成図 .x/.x+1 と VIP .3 表現。【論】フロアごとに/24。VIP規則の衝突 R-010/R-012 | コメント雛形 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-755。【指定】EXT両リンクは雛形 R-013。 | コメント雛形 |
| interface TenGigabitEthernet0/2 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-101。【指定】EXT両リンクは雛形 R-013。 | コメント雛形 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface TenGigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-108。【推測】LACP active。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface TenGigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-106。【推測】LACP active。【図】Po1所属線。同VLANを両端に適用。【推測】02側は対称 R-015。EXTは暫定除外。 | 設定案 |
| interface Port-channel1 | 【推測】【指定】VLAN2はPo1への結線未確認。EXT設計確定後の追加候補 R-008 | コメント雛形 |
| interface TenGigabitEthernet0/3 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-761。 | 設定案 |
| interface TenGigabitEthernet0/4 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-758。【推測】図の開放端はサーバー2 eth2と暫定解釈 R-007。 実配線照合までshutdown。 | 設定案 |
| interface TenGigabitEthernet0/5 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-582。【推測】図Gi0/1は10G凡例と対称性からTe0/5に暫定補正 R-006。 | 設定案 |
| ip route 0.0.0.0 0.0.0.0 172.18.0.1 | 【論】default→FW、対拠点→拠点間RT。【推測】拠点/16集約。【指定】EXTと合わせて保留 | コメント雛形 |
| ntp server <TBD_NTP_SERVER> | 【論】管理サービスの候補。運用先・VRFを要確認 | コメント雛形 |

### os1-fw01

~~~text
! os1-fw01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname os1-fw01
!
interface TenGigabitEthernet0/1
 description to provider-demarc [10GBASE-SR]
 nameif outside
 security-level 0
 ! ip address <TBD_os1_INET_IP> 255.255.255.128
 shutdown
!
! interface BVI2
!  nameif ext
!  security-level <TBD_EXT_SECURITY_LEVEL>
!  ip address 172.18.0.1 255.255.255.224
! interface TenGigabitEthernet0/2
!  description to os1-core01 Te0/1 [10GBASE-SR]
!  nameif ext_link1
!  security-level <TBD_EXT_MEMBER_SECURITY_LEVEL>
!  bridge-group 2
!  no shutdown
! interface TenGigabitEthernet0/3
!  description to os1-core02 Te0/1 [10GBASE-SR]
!  nameif ext_link2
!  security-level <TBD_EXT_MEMBER_SECURITY_LEVEL>
!  bridge-group 2
!  no shutdown
!
! route outside 0.0.0.0 0.0.0.0 <TBD_ISP_GW> 1
! route ext 172.18.0.0 255.255.0.0 172.18.0.6 1
! route ext 172.17.0.0 255.255.0.0 172.18.0.2 1
!
! object network <TBD_NAT_SOURCE_OBJECT>
!  subnet <TBD_NAT_SOURCE_NET> <TBD_NAT_SOURCE_MASK>
!  nat (ext,outside) dynamic interface
! access-list <TBD_ACL_NAME> extended <TBD_ACL_RULE>
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname os1-fw01 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-143 | 設定案 |
| interface TenGigabitEthernet0/1 | 【図】INET 203.0.113.0/25、Te0/1。WAN値未確定 | 設定案 |
| interface BVI2 | 【図】両EXTポートが単一L2＋.1。【推測】ASA routed mode BVI。【指定】両リンク保留 R-013 | コメント雛形 |
| route outside 0.0.0.0 0.0.0.0 <TBD_ISP_GW> 1 | 【論】FW→ISP、ローカル→VRRP VIP、対拠点→拠点間RT。【推測】拠点/16。トラフィック要件とEXT確定後に有効化 | コメント雛形 |
| object network <TBD_NAT_SOURCE_OBJECT> | 【一般】ASAのNAT・ACL雛形。許可条件・NAT対象は設計入力 | コメント雛形 |

### os1-rt01

~~~text
! os1-rt01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname os1-rt01
!
interface GigabitEthernet0/1
 description to provider-demarc [1000BASE-T]
 ! ip address <TBD_os1_INTER_BLDG_IP> 255.255.255.0
 shutdown
!
! interface BDI2
!  ip address 172.18.0.2 255.255.255.224
!  no shutdown
! interface GigabitEthernet0/2
!  description to os1-core01 Te0/2 [1000BASE-T]
!  no ip address
!  service instance 2 ethernet
!   encapsulation untagged
!   bridge-domain 2
!  exit
!  no shutdown
! interface GigabitEthernet0/3
!  description to os1-core02 Te0/2 [1000BASE-T]
!  no ip address
!  service instance 2 ethernet
!   encapsulation untagged
!   bridge-domain 2
!  exit
!  no shutdown
!
! ip route 172.18.0.0 255.255.0.0 172.18.0.6
! ip route 172.17.0.0 255.255.0.0 <TBD_INTER_BLDG_NEXT_HOP>
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname os1-rt01 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-144 | 設定案 |
| interface GigabitEthernet0/1 | 【図】INTER-BLDG 172.16.0.0/24、Gi0/1 | 設定案 |
| interface BDI2 | 【図】両EXTポートと .2（東京はドット欠落 R-009）。【推測】対応IOS-XEのEVC/BDI実装候補。【指定】両リンク保留 R-013 | コメント雛形 |
| ip route 172.18.0.0 255.255.0.0 172.18.0.6 | 【論】自拠点はコアVIP、対拠点はL3接続サービス。【推測】拠点/16。対拠点WANのnext-hopは回線契約次第 | コメント雛形 |

### tk1-sr1acc01

~~~text
! tk1-sr1acc01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-sr1acc01
!
vrf definition Mgmt-vrf
 address-family ipv4
 exit-address-family
!
spanning-tree mode rapid-pvst
!
vlan 10
 name DMZ
!
vlan 11
 name COMMON
!
vlan 100-199
!
vlan 200-299
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/23
 description to tk1-sr1acc02 Te0/23 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 1 mode active
 no shutdown
!
interface TenGigabitEthernet0/24
 description to tk1-sr1acc02 Te0/24 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 1 mode active
 no shutdown
!
interface Port-channel2
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/1
 description to tk1-core01 Te0/3 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface TenGigabitEthernet0/2
 description to tk1-core01 Te0/4 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface TenGigabitEthernet0/3
 description to tk1-svr101 eth1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11
 spanning-tree portfast trunk
 no shutdown
!
interface TenGigabitEthernet0/4
 description to tk1-svr102 eth1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 100-199
 spanning-tree portfast trunk
 no shutdown
!
interface TenGigabitEthernet0/10
 description to tk1-svr108 eth1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 200-299
 spanning-tree portfast trunk
 no shutdown
!
interface GigabitEthernet0/0
 description OOB-MGMT (diagram Mgmt)
 vrf forwarding Mgmt-vrf
 ! ip address <TBD_OOB_IP_tk1-sr1acc01> 255.255.255.0
 shutdown
!
! ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-sr1acc01 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-231 | 設定案 |
| vrf definition Mgmt-vrf | 【図】管理VRF。IOS-XE標準名を使用 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| vlan 10 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 11 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 100-199 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| vlan 200-299 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-32。【推測】LACP active。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-31。【推測】LACP active。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface Port-channel2 | 【図】LAG箱・所属線または図注記。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-33。【推測】LACP active。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/2 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-36。【推測】LACP active。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/3 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-767。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface TenGigabitEthernet0/4 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-763。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface TenGigabitEthernet0/10 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-766。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface GigabitEthernet0/0 | 【図】Mgmtの結線。コアは【推測】管理VRF分離（R-016）。実機既定VRF名を採用 | 設定案 |
| ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3 | 【推測】管理VLANのVIP。OOBアドレス確定後に有効化 | コメント雛形 |

### tk1-sr1acc02

~~~text
! tk1-sr1acc02 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-sr1acc02
!
vrf definition Mgmt-vrf
 address-family ipv4
 exit-address-family
!
spanning-tree mode rapid-pvst
!
vlan 10
 name DMZ
!
vlan 11
 name COMMON
!
vlan 100-199
!
vlan 200-299
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/23
 description to tk1-sr1acc01 Te0/23 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 1 mode active
 no shutdown
!
interface TenGigabitEthernet0/24
 description to tk1-sr1acc01 Te0/24 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 1 mode active
 no shutdown
!
interface Port-channel2
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/1
 description to tk1-core02 Te0/3 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface TenGigabitEthernet0/2
 description to tk1-core02 Te0/4 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface TenGigabitEthernet0/3
 description to tk1-svr101 eth2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11
 spanning-tree portfast trunk
 no shutdown
!
interface TenGigabitEthernet0/4
 description to tk1-svr102 eth2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 100-199
 spanning-tree portfast trunk
 no shutdown
!
interface TenGigabitEthernet0/10
 description to tk1-svr108 eth2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 200-299
 spanning-tree portfast trunk
 no shutdown
!
interface GigabitEthernet0/0
 description OOB-MGMT (diagram Mgmt)
 vrf forwarding Mgmt-vrf
 ! ip address <TBD_OOB_IP_tk1-sr1acc02> 255.255.255.0
 shutdown
!
! ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-sr1acc02 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-392 | 設定案 |
| vrf definition Mgmt-vrf | 【図】管理VRF。IOS-XE標準名を使用 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| vlan 10 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 11 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 100-199 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| vlan 200-299 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-32。【推測】LACP active。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-31。【推測】LACP active。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface Port-channel2 | 【図】LAG箱・所属線または図注記。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-41。【推測】LACP active。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/2 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-43。【推測】LACP active。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/3 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-762。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface TenGigabitEthernet0/4 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-764。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface TenGigabitEthernet0/10 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-765。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface GigabitEthernet0/0 | 【図】Mgmtの結線。コアは【推測】管理VRF分離（R-016）。実機既定VRF名を採用 | 設定案 |
| ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3 | 【推測】管理VLANのVIP。OOBアドレス確定後に有効化 | コメント雛形 |

### tk1-sr2acc01

~~~text
! tk1-sr2acc01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-sr2acc01
!
vrf definition Mgmt-vrf
 address-family ipv4
 exit-address-family
!
spanning-tree mode rapid-pvst
!
vlan 10
 name DMZ
!
vlan 11
 name COMMON
!
vlan 100-199
!
vlan 200-299
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/23
 description to tk1-sr2acc02 Te0/23 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 1 mode active
 no shutdown
!
interface TenGigabitEthernet0/24
 description to tk1-sr2acc02 Te0/24 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 1 mode active
 no shutdown
!
interface Port-channel2
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/1
 description to tk1-core01 Te0/5 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface TenGigabitEthernet0/2
 description to tk1-core01 Te0/6 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface TenGigabitEthernet0/3
 description to tk1-svr201 eth1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11
 spanning-tree portfast trunk
 no shutdown
!
interface TenGigabitEthernet0/4
 description to tk1-svr202 eth1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 100-199
 spanning-tree portfast trunk
 no shutdown
!
interface TenGigabitEthernet0/10
 description to tk1-svr208 eth1 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 200-299
 spanning-tree portfast trunk
 no shutdown
!
interface GigabitEthernet0/0
 description OOB-MGMT (diagram Mgmt)
 vrf forwarding Mgmt-vrf
 ! ip address <TBD_OOB_IP_tk1-sr2acc01> 255.255.255.0
 shutdown
!
! ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-sr2acc01 | 【推測：規則性】R-002/R-003。図の重複名 tk1-sr1acc01 / C社 L2switch 3000-24 | 設定案 |
| vrf definition Mgmt-vrf | 【図】管理VRF。IOS-XE標準名を使用 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| vlan 10 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 11 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 100-199 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| vlan 200-299 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-396。【推測】LACP active。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-395。【推測】LACP active。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface Port-channel2 | 【図】LAG箱・所属線または図注記。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-468。【推測】LACP active。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/2 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-470。【推測】LACP active。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/3 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-448。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface TenGigabitEthernet0/4 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-449。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface TenGigabitEthernet0/10 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-453。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface GigabitEthernet0/0 | 【図】Mgmtの結線。コアは【推測】管理VRF分離（R-016）。実機既定VRF名を採用 | 設定案 |
| ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3 | 【推測】管理VLANのVIP。OOBアドレス確定後に有効化 | コメント雛形 |

### tk1-sr2acc02

~~~text
! tk1-sr2acc02 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-sr2acc02
!
vrf definition Mgmt-vrf
 address-family ipv4
 exit-address-family
!
spanning-tree mode rapid-pvst
!
vlan 10
 name DMZ
!
vlan 11
 name COMMON
!
vlan 100-199
!
vlan 200-299
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/23
 description to tk1-sr2acc01 Te0/23 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 1 mode active
 no shutdown
!
interface TenGigabitEthernet0/24
 description to tk1-sr2acc01 Te0/24 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 1 mode active
 no shutdown
!
interface Port-channel2
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 no shutdown
!
interface TenGigabitEthernet0/1
 description to tk1-core02 Te0/5 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface TenGigabitEthernet0/2
 description to tk1-core02 Te0/6 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11,100-299
 channel-group 2 mode active
 no shutdown
!
interface TenGigabitEthernet0/3
 description to tk1-svr201 eth2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 10,11
 spanning-tree portfast trunk
 no shutdown
!
interface TenGigabitEthernet0/4
 description to tk1-svr202 eth2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 100-199
 spanning-tree portfast trunk
 no shutdown
!
interface TenGigabitEthernet0/10
 description to tk1-svr208 eth2 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 200-299
 spanning-tree portfast trunk
 no shutdown
!
interface GigabitEthernet0/0
 description OOB-MGMT (diagram Mgmt)
 vrf forwarding Mgmt-vrf
 ! ip address <TBD_OOB_IP_tk1-sr2acc02> 255.255.255.0
 shutdown
!
! ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-sr2acc02 | 【推測：規則性】R-002/R-003。図の重複名 tk1-sr1acc02 / C社 L2switch 3000-24 | 設定案 |
| vrf definition Mgmt-vrf | 【図】管理VRF。IOS-XE標準名を使用 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| vlan 10 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 11 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 100-199 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| vlan 200-299 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-396。【推測】LACP active。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-395。【推測】LACP active。【図】ラック内横接続。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface Port-channel2 | 【図】LAG箱・所属線または図注記。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-471。【推測】LACP active。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/2 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-469。【推測】LACP active。【図】コア向け。02の所属は【推測】対称性 R-015。 | 設定案 |
| interface TenGigabitEthernet0/3 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-450。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface TenGigabitEthernet0/4 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-451。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface TenGigabitEthernet0/10 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-452。【図】サーバー役割/所属線。【推測】PortFastはvSwitchが独立したエッジ接続として動作する前提。 | 設定案 |
| interface GigabitEthernet0/0 | 【図】Mgmtの結線。コアは【推測】管理VRF分離（R-016）。実機既定VRF名を採用 | 設定案 |
| ip route vrf Mgmt-vrf 0.0.0.0 0.0.0.0 172.17.1.3 | 【推測】管理VLANのVIP。OOBアドレス確定後に有効化 | コメント雛形 |

### tk1-mgmt01

~~~text
! tk1-mgmt01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-mgmt01
!
spanning-tree mode rapid-pvst
!
vlan 9
 name MGMT
!
interface Vlan9
 description MGMT
 ! ip address <TBD_MGMT_IP_tk1-mgmt01> 255.255.255.0
 shutdown
!
interface GigabitEthernet0/1
 description to tk1-core01 Mgmt [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/2
 description to tk1-core01 Te0/22 [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 no shutdown
!
interface GigabitEthernet0/3
 description to tk1-sr1acc01 Mgmt [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/4
 description to tk1-sr2acc01 Mgmt [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/5
 description to tk1-svr101 BMC [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/6
 description to tk1-svr102 BMC [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/12
 description to tk1-svr108 BMC [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface Port-channel1
 switchport
 switchport mode access
 switchport access vlan 9
 no shutdown
!
interface GigabitEthernet0/47
 description to tk1-mgmt02 Gi0/47 [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 channel-group 1 mode active
 no shutdown
!
interface GigabitEthernet0/48
 description to tk1-mgmt02 Gi0/48 [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 channel-group 1 mode active
 no shutdown
!
! ip default-gateway 172.17.1.3
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-mgmt01 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-360 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| vlan 9 | 【図】セグメントのID・範囲と名称 | 設定案 |
| interface Vlan9 | 【図】インバンド管理 .x。【論】VLAN9のCIDR | 設定案 |
| interface GigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-200。【図】専用管理IF/BMC。 | 設定案 |
| interface GigabitEthernet0/2 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-350。【図】コアのMGMTデータ経路。STP対象。 | 設定案 |
| interface GigabitEthernet0/3 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-338。【図】専用管理IF/BMC。 | 設定案 |
| interface GigabitEthernet0/4 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-440。【図】専用管理IF/BMC。 | 設定案 |
| interface GigabitEthernet0/5 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-303。【図】専用管理IF/BMC。 | 設定案 |
| interface GigabitEthernet0/6 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-305。【図】専用管理IF/BMC。 | 設定案 |
| interface GigabitEthernet0/12 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-307。【図】専用管理IF/BMC。 | 設定案 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】管理SW間Po1は単一VLAN。R-014/R-015。 | 設定案 |
| interface GigabitEthernet0/47 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-334。【推測】LACP active。【図】管理SW間Po1は単一VLAN。R-014/R-015。 | 設定案 |
| interface GigabitEthernet0/48 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-502。【推測】LACP active。【図】管理SW間Po1は単一VLAN。R-014/R-015。 | 設定案 |
| ip default-gateway 172.17.1.3 | 【推測】VLAN9 VIP。管理IP確定後有効化 | コメント雛形 |

### tk1-mgmt02

~~~text
! tk1-mgmt02 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-mgmt02
!
spanning-tree mode rapid-pvst
!
vlan 9
 name MGMT
!
interface Vlan9
 description MGMT
 ! ip address <TBD_MGMT_IP_tk1-mgmt02> 255.255.255.0
 shutdown
!
interface GigabitEthernet0/1
 description to tk1-core02 Mgmt [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/2
 description to tk1-core02 Te0/22 [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 no shutdown
!
interface GigabitEthernet0/3
 description to tk1-sr1acc02 Mgmt [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/4
 description to tk1-sr2acc02 Mgmt [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/5
 description to tk1-svr201 BMC [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/6
 description to tk1-svr202 BMC [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface GigabitEthernet0/12
 description to tk1-svr208 BMC [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
interface Port-channel1
 switchport
 switchport mode access
 switchport access vlan 9
 no shutdown
!
interface GigabitEthernet0/47
 description to tk1-mgmt01 Gi0/47 [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 channel-group 1 mode active
 no shutdown
!
interface GigabitEthernet0/48
 description to tk1-mgmt01 Gi0/48 [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 channel-group 1 mode active
 no shutdown
!
! ip default-gateway 172.17.1.3
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-mgmt02 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-503 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| vlan 9 | 【図】セグメントのID・範囲と名称 | 設定案 |
| interface Vlan9 | 【図】インバンド管理 .x。【論】VLAN9のCIDR | 設定案 |
| interface GigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-345。【図】専用管理IF/BMC。 | 設定案 |
| interface GigabitEthernet0/2 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-357。【図】コアのMGMTデータ経路。STP対象。 | 設定案 |
| interface GigabitEthernet0/3 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-313。【図】専用管理IF/BMC。 | 設定案 |
| interface GigabitEthernet0/4 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-347。【図】専用管理IF/BMC。 | 設定案 |
| interface GigabitEthernet0/5 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-331。【図】専用管理IF/BMC。 | 設定案 |
| interface GigabitEthernet0/6 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-329。【図】専用管理IF/BMC。 | 設定案 |
| interface GigabitEthernet0/12 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-327。【図】専用管理IF/BMC。 | 設定案 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】管理SW間Po1は単一VLAN。R-014/R-015。 | 設定案 |
| interface GigabitEthernet0/47 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-334。【推測】LACP active。【図】管理SW間Po1は単一VLAN。R-014/R-015。 | 設定案 |
| interface GigabitEthernet0/48 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-502。【推測】LACP active。【図】管理SW間Po1は単一VLAN。R-014/R-015。 | 設定案 |
| ip default-gateway 172.17.1.3 | 【推測】VLAN9 VIP。管理IP確定後有効化 | コメント雛形 |

### tk1-fnacc01

~~~text
! tk1-fnacc01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-fnacc01
!
spanning-tree mode rapid-pvst
!
vlan 9
 name MGMT
!
vlan 300-399
!
interface Vlan9
 description MGMT
 ! ip address <TBD_MGMT_IP_tk1-fnacc01> 255.255.255.0
 shutdown
!
interface TenGigabitEthernet0/1
 description to tk1-core01 Te0/7 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
interface GigabitEthernet0/23
 description to tk1-fnacc02 Gi0/23 [1000BASE-T]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 channel-group 1 mode active
 no shutdown
!
interface GigabitEthernet0/24
 description to tk1-fnacc02 Gi0/24 [1000BASE-T]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 channel-group 1 mode active
 no shutdown
!
interface GigabitEthernet0/1
 description to tk1-f6ap01 Gi0/1 [1000BASE-T]
 power inline auto
 shutdown
!
! interface GigabitEthernet0/1
!  switchport mode access
!  switchport access vlan <TBD_AP_ACCESS_VLAN>
!  power inline auto
!  spanning-tree portfast
!  no shutdown
!
interface GigabitEthernet0/2
 description PoE-spare
 shutdown
!
interface range GigabitEthernet0/3 - 20
 description office-endpoints
 shutdown
!
! interface range GigabitEthernet0/3 - 20
!  description to office-endpoints [1000BASE-T]
!  switchport
!  switchport mode access
!  switchport access vlan <TBD_OFFICE_VID>
!  spanning-tree portfast
!  no shutdown
!  no shutdown
!
! ip default-gateway 172.17.1.3
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-fnacc01 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-374 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| vlan 9 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 300-399 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Vlan9 | 【図】インバンド管理 .x。【論】VLAN9 CIDR | 設定案 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-756。【図】VLAN9とOFFICE。02は【推測】対称性。 | 設定案 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-499。【推測】LACP active。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-500。【推測】LACP active。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/1 | 【図】AP収容とPoE。【指定】SSID/管理VLANを確定するまでポート停止 | 設定案 |
| interface GigabitEthernet0/1 | 【図】図ではOFFICE横線1本。【指定】AP管理とSSIDが別VLANの場合はtrunkに変更 | コメント雛形 |
| interface GigabitEthernet0/2 | 【図】PoE予備。【推測】shutdown | 設定案 |
| interface range GigabitEthernet0/3 - 20 | 【図】図示範囲の有線端末。【指定】フロアVLAN確定まで保留 | 設定案 |
| interface range GigabitEthernet0/3 - 20 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-385。【指定】フロアの払い出し後に有効化。 | コメント雛形 |
| ip default-gateway 172.17.1.3 | 【推測】VLAN9 VIP。管理IP確定後有効化 | コメント雛形 |

### tk1-fnacc02

~~~text
! tk1-fnacc02 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname tk1-fnacc02
!
spanning-tree mode rapid-pvst
!
vlan 9
 name MGMT
!
vlan 300-399
!
interface Vlan9
 description MGMT
 ! ip address <TBD_MGMT_IP_tk1-fnacc02> 255.255.255.0
 shutdown
!
interface TenGigabitEthernet0/1
 description to tk1-core02 Te0/7 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
interface GigabitEthernet0/23
 description to tk1-fnacc01 Gi0/23 [1000BASE-T]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 channel-group 1 mode active
 no shutdown
!
interface GigabitEthernet0/24
 description to tk1-fnacc01 Gi0/24 [1000BASE-T]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 channel-group 1 mode active
 no shutdown
!
interface GigabitEthernet0/1
 description to tk1-f6ap02 Gi0/1 [1000BASE-T]
 power inline auto
 shutdown
!
! interface GigabitEthernet0/1
!  switchport mode access
!  switchport access vlan <TBD_AP_ACCESS_VLAN>
!  power inline auto
!  spanning-tree portfast
!  no shutdown
!
interface GigabitEthernet0/2
 description PoE-spare
 shutdown
!
interface range GigabitEthernet0/3 - 20
 description office-endpoints
 shutdown
!
! interface range GigabitEthernet0/3 - 20
!  description to office-endpoints [1000BASE-T]
!  switchport
!  switchport mode access
!  switchport access vlan <TBD_OFFICE_VID>
!  spanning-tree portfast
!  no shutdown
!  no shutdown
!
! ip default-gateway 172.17.1.3
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname tk1-fnacc02 | 【推測：規則性】R-002/R-003。図の重複名 tk1-fnacc01 / C社 L2switch 1000-24 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| vlan 9 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 300-399 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Vlan9 | 【図】インバンド管理 .x。【論】VLAN9 CIDR | 設定案 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-768。【図】VLAN9とOFFICE。02は【推測】対称性。 | 設定案 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-499。【推測】LACP active。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-500。【推測】LACP active。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/1 | 【図】AP収容とPoE。【指定】SSID/管理VLANを確定するまでポート停止 | 設定案 |
| interface GigabitEthernet0/1 | 【図】図ではOFFICE横線1本。【指定】AP管理とSSIDが別VLANの場合はtrunkに変更 | コメント雛形 |
| interface GigabitEthernet0/2 | 【図】PoE予備。【推測】shutdown | 設定案 |
| interface range GigabitEthernet0/3 - 20 | 【図】図示範囲の有線端末。【指定】フロアVLAN確定まで保留 | 設定案 |
| interface range GigabitEthernet0/3 - 20 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-386。【指定】フロアの払い出し後に有効化。 | コメント雛形 |
| ip default-gateway 172.17.1.3 | 【推測】VLAN9 VIP。管理IP確定後有効化 | コメント雛形 |

### os1-fmacc01

~~~text
! os1-fmacc01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname os1-fmacc01
!
spanning-tree mode rapid-pvst
!
vlan 9
 name MGMT
!
vlan 300-399
!
interface Vlan9
 description MGMT
 ! ip address <TBD_MGMT_IP_os1-fmacc01> 255.255.255.0
 shutdown
!
interface TenGigabitEthernet0/1
 description to os1-core01 Te0/5 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
interface GigabitEthernet0/23
 description to os1-fmacc02 Gi0/23 [1000BASE-T]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 channel-group 1 mode active
 no shutdown
!
interface GigabitEthernet0/24
 description to os1-fmacc02 Gi0/24 [1000BASE-T]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 channel-group 1 mode active
 no shutdown
!
interface GigabitEthernet0/1
 description to os1-fmap01 Gi0/1 [1000BASE-T]
 power inline auto
 shutdown
!
! interface GigabitEthernet0/1
!  switchport mode access
!  switchport access vlan <TBD_AP_ACCESS_VLAN>
!  power inline auto
!  spanning-tree portfast
!  no shutdown
!
interface GigabitEthernet0/2
 description PoE-spare
 shutdown
!
interface range GigabitEthernet0/3 - 20
 description office-endpoints
 shutdown
!
! interface range GigabitEthernet0/3 - 20
!  description to office-endpoints [1000BASE-T]
!  switchport
!  switchport mode access
!  switchport access vlan <TBD_OFFICE_VID>
!  spanning-tree portfast
!  no shutdown
!  no shutdown
!
interface GigabitEthernet0/21
 description to Osaka-server-1 BMC [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
! ip default-gateway 172.18.1.3
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname os1-fmacc01 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-521 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| vlan 9 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 300-399 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Vlan9 | 【図】インバンド管理 .x。【論】VLAN9 CIDR | 設定案 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-759。【図】VLAN9とOFFICE。02は【推測】対称性。 | 設定案 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-543。【推測】LACP active。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-544。【推測】LACP active。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/1 | 【図】AP収容とPoE。【指定】SSID/管理VLANを確定するまでポート停止 | 設定案 |
| interface GigabitEthernet0/1 | 【図】図ではOFFICE横線1本。【指定】AP管理とSSIDが別VLANの場合はtrunkに変更 | コメント雛形 |
| interface GigabitEthernet0/2 | 【図】PoE予備。【推測】shutdown | 設定案 |
| interface range GigabitEthernet0/3 - 20 | 【図】図示範囲の有線端末。【指定】フロアVLAN確定まで保留 | 設定案 |
| interface range GigabitEthernet0/3 - 20 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-527。【指定】フロアの払い出し後に有効化。 | コメント雛形 |
| interface GigabitEthernet0/21 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-604。【図】サーバーBMCのVLAN9収容。 | 設定案 |
| ip default-gateway 172.18.1.3 | 【推測】VLAN9 VIP。管理IP確定後有効化 | コメント雛形 |

### os1-fmacc02

~~~text
! os1-fmacc02 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
hostname os1-fmacc02
!
spanning-tree mode rapid-pvst
!
vlan 9
 name MGMT
!
vlan 300-399
!
interface Vlan9
 description MGMT
 ! ip address <TBD_MGMT_IP_os1-fmacc02> 255.255.255.0
 shutdown
!
interface TenGigabitEthernet0/1
 description to os1-core02 Te0/5 [10GBASE-SR]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
interface Port-channel1
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 no shutdown
!
interface GigabitEthernet0/23
 description to os1-fmacc01 Gi0/23 [1000BASE-T]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 channel-group 1 mode active
 no shutdown
!
interface GigabitEthernet0/24
 description to os1-fmacc01 Gi0/24 [1000BASE-T]
 switchport
 switchport mode trunk
 switchport trunk allowed vlan 9,300-399
 channel-group 1 mode active
 no shutdown
!
interface GigabitEthernet0/1
 description to os1-fmap02 Gi0/1 [1000BASE-T]
 power inline auto
 shutdown
!
! interface GigabitEthernet0/1
!  switchport mode access
!  switchport access vlan <TBD_AP_ACCESS_VLAN>
!  power inline auto
!  spanning-tree portfast
!  no shutdown
!
interface GigabitEthernet0/2
 description PoE-spare
 shutdown
!
interface range GigabitEthernet0/3 - 20
 description office-endpoints
 shutdown
!
! interface range GigabitEthernet0/3 - 20
!  description to office-endpoints [1000BASE-T]
!  switchport
!  switchport mode access
!  switchport access vlan <TBD_OFFICE_VID>
!  spanning-tree portfast
!  no shutdown
!  no shutdown
!
interface GigabitEthernet0/21
 description to Osaka-server-2 BMC [1000BASE-T]
 switchport
 switchport mode access
 switchport access vlan 9
 spanning-tree portfast
 no shutdown
!
! ip default-gateway 172.18.1.3
!
end
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| hostname os1-fmacc02 | 【図】ホスト名セル 9BYiFAK1cGA9hBdD1Cum-581 | 設定案 |
| spanning-tree mode rapid-pvst | 【一般】【推測】冗長L2経路 | 設定案 |
| vlan 9 | 【図】セグメントのID・範囲と名称 | 設定案 |
| vlan 300-399 | 【図】セグメントのID・範囲の集約表記 | 設定案 |
| interface Vlan9 | 【図】インバンド管理 .x。【論】VLAN9 CIDR | 設定案 |
| interface TenGigabitEthernet0/1 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-582。【図】VLAN9とOFFICE。02は【推測】対称性。 | 設定案 |
| interface Port-channel1 | 【図】LAG箱・所属線または図注記。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/23 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-543。【推測】LACP active。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/24 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-544。【推測】LACP active。【図】フロアSW間のMGMTとOFFICE。02は【推測】対称性。 | 設定案 |
| interface GigabitEthernet0/1 | 【図】AP収容とPoE。【指定】SSID/管理VLANを確定するまでポート停止 | 設定案 |
| interface GigabitEthernet0/1 | 【図】図ではOFFICE横線1本。【指定】AP管理とSSIDが別VLANの場合はtrunkに変更 | コメント雛形 |
| interface GigabitEthernet0/2 | 【図】PoE予備。【推測】shutdown | 設定案 |
| interface range GigabitEthernet0/3 - 20 | 【図】図示範囲の有線端末。【指定】フロアVLAN確定まで保留 | 設定案 |
| interface range GigabitEthernet0/3 - 20 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-528。【指定】フロアの払い出し後に有効化。 | コメント雛形 |
| interface GigabitEthernet0/21 | 【図】結線 9BYiFAK1cGA9hBdD1Cum-605。【図】サーバーBMCのVLAN9収容。 | 設定案 |
| ip default-gateway 172.18.1.3 | 【推測】VLAN9 VIP。管理IP確定後有効化 | コメント雛形 |

### tk1-f6ap01

~~~text
! tk1-f6ap01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
! Hostname tk1-f6ap01
! Uplink Gi0/1 to tk1-fnacc01 Gi0/1 [1000BASE-T]
! Management VLAN <TBD_AP_MGMT_VLAN>
! Management address or DHCP <TBD_AP_MGMT_ADDRESSING>
! SSID / VLAN bindings <TBD_AP_SSID_VLAN_MAP>
! Controller or standalone mode <TBD_AP_DEPLOYMENT_MODE>
! Vendor model / OS / syntax <TBD_AP_PLATFORM>
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| Hostname tk1-f6ap01 | 【図】機種欄は Wifi AP、IPは .x。同一ページの結線・PoEあり。【指定】機種・SSID・管理VLANを保留。東京名差分 R-004 | コメント雛形 |

### tk1-f6ap02

~~~text
! tk1-f6ap02 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
! Hostname tk1-f6ap02
! Uplink Gi0/1 to tk1-fnacc02 Gi0/1 [1000BASE-T]
! Management VLAN <TBD_AP_MGMT_VLAN>
! Management address or DHCP <TBD_AP_MGMT_ADDRESSING>
! SSID / VLAN bindings <TBD_AP_SSID_VLAN_MAP>
! Controller or standalone mode <TBD_AP_DEPLOYMENT_MODE>
! Vendor model / OS / syntax <TBD_AP_PLATFORM>
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| Hostname tk1-f6ap02 | 【図】機種欄は Wifi AP、IPは .x。同一ページの結線・PoEあり。【指定】機種・SSID・管理VLANを保留。東京名差分 R-004 | コメント雛形 |

### os1-fmap01

~~~text
! os1-fmap01 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
! Hostname os1-fmap01
! Uplink Gi0/1 to os1-fmacc01 Gi0/1 [1000BASE-T]
! Management VLAN <TBD_AP_MGMT_VLAN>
! Management address or DHCP <TBD_AP_MGMT_ADDRESSING>
! SSID / VLAN bindings <TBD_AP_SSID_VLAN_MAP>
! Controller or standalone mode <TBD_AP_DEPLOYMENT_MODE>
! Vendor model / OS / syntax <TBD_AP_PLATFORM>
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| Hostname os1-fmap01 | 【図】機種欄は Wifi AP、IPは .x。同一ページの結線・PoEあり。【指定】機種・SSID・管理VLANを保留。東京名差分 R-004 | コメント雛形 |

### os1-fmap02

~~~text
! os1-fmap02 | BP Data Farm | review draft
! Evidence and open decisions: diagrams_config.md
!
! Hostname os1-fmap02
! Uplink Gi0/1 to os1-fmacc02 Gi0/1 [1000BASE-T]
! Management VLAN <TBD_AP_MGMT_VLAN>
! Management address or DHCP <TBD_AP_MGMT_ADDRESSING>
! SSID / VLAN bindings <TBD_AP_SSID_VLAN_MAP>
! Controller or standalone mode <TBD_AP_DEPLOYMENT_MODE>
! Vendor model / OS / syntax <TBD_AP_PLATFORM>
~~~

| 設定ブロックの先頭行 | 根拠 | 状態 |
| --- | --- | --- |
| Hostname os1-fmap02 | 【図】機種欄は Wifi AP、IPは .x。同一ページの結線・PoEあり。【指定】機種・SSID・管理VLANを保留。東京名差分 R-004 | コメント雛形 |

## 4. 採用した推論

| 項目 | 採用値と理由 | 確認先 |
| --- | --- | --- |
| 拠点集約 | 東京172.17.0.0/16、大阪172.18.0.0/16。管理・DMZ・共通・フロア・業務アプリの各範囲を包含 | 経路広告と回線契約 |
| 静的経路 | 論理図の矢印から、コアのdefaultはFW .1、対拠点はRT .2。FWの自拠点はコアVIP .6、対拠点はRT .2。RTの自拠点はコアVIP .6。すべてVLAN2に依存するためコメント | 経路設計とEXT構成の確定 |
| FHRP | 凡例に従いVRRP。既知VLANのVRIDはVLAN ID。01号機110、02号機100、プリエンプトはVRRPv3の既定値 | 実機・利用OSのVRRP設定 |
| Port-channel／STP | LACP active。スイッチはRapid PVST+。コア01をroot、02をsecondary。サーバーと管理端末はエッジ前提のPortFast | LACPの既存方針、L2ドメイン別のSTPとサーバー側チーミング |
| 02側の描画省略 | 各ペアのポート所属は対称性で補完。東京コア間Po1にVLAN9は直接許可せず、管理SW／フロアSW経由の描画を維持 | 冗長時のVLAN9障害経路 |
| 管理 | コア・ラックのMgmtはIOS-XE標準のMgmt-vrf名へ読み替え。管理のGWは各拠点のVLAN9 VIP | IP管理表と実機管理インターフェース |
| ポート名と結線 | 大阪os1-core02のフロア向けGi0/1はTe0/5を仮置き。開放端Te0/4は第2サーバーのeth2候補としてshutdown | 実配線とポート対応表 |
| FW/RT | FWをASA BVI、RTをIOS-XE BDIの候補で表現。両リンクはコメント、WANポートはIP確定までshutdown | 両機器のL2実装とループ防止設計。ASA BVIとBDIの採用可否 |

## 5. 未確定値

| 決定元 | 対象 | プレースホルダ | 必要な情報 |
| --- | --- | --- | --- |
| IP管理表 | 東京コア・ラックアクセスSWのOOB管理 | <TBD_OOB_IP_機器名> | 東京VLAN9で個別IP。管理VRFは仮定。 |
| IP管理表 | 東京管理SW・両拠点フロアSWのSVI | <TBD_MGMT_IP_機器名> | 拠点ごとのVLAN9で個別IP。 |
| VLAN/IP設計 | APx本番・開発（東京コア） | <TBD_PROD_…> / <TBD_DEV_…> | 個別VID、マスク、01/02実IPとVIP。 |
| フロア設計 | 両拠点コアとフロアSW | <TBD_OFFICE_VID> / <TBD_OFFICE_IP_…> / <TBD_OFFICE_VIP> / <TBD_OFFICE_VRID> | VIDと/24の割当。VIP規則を統一しVRIDを1～255で指定。 |
| 無線設計 | APおよび各フロアSW Gi0/1 | <TBD_AP_…> | AP型番・OS、管理方式、管理VLAN、SSID/VLAN、access/trunkとPoE要件。 |
| 回線契約 | FW outside、RT Gi0/1 | <TBD_拠点_INET_IP> / <TBD_ISP_GW> / <TBD_拠点_INTER_BLDG_IP> / <TBD_INTER_BLDG_NEXT_HOP> | 回線ごとのIP・対向アドレスと、拠点間の経路方式。 |
| セキュリティ設計 | 両FW | <TBD_EXT_…> / <TBD_NAT_…> / <TBD_ACL_…> | セキュリティレベル、NATとACL、許可対象と適用方向。 |
| 運用設計 | 管理サービス | <TBD_NTP_SERVER> / <TBD_SYSLOG_SERVER> / <TBD_DNS_SERVER> / <TBD_DHCP_SERVER> | 設定先・VRF・到達性・DHCPリレー要否。認証とSNMPは運用要件に従う。 |

## 6. チェック実施結果

両端を確定できるスイッチ間のリンクでaccess/trunk、allowed VLANを比較した。VRRPは実IPとVIPのサブネット、実IPの重複を確認した。EXTと割当待ちの個別VLANはテンプレートとしてレビュー対象に含めた。

| ID | チェック | 結果 | 補足 |
| --- | --- | --- | --- |
| N-01 | ホスト名の重複 | 該当あり R-002, R-003 | 条件と暫定扱いは指摘一覧を参照 |
| N-02 | ホスト名の命名規則違反 | 該当あり R-005 | 条件と暫定扱いは指摘一覧を参照 |
| N-03 | ページ間での名前の違い | 該当あり R-004, R-027 | 条件と暫定扱いは指摘一覧を参照 |
| N-04 | ラック・フロア名の重複・誤記 | 該当あり R-025 | 条件と暫定扱いは指摘一覧を参照 |
| N-05 | ポート名の重複（同一機器内） | 該当なし（確認できた範囲） | 同一機器内の重複ポート名なし。大阪のTe0/5仮置きを含む |
| A-01 | セグメント間のアドレス重複・包含 | 該当あり R-001 | 条件と暫定扱いは指摘一覧を参照 |
| A-02 | 拠点ブロック外のアドレス | 該当あり R-001 | 大阪MGMTの図示CIDRが拠点/16外。論理図で補正 |
| A-03 | バッジのIPがサブネット外・ネットワーク/ブロードキャストアドレス | 該当なし（確認できた範囲） | 確定済みIPはサブネット内の利用可能なホストアドレス |
| A-04 | 同一セグメントで同じIPを持つ機器が複数 | 該当なし（確認できた範囲） | 確定済みのSVI実IPは同一セグメント内で一意。共通VIPはペアで共有 |
| A-05 | 冗長ペアのIP規則の不一致 | 該当あり R-010 | 条件と暫定扱いは指摘一覧を参照 |
| A-06 | バッジの表記揺れ | 該当あり R-009 | 条件と暫定扱いは指摘一覧を参照 |
| A-07 | 拠点間で同じアドレスのラベルの使い回し | 該当あり R-001 | 条件と暫定扱いは指摘一覧を参照 |
| V-01 | VLAN ID の重複（異なるセグメント名に同じID） | 該当なし（確認できた範囲） | 同一拠点の別セグメント間でVLAN IDの重複なし |
| V-02 | 同じセグメント名で VLAN ID が拠点・機器によって違う | 該当なし（確認できた範囲） | 図示の番号・範囲を拠点内で維持。拠点ごとのL2は分離 |
| V-03 | ラベルが無い横線、横線につながらないラベル | 該当あり R-021 | 条件と暫定扱いは指摘一覧を参照 |
| V-04 | リンク両端の VLAN 所属の不一致 | 該当なし（確認できた範囲） | 比較可能なスイッチ間でaccess/trunkと許可VLANが一致。EXT・APの保留リンクは比較対象外 |
| V-05 | VLAN の通り道の断絶 | 該当あり R-023 | 条件と暫定扱いは指摘一覧を参照 |
| V-06 | L2 ループ | 該当あり R-013, R-014 | 条件と暫定扱いは指摘一覧を参照 |
| V-07 | VRRP グループ番号の制約 | 該当あり R-012 | 条件と暫定扱いは指摘一覧を参照 |
| P-01 | 線の未接続（片端が図形につながっていない） | 該当あり R-007, R-008, R-020 | 条件と暫定扱いは指摘一覧を参照 |
| P-02 | 1つの物理ポートに複数のケーブル | 該当なし（確認できた範囲） | 物理結線78件で同一端点の重複なし |
| P-03 | ポート名と線種（速度）の矛盾 | 該当あり R-006 | 条件と暫定扱いは指摘一覧を参照 |
| P-04 | 両端のコネクタ・ケーブル種別の不一致 | 該当なし（確認できた範囲） | 図示凡例の端点種別と媒体が適合。Te↔Giの白丸は銅変換前提 |
| P-05 | 機種のポート数・種類との整合 | 該当あり R-024 | 条件と暫定扱いは指摘一覧を参照 |
| P-06 | LAG メンバーの対向不一致 | 該当あり R-024 | 条件と暫定扱いは指摘一覧を参照 |
| P-07 | LAG 番号・メンバー数の両端不一致 | 該当なし（確認できた範囲） | コア間2組、ラック間・コア向け6組、管理SW間1組、フロアSW間2組はいずれも両端2本。LACP番号は局所値 |
| P-08 | 冗長化の片肺 | 該当あり R-006, R-015, R-019 | 条件と暫定扱いは指摘一覧を参照 |
| L-01 | ルーティング箱の無いセグメントにゲートウェイが無い | 該当あり R-023 | 条件と暫定扱いは指摘一覧を参照 |
| L-02 | 冗長ペアの片方にしか SVI/バッジが無い | 該当あり R-023 | 条件と暫定扱いは指摘一覧を参照 |
| L-03 | 冗長化プロトコルの不一致 | 該当あり R-011 | 条件と暫定扱いは指摘一覧を参照 |
| L-04 | 静的経路の next-hop が直接接続セグメント上に無い | 該当あり R-026 | 条件と暫定扱いは指摘一覧を参照 |
| L-05 | 経路の欠落・非対称 | 該当あり R-018, R-026 | 条件と暫定扱いは指摘一覧を参照 |
| L-06 | VRF 間の到達性 | 該当あり R-022 | 条件と暫定扱いは指摘一覧を参照 |
| M-01 | 管理IFの無い機器 | 該当あり R-016, R-022 | 条件と暫定扱いは指摘一覧を参照 |
| M-02 | 管理経路の単一障害点 | 該当あり R-022 | 条件と暫定扱いは指摘一覧を参照 |
| M-03 | OOB とインバンドの混在 | 該当あり R-014, R-022 | 条件と暫定扱いは指摘一覧を参照 |
| M-04 | 管理サービスの所在 | 該当あり R-018, R-022 | 条件と暫定扱いは指摘一覧を参照 |
| X-01 | 合成図と論理構成図のセグメント・アドレス・VLAN の一致 | 該当あり R-010 | 条件と暫定扱いは指摘一覧を参照 |
| X-02 | 合成図と物理構成図の機器・結線の一致 | 該当あり R-008, R-024, R-027 | 条件と暫定扱いは指摘一覧を参照 |
| X-03 | カラー版とモノクロ版のラベル差分 | 該当あり R-025 | 条件と暫定扱いは指摘一覧を参照 |
| D-01 | 凡例に無い色・線種の使用 | 該当あり R-021 | 条件と暫定扱いは指摘一覧を参照 |
| D-02 | 線の交差でつながりが曖昧な箇所 | 該当あり R-020 | 条件と暫定扱いは指摘一覧を参照 |

## 記法の参照先

- [Cisco Catalyst 9300 IOS-XE 17.15 IP Addressing Services](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst9300/software/release/17-15/configuration_guide/ip/b_1715_ip_9300_cg.pdf)
- [Cisco ASA 9.18 General Operations CLI Configuration Guide](https://www.cisco.com/c/en/us/td/docs/security/asa/asa918/configuration/general/asa-918-general-config.pdf)
- [Cisco IOS-XE BDIの設定例](https://www.cisco.com/c/en/us/support/docs/lan-switching/integrated-routing-bridging-irb/200650-Understanding-Bridge-Virtual-Interface.pdf)
