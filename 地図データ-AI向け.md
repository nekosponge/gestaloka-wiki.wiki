# 地図データ（AI向け）

このページは、冒険都市ゲスタロカの全Node（場所）と接続を、AIが読み取るための形式で置いたものです。人間の可読性は考慮していません。

```yaml
dataset: gestaloka-adventure-city-map
worldId: e77030d1-bad3-4657-9f43-3931c3894dea
generated: "2026-12-16"
nodeCount: 869
routesKnownCount: 668
nameOnlyCount: 37
edgeCount: 1814
schema:
  key: node の一意キー。id がある場合は id と同じ。id が無い場合は "name:<名前>"
  id: '"@xxxxxxxx" 形式の短縮ID。null の場所はID未記録で、名前のみ判明している'
  name: 場所の名前。同名の別場所が存在するため、識別は必ず key（または id）で行うこと
  area: 便宜的な区分（世界の正式な地域分けではない）
  routesKnown: その場所で現地の routes を確認済みかどうか
  links: routesKnown=true のとき、その場所から直接移動できる行き先の key の配列（有向）。行き先の key は id または "name:<名前>"
  desc: 場所の短い説明（無い場合は null）
  note: 収集時の補足（任意）
semantics:
  - links は、出発地で確認した routes の記録であり、有向である。逆向きの接続は、行き先側の links を見ること
  - routesKnown=false のとき links は null。これは「行き先が存在しない」ではなく「未収集」を意味する
  - id が null の node は、ほかの場所の routes や記録に名前だけが現れた場所。同名の id つき node と同一の場所を指す旧記録の場合もある
  - 許可制の場所（岩壁の足元の試掘区画 @19b2ffc2、妖精と魔女の拠点 @63a956a8、銀狼のねぐら @7b71c9d2、ミチコ食堂2号店の厨房 @a3062612）は中に入れていないため routesKnown=false
source: 現地での routes 確認の蓄積（2026-11-29〜2026-12-16）
```

## nodes

```json
[
 {
  "key": "@004055c5",
  "id": "@004055c5",
  "name": "稜線の向こうの斜面",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@2b90151e",
   "@b082edaa"
  ],
  "desc": "尾根の高みから稜線を越え、獣道の集まる窪地へ下る斜面だ。"
 },
 {
  "key": "@0081820d",
  "id": "@0081820d",
  "name": "灯台守の炉（第2層・竜の火の奥）",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@3cc8633c",
   "@da1e3a5c"
  ],
  "desc": "竜の火明かりの広間と炉火の底を結ぶ、灯台守の炉の第2層だ。"
 },
 {
  "key": "@00c00228",
  "id": "@00c00228",
  "name": "右の風戸の通路",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@7ab8b65a",
   "@02072748"
  ],
  "desc": "右の風戸の先は、冷気が漂う下り通路に続く。"
 },
 {
  "key": "@0113980d",
  "id": "@0113980d",
  "name": "橋そのものと、橋の先へ続く道",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@02f768cb",
   "@e6b68f36"
  ],
  "desc": "王の忘れ道の広間から橋を渡り、石柱の向こうへ続く道だ。"
 },
 {
  "key": "@011c4188",
  "id": "@011c4188",
  "name": "道の曲がり先",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@be131062",
   "@eccd5b22"
  ],
  "desc": "橋から来た道がここで曲がり、長い一本道が始まる。"
 },
 {
  "key": "@01473ab6",
  "id": "@01473ab6",
  "name": "噴水",
  "area": null,
  "routesKnown": true,
  "links": [
   "@acaf4c78"
  ],
  "desc": null
 },
 {
  "key": "@0195bc93",
  "id": "@0195bc93",
  "name": "裏通りから装い屋へ抜ける小道",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@481b9121",
   "@c5683e34"
  ],
  "desc": "四色広場の裏通りから、装い屋の裏手の路地へ続く小道だ。"
 },
 {
  "key": "@01a12f84",
  "id": "@01a12f84",
  "name": "共用の渡り廊下（渡り廊下荘）",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@cf6dfdc5",
   "@b076da89",
   "@515f3f25",
   "@8fb8b253",
   "@a0509dae",
   "@a3e7a447",
   "@bd149045",
   "@35686cb7",
   "@172dff3c",
   "@3045a7bc",
   "@a5fd08bd",
   "@3af3552d",
   "@433b9989",
   "@5f31e9af",
   "@45ad2e8e",
   "@284965a4",
   "@1379924b",
   "@7ef3ed0b",
   "@05dd3efa",
   "@36426397",
   "@9552d110",
   "@bedd835f",
   "@f8787683",
   "@a23f2a0e",
   "@d888b765",
   "@3f567856",
   "@ebaedff7",
   "@b8fbf977",
   "@5e8069a7",
   "@1639762b",
   "@ba3d8da9",
   "@8219e2e3",
   "@a00a8c98",
   "@767de50a",
   "@bcb8776a",
   "@d7867375",
   "@aeea2f55",
   "@078e40ee",
   "@6b5dadb7",
   "@8e020dbe",
   "@365f286d",
   "@0a09ccfe",
   "@1e8f451d",
   "@1ac46f35",
   "@b49da224",
   "@28319f48",
   "@dba38957",
   "@3f8a2b34",
   "@309b6943",
   "@6e50509d",
   "@b5a1f28a",
   "@c692cd43",
   "@910be27e",
   "@42106414",
   "@4c2a2f29",
   "@f597efe4",
   "@29556f77",
   "@01e73f98",
   "@db5322ff",
   "@42743e2d",
   "@1216ab8c",
   "@9d3b0537",
   "@12cff7ee",
   "@13a352ea",
   "@56b15d9c",
   "@7df4a672",
   "@37074fe6",
   "@fdffd45f",
   "@d14e9fb2",
   "@23256c63",
   "@f87b7550",
   "@fd12ca7d",
   "@9aa2e0a1",
   "@8a4a64dd",
   "@ef663742",
   "@2a8e2ad2",
   "@54c08b97",
   "@4cef93d4",
   "@2a66c38c",
   "@15e80ab3",
   "@a8e80c90",
   "@83e53232",
   "@d1339f08",
   "@0c1fdb0f",
   "@64be312b",
   "@fc3a9da7",
   "@e4ba6b6b",
   "@8b3344f8",
   "@c06a3faa",
   "@407e5361",
   "@3dc46103",
   "@5bbf25bd",
   "@8213f7e6",
   "@09a26c2f",
   "@6a93f997"
  ],
  "desc": "渡り廊下荘の各部屋をつなぎ、屋上や物干し場へも通じる廊下だ。"
 },
 {
  "key": "@01e73f98",
  "id": "@01e73f98",
  "name": "ネフの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したネフの部屋だ。"
 },
 {
  "key": "@01e8930f",
  "id": "@01e8930f",
  "name": "五十三の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@e353713b",
   "@62979b5a"
  ],
  "desc": null
 },
 {
  "key": "@02072748",
  "id": "@02072748",
  "name": "冷気の下り通路",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@ca5f0988",
   "@e944a527",
   "@00c00228"
  ],
  "desc": "右の風戸から続く冷えた下り道は、二本線の先の窪みにも通じる。"
 },
 {
  "key": "@02cba0f7",
  "id": "@02cba0f7",
  "name": "工房「窯と槌」",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@93dbb3ca"
  ],
  "desc": "市内の西街道から立ち寄れる工房「窯と槌」だ。"
 },
 {
  "key": "@02f768cb",
  "id": "@02f768cb",
  "name": "王の忘れ道の奥の広間",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@1b5eb212",
   "@4e1174d5",
   "name:橋そのものと",
   "@0113980d"
  ],
  "desc": "王の忘れ道の奥に広がる広間から、沈む王の墓所と橋へ進める。"
 },
 {
  "key": "@03085f12",
  "id": "@03085f12",
  "name": "帯の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@80eb3a2f",
   "@6aef88f2",
   "@a9f8e70c"
  ],
  "desc": null
 },
 {
  "key": "@032027f3",
  "id": "@032027f3",
  "name": "船着き場の荷揚げ小屋",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@7a26410c"
  ],
  "desc": "船から陸に揚げた荷を一時保管する小屋のようだ。"
 },
 {
  "key": "@032a21a2",
  "id": "@032a21a2",
  "name": "銀狼亭の裏庭",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@6a97af5f"
  ],
  "desc": "銀狼亭の裏手にある、泊まり客がひと息つける庭のようだ。"
 },
 {
  "key": "@03afccb0",
  "id": "@03afccb0",
  "name": "エル・ティターンの炎痕",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@ba0add25",
   "@0af47b26"
  ],
  "desc": "炎獄石碑に至る道に、エル・ティターンの炎が残した焼け跡があるらしい。"
 },
 {
  "key": "@03bb22dc",
  "id": "@03bb22dc",
  "name": "さらに奥の先の裏手の小道",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@f591ee1b",
   "@c4672173"
  ],
  "desc": "空き地へ向かう道から分かれ、家々の裏手を通る小道らしい。"
 },
 {
  "key": "@045efc31",
  "id": "@045efc31",
  "name": "工房街の裏通りから四色広場の裏通りへ抜ける曲がり路地",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@481b9121",
   "@0729780b"
  ],
  "desc": "工房街の裏通りから角を曲がると、四色広場の裏通りに出る。"
 },
 {
  "key": "@04a83556",
  "id": "@04a83556",
  "name": "陽だまりの裏庭",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@31f58d56",
   "@6b012a6b"
  ],
  "desc": "『銀の梟』の建物裏手にあり、塀で囲まれた敷地内の一角。石造りの井戸と林檎の木がある静かな裏庭だ。"
 },
 {
  "key": "@05a98d75",
  "id": "@05a98d75",
  "name": "帯の進み先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7ab91c70",
   "@7a880b42"
  ],
  "desc": null
 },
 {
  "key": "@05dd3efa",
  "id": "@05dd3efa",
  "name": "モカの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@06049c88",
  "id": "@06049c88",
  "name": "商店街の花売りの店先",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb",
   "@0b70bfd5",
   "@a238d3a0"
  ],
  "desc": "古本屋やうでなが商店に近く、色とりどりの花が並ぶようだ。"
 },
 {
  "key": "@062d0dfe",
  "id": "@062d0dfe",
  "name": "広がりの奥の岸道",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@6edf5721",
   "@f5959b71",
   "@f96f9d5f"
  ],
  "desc": "開けた岸辺の奥で、平岩へ向かう道が二手に分かれる。"
 },
 {
  "key": "@063a6318",
  "id": "@063a6318",
  "name": "砂糖を売る荷車",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@1a6687f9",
   "@c32ed3a9"
  ],
  "desc": "四色広場の市で、荷車に積んだ砂糖を売っている。"
 },
 {
  "key": "@06d216d2",
  "id": "@06d216d2",
  "name": "遠い先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@a6880d60",
   "@08957091",
   "@68a22776"
  ],
  "desc": null
 },
 {
  "key": "@07204a51",
  "id": "@07204a51",
  "name": "源流の上の森",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@5f8066f8",
   "@2ad42987",
   "@bf25a6f3"
  ],
  "desc": "雫の庭の上に広がる森から、斜面を登って稜線へ出られる。"
 },
 {
  "key": "@0729780b",
  "id": "@0729780b",
  "name": "工房街の裏通り",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@dbfee91c",
   "@045efc31"
  ],
  "desc": "工房街の裏から曲がり路地を抜けると、四色広場の裏通りに出る。"
 },
 {
  "key": "@078e40ee",
  "id": "@078e40ee",
  "name": "うみの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@080db4e0",
  "id": "@080db4e0",
  "name": "詰所の屋上",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@684f328a",
   "@e33397d2"
  ],
  "desc": "衛兵詰所の屋上から物見やぐらへ上がれる。"
 },
 {
  "key": "@0822db7c",
  "id": "@0822db7c",
  "name": "潮溜まりの白い棚",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@de33564e"
  ],
  "desc": "干潟の岩陰を抜けた先で、白い岩棚に潮が残っているようだ。"
 },
 {
  "key": "@087477c4",
  "id": "@087477c4",
  "name": "先端の向こうの水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@3632e0bd",
   "@a6880d60"
  ],
  "desc": null
 },
 {
  "key": "@088f05a4",
  "id": "@088f05a4",
  "name": "皮なめし職人の工房",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@3a3056ef"
  ],
  "desc": "路地の角を曲がった先に、皮をなめして革に仕上げる工房がある。"
 },
 {
  "key": "@08957091",
  "id": "@08957091",
  "name": "帯の遠い先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@fd31f5b1",
   "@a6880d60",
   "@06d216d2"
  ],
  "desc": null
 },
 {
  "key": "@08e2df8c",
  "id": "@08e2df8c",
  "name": "低い尾根の道",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@86bc22bc",
   "@3da60518"
  ],
  "desc": "岩壁の足元を離れ、低い尾根に沿って進む道だ。"
 },
 {
  "key": "@08e5e91b",
  "id": "@08e5e91b",
  "name": "書庫の最奥の小部屋",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@a6bdac4d"
  ],
  "desc": "図書館の書庫をいちばん奥まで進むと、小部屋がある。"
 },
 {
  "key": "@08fe601e",
  "id": "@08fe601e",
  "name": "王の忘れ道（第1層・傾いた道しるべ）",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@1b5eb212",
   "@c4896b60",
   "@6a97af5f",
   "@505ce9d7",
   "@e8f9480a",
   "@3ff7746c",
   "@975dd242",
   "@9214d91b"
  ],
  "desc": "傾いた道しるべが立つ第1層で、木の上の石橋や奥の通路へ進める。"
 },
 {
  "key": "@090a9a4c",
  "id": "@090a9a4c",
  "name": "炎の傾く脇道",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@e944a527",
   "@e0f8107c"
  ],
  "desc": "奥壁へ続く脇道では、冷たい風にあおられて炎が傾くらしい。"
 },
 {
  "key": "@091cdb9c",
  "id": "@091cdb9c",
  "name": "風鳴りの大穴・内側の二つ目の区画",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@7d59a185"
  ],
  "desc": "大穴の奥にある二つ目の区画にも、風の音が響くらしい。"
 },
 {
  "key": "@09414fc6",
  "id": "@09414fc6",
  "name": "四色広場の朝の市",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@7e2fe722",
   "@d71f38aa",
   "@3e46dee7",
   "@cbe17e60",
   "@9eac1075",
   "@48f6d51a",
   "@44087fb2"
  ],
  "desc": "朝の四色広場には野菜や魚の屋台が出て、噴水沿いにも店が並ぶ。"
 },
 {
  "key": "@099818ab",
  "id": "@099818ab",
  "name": "上流の流れ込み",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@2b3d6067",
   "@6bd93718",
   "@92c25b4a",
   "@283ecdff"
  ],
  "desc": "広場の橋より上流で、別の流れが川に注ぎ込む場所のようだ。"
 },
 {
  "key": "@09a26c2f",
  "id": "@09a26c2f",
  "name": "ハルの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したハルの部屋だ。"
 },
 {
  "key": "@0a09ccfe",
  "id": "@0a09ccfe",
  "name": "サナティアの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@0a50a94a",
  "id": "@0a50a94a",
  "name": "下流の淀み",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@6c9cd34a",
   "name:旧渡しの沈み蔵・舟入れ",
   "@4d851c7e",
   "@ac54df42",
   "@d74e4d05",
   "@cd1b0aac",
   "@47435c90"
  ],
  "desc": "川の流れが緩む一帯で、旧渡しの沈み蔵にも通じている。"
 },
 {
  "key": "@0af47b26",
  "id": "@0af47b26",
  "name": "竜餐の炎獄石碑",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@ba0add25",
   "@03afccb0",
   "@5ccf53a9"
  ],
  "desc": "エル・ティターンの炎痕から竜餐の祭壇へ向かう途中に立つ石碑だ。"
 },
 {
  "key": "@0b113bbf",
  "id": "@0b113bbf",
  "name": "はぴエネ工房",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@d82b8b32",
   "@dbfee91c"
  ],
  "desc": "工房街に面し、ガラス工房の裏の硝子置き場にも通じている。"
 },
 {
  "key": "@0b70bfd5",
  "id": "@0b70bfd5",
  "name": "うでなが商店",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@caf3eeb7",
   "@9729e1eb",
   "@f00d2b33",
   "@c7790154",
   "@bd2399d1",
   "@38475ad7",
   "@06049c88",
   "@3358f842"
  ],
  "desc": "薬局や旅道具の店に近く、工房街や船着き場への道が集まる商店だ。"
 },
 {
  "key": "@0c135fb6",
  "id": "@0c135fb6",
  "name": "大幹を過ぎる石畳の続き",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@808b3f73",
   "@3ff7746c"
  ],
  "desc": "古森の大木の脇を抜けた先にも、石畳の道が続く。"
 },
 {
  "key": "@0c1fdb0f",
  "id": "@0c1fdb0f",
  "name": "ポーの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@0c51be8e",
  "id": "@0c51be8e",
  "name": "湧き水の割れ目の奥",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@45e58144",
   "@fbf9eeee"
  ],
  "desc": "岩の割れ目から水が湧き、さらに奥には深い暗がりが広がる。"
 },
 {
  "key": "@0d2b17c4",
  "id": "@0d2b17c4",
  "name": "勝手口の脇の井戸端",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@3c9b0e4d"
  ],
  "desc": "食堂の勝手口の脇で、厨房に使う水を汲むらしい。"
 },
 {
  "key": "@0d71e162",
  "id": "@0d71e162",
  "name": "船着き場の仕分け場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@0d9d75dd",
  "id": "@0d9d75dd",
  "name": "二階から入る関所",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@1d381282",
   "@e8f9480a"
  ],
  "desc": "木の上の石橋を渡り、二階から入る珍しい関所だ。"
 },
 {
  "key": "@0ddb9f55",
  "id": "@0ddb9f55",
  "name": "噴煙の見晴らし台の先の灰の坂",
  "area": "西方面",
  "routesKnown": true,
  "links": [
   "@e0e48f14",
   "@51fa2c40",
   "@21029fe5"
  ],
  "desc": "噴煙の見晴らし台を過ぎると、岩場へ上る灰の坂が続く。"
 },
 {
  "key": "@0de0c6b4",
  "id": "@0de0c6b4",
  "name": "根元沿いの岸辺",
  "area": null,
  "routesKnown": true,
  "links": [
   "@8f06e5de"
  ],
  "desc": null
 },
 {
  "key": "@0e35d005",
  "id": "@0e35d005",
  "name": "帯の行き先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7ab91c70",
   "@65d750ac"
  ],
  "desc": null
 },
 {
  "key": "@0ee9161b",
  "id": "@0ee9161b",
  "name": "工房街の通り",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@a2dd1f1f",
   "@75230b3a",
   "@93dbb3ca",
   "@53148e66"
  ],
  "desc": "西街道に通じ、鍛冶工房や雨戸を閉ざした作業場が並ぶ通りだ。"
 },
 {
  "key": "@0f0c8ec5",
  "id": "@0f0c8ec5",
  "name": "窯と槌の裏の井戸端",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@74a833a0",
   "@e26c04dc"
  ],
  "desc": "工房裏の井戸端から、壁沿いの小道へ抜けられる。"
 },
 {
  "key": "@0f399f9b",
  "id": "@0f399f9b",
  "name": "銀の梟の2階",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@31f58d56",
   "@6b012a6b",
   "@822511ab"
  ],
  "desc": "一階奥の木製階段を上がった先にある居住・書斎スペース。木製の本棚と、屋根の傾斜を活かした高い位置の大きな窓がある。"
 },
 {
  "key": "@0f8f3073",
  "id": "@0f8f3073",
  "name": "素材屋通りの木工工房",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@b33cbea5"
  ],
  "desc": "材木屋や工具屋と同じ通りにある、木材を加工する工房だ。"
 },
 {
  "key": "@0fc36bea",
  "id": "@0fc36bea",
  "name": "向こうの帯の果て",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7164a2b4",
   "@5958846a"
  ],
  "desc": null
 },
 {
  "key": "@10fae194",
  "id": "@10fae194",
  "name": "広場北通り",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@2ae49a11",
   "@1a6687f9",
   "@fa260f6d",
   "@c3a16b5d",
   "@a1085377",
   "@e33397d2",
   "@56fc3f63",
   "@e0d5b1a0"
  ],
  "desc": "広場の北側を通り、衛兵詰所や街の図書館へ続く道だ。"
 },
 {
  "key": "@1119664b",
  "id": "@1119664b",
  "name": "ガラス工房",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@d82b8b32",
   "@dbfee91c"
  ],
  "desc": "ガラスを加工する工房で、裏手には硝子置き場がある。"
 },
 {
  "key": "@116b4034",
  "id": "@116b4034",
  "name": "公邸の応接の間",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@7bbe0f10"
  ],
  "desc": "ゲスタロカ公邸を訪れた客を迎え、話をするための部屋だ。"
 },
 {
  "key": "@116f15bf",
  "id": "@116f15bf",
  "name": "向こうの先の帯",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7164a2b4"
  ],
  "desc": null
 },
 {
  "key": "@11ad3272",
  "id": "@11ad3272",
  "name": "夜の市の屋台の脇の荷車置き場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@120365d3",
  "id": "@120365d3",
  "name": "帯の伸び先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@4828acab",
   "@163eb34e"
  ],
  "desc": null
 },
 {
  "key": "@1216ab8c",
  "id": "@1216ab8c",
  "name": "Muse智吾郎の部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@122bed69",
  "id": "@122bed69",
  "name": "舟置き場の乾船架",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@12a44b20",
  "id": "@12a44b20",
  "name": "ハルヴァリア天峰一合目・軋み雪の大斜面",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@70868d07",
   "@d59ee97f",
   "@5a6914eb"
  ],
  "desc": "一合目の雪が軋む大斜面を登ると、二合目の樅林に出る。"
 },
 {
  "key": "@12a81621",
  "id": "@12a81621",
  "name": "船着き場の桟橋",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@7a26410c",
   "@6c9cd34a"
  ],
  "desc": "船着き場から川へ張り出す桟橋で、下流の白砂の岸にも通じる。"
 },
 {
  "key": "@12cff7ee",
  "id": "@12cff7ee",
  "name": "ミュゼ子の部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したミュゼ子の部屋だ。"
 },
 {
  "key": "@12d8ef4f",
  "id": "@12d8ef4f",
  "name": "風鳴りの大穴への山道",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@79f7e7d4",
   "@dd321ebc",
   "@890e2dd2",
   "@fc40349a",
   "@9874124f"
  ],
  "desc": "北の街道からモミ林を抜け、風鳴りの大穴の入口へ向かう山道だ。"
 },
 {
  "key": "@1379924b",
  "id": "@1379924b",
  "name": "南街道（市内）",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@9729e1eb",
   "@75050dff",
   "@e334fe31",
   "@25baf1d8",
   "@dda0a345",
   "@30bf9640",
   "@a974802c",
   "@01a12f84",
   "@77600261",
   "@a38a108e",
   "@f60eb193",
   "@949dd279",
   "@302b40bf",
   "@8a53b6b8",
   "@1a6687f9"
  ],
  "desc": "大聖堂や商店街に通じ、工房街への道も分かれる南の大通りだ。"
 },
 {
  "key": "@13a352ea",
  "id": "@13a352ea",
  "name": "デューの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したデューの部屋だ。"
 },
 {
  "key": "@14732c50",
  "id": "@14732c50",
  "name": "三十三の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@4e240f89",
   "@55ec0e9e"
  ],
  "desc": null
 },
 {
  "key": "@14e37fb7",
  "id": "@14e37fb7",
  "name": "橋のたもとの石段の上",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@e8cf6419",
   "@71143ddc",
   "@6bd93718"
  ],
  "desc": "川原へ下りる石段の上で、橋のたもとから小道が先へ続く。"
 },
 {
  "key": "@15cbef52",
  "id": "@15cbef52",
  "name": "衛兵詰所の裁きの間",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@97641d08",
   "@e33397d2"
  ],
  "desc": "衛兵詰所で裁きを行う部屋は、奥の執務室に通じている。"
 },
 {
  "key": "@15e80ab3",
  "id": "@15e80ab3",
  "name": "ネリッサの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@16059f36",
  "id": "@16059f36",
  "name": "夜の市の奥の屋台",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@1639762b",
  "id": "@1639762b",
  "name": "ミリアの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したミリアの部屋だ。"
 },
 {
  "key": "@163eb34e",
  "id": "@163eb34e",
  "name": "突き先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@120365d3",
   "@4828acab",
   "@ba150c73"
  ],
  "desc": null
 },
 {
  "key": "@16d284a9",
  "id": "@16d284a9",
  "name": "帯の先のさらに向こう",
  "area": null,
  "routesKnown": true,
  "links": [
   "@4f719869",
   "@3256d035"
  ],
  "desc": null
 },
 {
  "key": "@16db4dc2",
  "id": "@16db4dc2",
  "name": "大聖堂入口前の伝言板",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "しろりー銀行／白明教大聖堂の入口前"
 },
 {
  "key": "@172dff3c",
  "id": "@172dff3c",
  "name": "知咲の部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面した知咲の部屋だ。"
 },
 {
  "key": "@179a4aac",
  "id": "@179a4aac",
  "name": "下流の葦の茂み",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@18219318",
  "id": "@18219318",
  "name": "根の陰の水源",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@dabae6da"
  ],
  "desc": "大樹の根の陰から湧く水が、根元の流れを生んでいるようだ。"
 },
 {
  "key": "@184b7823",
  "id": "@184b7823",
  "name": "調味料屋の店先",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb"
  ],
  "desc": "商店街の調味料屋の店先で、塩や香辛料が並んでいるようだ。"
 },
 {
  "key": "@1860b3b6",
  "id": "@1860b3b6",
  "name": "結晶採掘所の詰所",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@dc110d6e"
  ],
  "desc": "氷穴の先にある詰所で、結晶を掘る人たちが作業の支度をするらしい。"
 },
 {
  "key": "@197ec1aa",
  "id": "@197ec1aa",
  "name": "商店街裏通りの製本と綴じ直しの工房",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@a238d3a0"
  ],
  "desc": "商店街の裏で、製本や傷んだ本の綴じ直しを請け負う工房らしい。"
 },
 {
  "key": "@19b2ffc2",
  "id": "@19b2ffc2",
  "name": "岩壁の足元の試掘区画",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15"
 },
 {
  "key": "@1a58ba89",
  "id": "@1a58ba89",
  "name": "湿った窪地の先の苔原",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@e6f3c05f"
  ],
  "desc": "大樹の根の間から湿った窪地を越えると、一面に苔が広がる。"
 },
 {
  "key": "@1a65b220",
  "id": "@1a65b220",
  "name": "乾いた泥の帯",
  "area": null,
  "routesKnown": true,
  "links": [
   "@c6e32dd5",
   "@a0ab1d20"
  ],
  "desc": null
 },
 {
  "key": "@1a6687f9",
  "id": "@1a6687f9",
  "name": "四色広場",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@6bd93718",
   "@a1085377",
   "@10fae194",
   "@d71f38aa",
   "@56b9b8f3",
   "@d9b4200e",
   "@c32ed3a9",
   "@1379924b",
   "@93dbb3ca",
   "@ee7583e1",
   "@8ae037eb",
   "@def4ddd6"
  ],
  "desc": "東西南北の街道が集まる、噴水と時計台のある広場だ。"
 },
 {
  "key": "@1a844db3",
  "id": "@1a844db3",
  "name": "果ての先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@263b8802",
   "@bfe23444"
  ],
  "desc": null
 },
 {
  "key": "@1ac46f35",
  "id": "@1ac46f35",
  "name": "ムジーナの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したムジーナの部屋だ。"
 },
 {
  "key": "@1b04e561",
  "id": "@1b04e561",
  "name": "帯の延長の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@56a2b9e9",
   "@20db853b",
   "@e7fc6bc2"
  ],
  "desc": null
 },
 {
  "key": "@1b5eb212",
  "id": "@1b5eb212",
  "name": "王の忘れ道の奥の通路",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@4e1174d5",
   "@c4896b60",
   "@08fe601e",
   "@02f768cb"
  ],
  "desc": "王の忘れ道の奥に延び、広間や沈む王の墓所の入口に通じる通路だ。"
 },
 {
  "key": "@1bf3ba63",
  "id": "@1bf3ba63",
  "name": "工房街の並び",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@e26c04dc"
  ],
  "desc": "「窯と槌」をはじめ、職人たちの工房が軒を連ねる一角だ。"
 },
 {
  "key": "@1c694aeb",
  "id": "@1c694aeb",
  "name": "階段の降り口",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@7730914c",
   "@eae66a4a"
  ],
  "desc": "三本の刻みの先の通路と、風の流れる石の道を結ぶ階段の降り口だ。"
 },
 {
  "key": "@1ca7851b",
  "id": "@1ca7851b",
  "name": "四色広場の夜の市の裏通り",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@1cc2a7b9",
  "id": "@1cc2a7b9",
  "name": "夜の市の奥の露店裏",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@1d381282",
  "id": "@1d381282",
  "name": "道の終わりの庭",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@0d9d75dd"
  ],
  "desc": "二階から入る関所を抜けると、道の終点に庭が広がる。"
 },
 {
  "key": "@1daf1029",
  "id": "@1daf1029",
  "name": "商店街の裏通り",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@af114532",
   "@9729e1eb",
   "@9649a3e9",
   "@61aafdc4",
   "@9f3e042d"
  ],
  "desc": "荷置き場や端材置き場があり、旧市街の裏路地へ抜けられる。"
 },
 {
  "key": "@1deaacea",
  "id": "@1deaacea",
  "name": "沢の下流の小さな流れの先",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@d58f4805",
   "@f6e908b2"
  ],
  "desc": "古森の沢を下り、小さな流れをたどると浅瀬に出る。"
 },
 {
  "key": "@1e0d43c5",
  "id": "@1e0d43c5",
  "name": "帯の残り先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@202b7add",
   "@7a880b42",
   "@7ab91c70"
  ],
  "desc": null
 },
 {
  "key": "@1e42129a",
  "id": "@1e42129a",
  "name": "深い木立の先の街道",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@975dd242",
   "@df147d87"
  ],
  "desc": "東の深い木立を抜けた先で、王の忘れ道へ向かう街道につながる。"
 },
 {
  "key": "@1e8156cb",
  "id": "@1e8156cb",
  "name": "獣道の木立の影の先",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@820a04fe"
  ],
  "desc": "獣道の分岐から木立の方へ進み、木陰を抜けた所だ。"
 },
 {
  "key": "@1e8f451d",
  "id": "@1e8f451d",
  "name": "まゆの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@1eb0f1e5",
  "id": "@1eb0f1e5",
  "name": "石柱のたもと",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@1f144238",
  "id": "@1f144238",
  "name": "素材屋通りの工具屋",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@b33cbea5"
  ],
  "desc": "素材屋通りにある店で、職人向けの工具がそろうらしい。"
 },
 {
  "key": "@1fffe8f8",
  "id": "@1fffe8f8",
  "name": "魔女マノンの工房",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@78cf9528",
   "@dbfee91c",
   "@dce957f4"
  ],
  "desc": "魔女マノンの自室と「歯車の眠る蔵」に通じる工房だ。"
 },
 {
  "key": "@2022232d",
  "id": "@2022232d",
  "name": "氷窟の巣穴",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@9a38b96d",
   "@f50fafaf"
  ],
  "desc": "氷窟の中にある巣穴を抜けると、凍湖の大空洞に出る。"
 },
 {
  "key": "@202b7add",
  "id": "@202b7add",
  "name": "残り先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@97c1d094",
   "@7ab91c70",
   "@1e0d43c5"
  ],
  "desc": null
 },
 {
  "key": "@20db853b",
  "id": "@20db853b",
  "name": "先の先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@1b04e561",
   "@56a2b9e9"
  ],
  "desc": null
 },
 {
  "key": "@20e7a9b3",
  "id": "@20e7a9b3",
  "name": "山裾の分かれ道の先の松林の入口",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@4719735b",
   "@c6ed7798",
   "@6704a4d3",
   "@761e67d6"
  ],
  "desc": "松林の入口で、岩壁沿いの獣道と林を抜けて上流へ出る細道が分かれる。"
 },
 {
  "key": "@21029fe5",
  "id": "@21029fe5",
  "name": "西の街道",
  "area": "西方面",
  "routesKnown": true,
  "links": [
   "@0ddb9f55",
   "@e0e48f14",
   "@51fa2c40",
   "@7087f42a",
   "@93dbb3ca"
  ],
  "desc": "市街から噴煙の見晴らし台やヴァルドの赤台地へ延びる街道だ。"
 },
 {
  "key": "@212c6e5d",
  "id": "@212c6e5d",
  "name": "住宅区",
  "area": null,
  "routesKnown": true,
  "links": [
   "@a7e5e87d",
   "@9e7a9b28",
   "@dffa9745",
   "@def4ddd6",
   "@dc6fe8c0"
  ],
  "desc": null
 },
 {
  "key": "@225a655a",
  "id": "@225a655a",
  "name": "ギルドの奥の依頼控え室",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@732b6dab"
  ],
  "desc": "冒険者ギルドの奥で、依頼人が順番を待つ部屋のようだ。"
 },
 {
  "key": "@22836196",
  "id": "@22836196",
  "name": "拠点裏手の古い荷受け台の跡",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@2289f2f0",
  "id": "@2289f2f0",
  "name": "浅瀬の下流の流れ",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@f6e908b2"
  ],
  "desc": "浅瀬の先も水は流れていくが、道はここまでのようだ。"
 },
 {
  "key": "@22969b81",
  "id": "@22969b81",
  "name": "獣道の奥の水場",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@ab5dc2d6"
  ],
  "desc": "木立の奥にある、獣たちが喉を潤しに訪れる水場らしい。"
 },
 {
  "key": "@23256c63",
  "id": "@23256c63",
  "name": "ちまきの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したちまきの部屋だ。"
 },
 {
  "key": "@234c510c",
  "id": "@234c510c",
  "name": "干潟の開けた先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@75b5b3fd",
   "@e24c2942",
   "@b327e3c1"
  ],
  "desc": null
 },
 {
  "key": "@24997146",
  "id": "@24997146",
  "name": "奥の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@3f8437e2",
   "@a6880d60",
   "@367bde8d"
  ],
  "desc": null
 },
 {
  "key": "@25baf1d8",
  "id": "@25baf1d8",
  "name": "南街道の癒しの間",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@1379924b",
   "@75050dff"
  ],
  "desc": "南街道と白明教大聖堂の両方から入れる癒しの間だ。"
 },
 {
  "key": "@25e3a2ad",
  "id": "@25e3a2ad",
  "name": "五十一の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@fcaf2168",
   "@c43de19a",
   "@e353713b"
  ],
  "desc": null
 },
 {
  "key": "@263b8802",
  "id": "@263b8802",
  "name": "先へ続く帯の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@bfe23444",
   "@86dcc284",
   "@1a844db3"
  ],
  "desc": null
 },
 {
  "key": "@26b39657",
  "id": "@26b39657",
  "name": "革細工の店",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@26c02009",
  "id": "@26c02009",
  "name": "下流の砂州の先の白砂の岸",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@7213a36c"
  ],
  "desc": "下流の砂州を越えると、白い砂に覆われた岸が広がる。"
 },
 {
  "key": "@271b8e9d",
  "id": "@271b8e9d",
  "name": "水路下流の廃工場",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@51fddfae",
   "@c381ee0e",
   "@6b8f6ef1",
   "@949dd279",
   "@80d44328",
   "@54674884",
   "@55d640ab"
  ],
  "desc": "水路下流に残る廃工場で、炉の奥や掘り跡の回廊へ進める。"
 },
 {
  "key": "@272cd696",
  "id": "@272cd696",
  "name": "木工の大工工房",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@31f58d56"
  ],
  "desc": "工房街の職人通りに面した、木工の大工の工房だ。"
 },
 {
  "key": "@273c9592",
  "id": "@273c9592",
  "name": "淵の岩場の奥の岩陰",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@92c25b4a",
   "@7ffeb7af"
  ],
  "desc": "淵に面した岩場の奥にある岩陰で、川辺からも回り込める。"
 },
 {
  "key": "@27563806",
  "id": "@27563806",
  "name": "四十八の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@58bca192",
   "@fe22d439",
   "@96fb8d65"
  ],
  "desc": null
 },
 {
  "key": "@27974297",
  "id": "@27974297",
  "name": "船着き場の南側の舟だまり",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@27a73444",
  "id": "@27a73444",
  "name": "鎖の荷上げ場",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@68517cc9",
   "@e47925b6",
   "@e5723ce1"
  ],
  "desc": "赤い灯の塔に通じる岸辺で、鎖を使って荷を揚げるらしい。"
 },
 {
  "key": "@281d36a7",
  "id": "@281d36a7",
  "name": "時計台の上の鐘楼",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@8ae037eb"
  ],
  "desc": "時計台の上から、四色広場に時を告げる鐘が響くらしい。"
 },
 {
  "key": "@28319f48",
  "id": "@28319f48",
  "name": "クロの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@283ecdff",
  "id": "@283ecdff",
  "name": "流れ込みの奥",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@099818ab",
   "@8dd5b986"
  ],
  "desc": "川への流れ込みを奥にたどると、溝の上流に出る。"
 },
 {
  "key": "@284965a4",
  "id": "@284965a4",
  "name": "渡り廊下の端の洗濯場",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下の端で、住人たちが衣類を洗うようだ。"
 },
 {
  "key": "@28eeb0ce",
  "id": "@28eeb0ce",
  "name": "広場の裏通りから横丁への合流口",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@481b9121"
  ],
  "desc": "四色広場の裏通りは、ここで横丁と合流する。"
 },
 {
  "key": "@29556f77",
  "id": "@29556f77",
  "name": "Q.E.D.の部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@29769570",
  "id": "@29769570",
  "name": "干潟への土の道",
  "area": null,
  "routesKnown": true,
  "links": [
   "@8d7f1f55",
   "@4828acab"
  ],
  "desc": null
 },
 {
  "key": "@2978bdcf",
  "id": "@2978bdcf",
  "name": "写本の修復室",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@a6bdac4d"
  ],
  "desc": "図書館の書庫から入れる、傷んだ写本を繕う部屋だ。"
 },
 {
  "key": "@2a66c38c",
  "id": "@2a66c38c",
  "name": "だがおの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@2a8e2ad2",
  "id": "@2a8e2ad2",
  "name": "うみの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したうみの部屋だ。"
 },
 {
  "key": "@2ad42987",
  "id": "@2ad42987",
  "name": "沢の源流の雫の庭",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@f79727df",
   "@d58f4805",
   "@82b26142",
   "@07204a51"
  ],
  "desc": "沢の源に泉を抱く庭があり、さらに上の森へ進める。"
 },
 {
  "key": "@2ae49a11",
  "id": "@2ae49a11",
  "name": "衛兵詰所の裏の小道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@2b3d6067",
  "id": "@2b3d6067",
  "name": "上流の流れ込みの淵",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@099818ab",
   "@6bd93718",
   "@6704a4d3"
  ],
  "desc": "上流の流れ込みにある淵で、松林を抜ける細道に通じる。"
 },
 {
  "key": "@2b7229fd",
  "id": "@2b7229fd",
  "name": "図書館の二階の閲覧席",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@96639562",
   "@5ee7fafc",
   "@c3a16b5d"
  ],
  "desc": "図書館二階の閲覧席で、そばに「魔法・実用」の書架がある。"
 },
 {
  "key": "@2b7c0cb8",
  "id": "@2b7c0cb8",
  "name": "診療所",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@c7790154",
   "@9729e1eb"
  ],
  "desc": "商店街にある診療所で、診察の後は薬局へ行ける。"
 },
 {
  "key": "@2b90151e",
  "id": "@2b90151e",
  "name": "獣道の集まる窪地",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@3d0340a8",
   "@004055c5",
   "@e659dae5",
   "@d58f4805",
   "@820a04fe"
  ],
  "desc": "古森の沢の近くで、いくつもの獣道がこの窪地に集まる。"
 },
 {
  "key": "@2c2af060",
  "id": "@2c2af060",
  "name": "古森へ続く踏み跡",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@57faf04f",
   "@df147d87"
  ],
  "desc": "東の街道の木立から、古森の大樹が立つ水辺へ踏み跡が続く。"
 },
 {
  "key": "@2c51cb8b",
  "id": "@2c51cb8b",
  "name": "道の先のその先の先",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@dd25bda6"
  ],
  "desc": "橋から延びる道の終点で、来た道を戻るほかないようだ。"
 },
 {
  "key": "@2ca349d4",
  "id": "@2ca349d4",
  "name": "氷の下の川の下流",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@80627f6c",
   "@fffc41b8"
  ],
  "desc": "氷の下を流れる川を下ると、結晶の岸道の奥に出る。"
 },
 {
  "key": "@2d8fdfab",
  "id": "@2d8fdfab",
  "name": "夜の市の乾物屋の裏",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@2db74d30",
  "id": "@2db74d30",
  "name": "沢の奥の倒木場",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@6b1eb0d1",
   "@d58f4805",
   "@a644a64b"
  ],
  "desc": "沢の奥で倒木の隙間を抜けると、小石の岸に出る。"
 },
 {
  "key": "@2e498507",
  "id": "@2e498507",
  "name": "行き先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7ab91c70"
  ],
  "desc": null
 },
 {
  "key": "@2e869223",
  "id": "@2e869223",
  "name": "総合商店「ラ・マンチャ」",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9e9ba277"
  ],
  "desc": "四色広場と商店街を結ぶ横丁で、幅広い品を扱う店だ。"
 },
 {
  "key": "@2e9f5a13",
  "id": "@2e9f5a13",
  "name": "旧市街の裏路地の奥",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@fb0c2fec",
   "@af114532",
   "@3022532a"
  ],
  "desc": "商店街の荷置き場から旧市街に入り、付喪堂の裏へ抜けられる路地だ。"
 },
 {
  "key": "@2eedce7c",
  "id": "@2eedce7c",
  "name": "市場の荷馬車置き場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@2ef1b423",
  "id": "@2ef1b423",
  "name": "公邸の台所",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@7bbe0f10"
  ],
  "desc": "ゲスタロカ公邸で出す食事をここで用意するらしい。"
 },
 {
  "key": "@3022532a",
  "id": "@3022532a",
  "name": "付喪堂の裏手の小道",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@2e9f5a13"
  ],
  "desc": "旧市街の裏路地の奥から、付喪堂の裏手へ続く小道だ。"
 },
 {
  "key": "@302b40bf",
  "id": "@302b40bf",
  "name": "南街道から南の街道の水飲み場への歩行区間",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@3045a7bc",
  "id": "@3045a7bc",
  "name": "マキアの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@309b6943",
  "id": "@309b6943",
  "name": "クレアの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@30bf9640",
  "id": "@30bf9640",
  "name": "工房街『窯と槌』への道",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@8b369f07",
   "@9729e1eb",
   "@1379924b"
  ],
  "desc": "南街道や商店街から工房『窯と槌』へ続く道だ。"
 },
 {
  "key": "@3149d78d",
  "id": "@3149d78d",
  "name": "北の小さな足跡の先の根の広場",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@3d0340a8",
   "@abdc0d37"
  ],
  "desc": "小さな足跡を北へたどると、木の根に囲まれた広場に出るようだ。"
 },
 {
  "key": "@3178e06b",
  "id": "@3178e06b",
  "name": "三十五の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7a6a4fde",
   "@4e240f89"
  ],
  "desc": null
 },
 {
  "key": "@31a34342",
  "id": "@31a34342",
  "name": "東街道の行商の休憩所",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@31b4a3a3",
  "id": "@31b4a3a3",
  "name": "白砂の岸の葦原",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@6c9cd34a"
  ],
  "desc": "下流の白い砂地に葦が群生している。"
 },
 {
  "key": "@31f58d56",
  "id": "@31f58d56",
  "name": "工房街の職人通り",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@e00f050b",
   "@6b012a6b",
   "@04a83556",
   "@88c30f18",
   "@0f399f9b",
   "@7866578a",
   "@63c9571d",
   "@822511ab",
   "@272cd696"
  ],
  "desc": "工房街の外れの粘土場への歩行区間の先にあり、工房が軒を連ねる通りだ。"
 },
 {
  "key": "@3216a793",
  "id": "@3216a793",
  "name": "南の街道の葦原の水辺",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@32299624",
  "id": "@32299624",
  "name": "銀狼亭の客室203号室",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15"
 },
 {
  "key": "@3256d035",
  "id": "@3256d035",
  "name": "曲がりの向こうの帯の先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@16d284a9",
   "@4f719869"
  ],
  "desc": null
 },
 {
  "key": "@3358f842",
  "id": "@3358f842",
  "name": "工房街への通り",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@f00d2b33",
   "@0b70bfd5"
  ],
  "desc": "うでなが商店と、工房『窯と槌』への道を結ぶ通りだ。"
 },
 {
  "key": "@3399964c",
  "id": "@3399964c",
  "name": "四色広場の知らせ板",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@b678a613",
   "@732b6dab",
   "@d9b4200e",
   "@5d223a59",
   "@d24d3448"
  ],
  "desc": "冒険者ギルドの近くにあり、二つの依頼掲示板へ通じている。"
 },
 {
  "key": "@33d8740e",
  "id": "@33d8740e",
  "name": "帯の最先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@5c88b254",
   "@78de0374",
   "@4828acab"
  ],
  "desc": null
 },
 {
  "key": "@34c35ca1",
  "id": "@34c35ca1",
  "name": "針と糸の看板の縫い屋",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@481b9121",
   "@d9517bfb",
   "@89fa79aa"
  ],
  "desc": "針と糸の看板が目印で、服の仕立てや繕いを頼めるらしい。"
 },
 {
  "key": "@34e37e4f",
  "id": "@34e37e4f",
  "name": "川原の奥の葦の影",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@35686cb7",
  "id": "@35686cb7",
  "name": "渡り廊下荘の屋上",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@a4a73767",
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下から上がれ、街を見渡せるようだ。"
 },
 {
  "key": "@3632e0bd",
  "id": "@3632e0bd",
  "name": "向こうの先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@087477c4",
   "@a6880d60",
   "@3f8437e2"
  ],
  "desc": null
 },
 {
  "key": "@36426397",
  "id": "@36426397",
  "name": "しろあんの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@365f286d",
  "id": "@365f286d",
  "name": "ジョニー・シルヴァーハンドの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@367bde8d",
  "id": "@367bde8d",
  "name": "奥の向こうの水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@f6101403",
   "@24997146",
   "@a6880d60"
  ],
  "desc": null
 },
 {
  "key": "@3682fdd4",
  "id": "@3682fdd4",
  "name": "行商小宿",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@f3646443",
   "@3f7ee0c8"
  ],
  "desc": "東街道を行き交う行商人が泊まる小さな宿らしい。"
 },
 {
  "key": "@37074fe6",
  "id": "@37074fe6",
  "name": "島津忠良の部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面した島津忠良の部屋だ。"
 },
 {
  "key": "@37749699",
  "id": "@37749699",
  "name": "四色広場から南街道の掲示板前へ抜ける小道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@380590d2",
  "id": "@380590d2",
  "name": "内側の帯の続き",
  "area": null,
  "routesKnown": true,
  "links": [
   "@4d08f142"
  ],
  "desc": null
 },
 {
  "key": "@38475ad7",
  "id": "@38475ad7",
  "name": "商店街の旅道具を扱う店",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb",
   "@0b70bfd5"
  ],
  "desc": "うでなが商店の近くで、旅に必要な道具をそろえられる店だ。"
 },
 {
  "key": "@38c9c353",
  "id": "@38c9c353",
  "name": "エル・マハギノの雷痕",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@ba0add25",
   "@b78feed3"
  ],
  "desc": "竜餐の石碑の近くに、エル・マハギノの雷が刻んだ痕が残るらしい。"
 },
 {
  "key": "@38f83ac5",
  "id": "@38f83ac5",
  "name": "左の風戸の通路",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@7ab8b65a",
   "@b6b71b33"
  ],
  "desc": "分かれ道で左の風戸を抜けると、ガラス焼きの炉に出る。"
 },
 {
  "key": "@38f8fcb2",
  "id": "@38f8fcb2",
  "name": "帯の果ての果て",
  "area": null,
  "routesKnown": true,
  "links": [
   "@c7db8406",
   "@db912d73"
  ],
  "desc": null
 },
 {
  "key": "@39d12937",
  "id": "@39d12937",
  "name": "河口への土の道",
  "area": null,
  "routesKnown": true,
  "links": [
   "@dd2c2b91",
   "@8d7f1f55"
  ],
  "desc": null
 },
 {
  "key": "@3a3056ef",
  "id": "@3a3056ef",
  "name": "路地の曲がり角の先",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@80470702",
   "@b6a5f6b6",
   "@088f05a4"
  ],
  "desc": "路地を曲がると皮なめし職人の工房があり、道はさらに奥へ続く。"
 },
 {
  "key": "@3ae5fda2",
  "id": "@3ae5fda2",
  "name": "四色広場の裏通りの奥",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@4514db3e",
   "@f04c165e",
   "@481b9121",
   "@d5f4be62",
   "@76cdf84a"
  ],
  "desc": "裏通りの奥で、オニキスの家とミチコ食堂2号店への道が分かれる。"
 },
 {
  "key": "@3af3552d",
  "id": "@3af3552d",
  "name": "ぺぇうさの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@3b3ed184",
  "id": "@3b3ed184",
  "name": "工房街の外れの粘土場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@c654794c"
  ],
  "desc": "工房街の外れで、職人たちが使う粘土を採っているらしい。"
 },
 {
  "key": "@3c7155de",
  "id": "@3c7155de",
  "name": "北の街道の分かれ道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@97955f37",
   "@8c306b5f"
  ],
  "desc": "並木道の北端から坂道へ進む途中にある、北街道の分かれ道だ。"
 },
 {
  "key": "@3c965553",
  "id": "@3c965553",
  "name": "潮待ちの門の向こうの岸辺",
  "area": null,
  "routesKnown": true,
  "links": [
   "@68b2ac9b",
   "@e8e20d56",
   "@65d750ac",
   "@93f0d2b5",
   "@88c81f79",
   "@7a26410c"
  ],
  "desc": null
 },
 {
  "key": "@3c9b0e4d",
  "id": "@3c9b0e4d",
  "name": "食堂の裏手の勝手口",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@4d00fe3a",
   "@e0d5b1a0",
   "@0d2b17c4",
   "@a3062612"
  ],
  "desc": "ミチコ食堂2号店の厨房に通じる裏口で、脇には井戸がある。"
 },
 {
  "key": "@3cc8633c",
  "id": "@3cc8633c",
  "name": "竜の火明かりの広間",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@0081820d",
   "@492bb08d"
  ],
  "desc": "ガラスくずの庭と第2層を結ぶ広間を、竜の火が照らすらしい。"
 },
 {
  "key": "@3d0340a8",
  "id": "@3d0340a8",
  "name": "窪地の北の獣道の先",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@3149d78d",
   "@2b90151e"
  ],
  "desc": "窪地から北へ延びる獣道の先で、小さな足跡が根の広場へ続くらしい。"
 },
 {
  "key": "@3da60518",
  "id": "@3da60518",
  "name": "岩壁の足元の道",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@79f7e7d4",
   "@417e6509",
   "@19b2ffc2",
   "@fbf9eeee",
   "@08e2df8c"
  ],
  "desc": "岩壁の足元から試掘区画や湧き水の細道、低い尾根へ進める。"
 },
 {
  "key": "@3dc46103",
  "id": "@3dc46103",
  "name": "アザミの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したアザミの部屋だ。"
 },
 {
  "key": "@3e243b87",
  "id": "@3e243b87",
  "name": "小屋の裏の木材置き場",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@8ebfaad0"
  ],
  "desc": "船大工の小屋の裏に、船造りに使う木材が積まれているらしい。"
 },
 {
  "key": "@3e46dee7",
  "id": "@3e46dee7",
  "name": "四色広場の朝の市の裏の仕分け場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@3f567856",
  "id": "@3f567856",
  "name": "タイガの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@3f7ee0c8",
  "id": "@3f7ee0c8",
  "name": "東街道",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@c3091423",
   "@3682fdd4"
  ],
  "desc": "橋から東へ延びる街道で、行商小宿に立ち寄れる。"
 },
 {
  "key": "@3f8437e2",
  "id": "@3f8437e2",
  "name": "帯の奥の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@a6880d60",
   "@24997146",
   "@3632e0bd"
  ],
  "desc": null
 },
 {
  "key": "@3f8a2b34",
  "id": "@3f8a2b34",
  "name": "うにの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@3fee9d74",
  "id": "@3fee9d74",
  "name": "素材屋通りの材木屋",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@b33cbea5"
  ],
  "desc": "素材屋通りに店を構え、板材や角材を扱っているらしい。"
 },
 {
  "key": "@3ff7746c",
  "id": "@3ff7746c",
  "name": "エルネスの古森",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@fbdd5f2c",
   "@63a956a8",
   "@08fe601e",
   "@f21d36da",
   "@bd9292e1",
   "@d58f4805",
   "@6a97af5f",
   "@726fc333",
   "@0c135fb6"
  ],
  "desc": "妖精と魔女の拠点があり、王の忘れ道にも通じる古森だ。"
 },
 {
  "key": "@400e976b",
  "id": "@400e976b",
  "name": "船着き場の端の繋船柱の並び",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@407e5361",
  "id": "@407e5361",
  "name": "縷々子の部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@408e9f82",
  "id": "@408e9f82",
  "name": "南の街道の水飲み場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@40a77ecb",
  "id": "@40a77ecb",
  "name": "地図の家の屋根裏資料室",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@ee7583e1"
  ],
  "desc": "地図の家の屋根裏で、古い地図や測量の記録を保管しているらしい。"
 },
 {
  "key": "@40e14241",
  "id": "@40e14241",
  "name": "商店街裏通りの夜回りの詰所",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@44352a4f",
   "@ebc3c57f"
  ],
  "desc": "共同の洗い場と朝の仕込み場の間にある、商店街の夜回りの拠点だ。"
 },
 {
  "key": "@417e6509",
  "id": "@417e6509",
  "name": "岩壁沿いの道の先",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@83316320",
   "@3da60518",
   "@ea524ace"
  ],
  "desc": "岩壁沿いの道は、熱気の立つ岩場と張り出した岩の向こうへ分かれる。"
 },
 {
  "key": "@41ad81be",
  "id": "@41ad81be",
  "name": "商店街の八百屋の店先",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb"
  ],
  "desc": "商店街に面した八百屋の店先で、旬の野菜が並ぶようだ。"
 },
 {
  "key": "@42106414",
  "id": "@42106414",
  "name": "コルスカの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したコルスカの部屋だ。"
 },
 {
  "key": "@4244d9f6",
  "id": "@4244d9f6",
  "name": "五十六の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@6b34b026",
   "@dee68817",
   "@7ab91c70"
  ],
  "desc": null
 },
 {
  "key": "@42743e2d",
  "id": "@42743e2d",
  "name": "行雲の部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面した行雲の部屋だ。"
 },
 {
  "key": "@42d4f8d7",
  "id": "@42d4f8d7",
  "name": "岩礁の先の潮だまり",
  "area": null,
  "routesKnown": true,
  "links": [
   "@e24c2942"
  ],
  "desc": null
 },
 {
  "key": "@433b9989",
  "id": "@433b9989",
  "name": "猫ちゃんの休む場所",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下の一角は、猫のお気に入りの昼寝場所らしい。"
 },
 {
  "key": "@433e9bbe",
  "id": "@433e9bbe",
  "name": "広場の噴水の裏手",
  "area": null,
  "routesKnown": true,
  "links": [
   "@acaf4c78"
  ],
  "desc": null
 },
 {
  "key": "@43cf60cc",
  "id": "@43cf60cc",
  "name": "農場の奥の果樹園",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@44087fb2",
  "id": "@44087fb2",
  "name": "朝の市の魚の屋台",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@44119a95",
  "id": "@44119a95",
  "name": "アトリエ前の共同井戸",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@dbfee91c",
   "@d864d95a"
  ],
  "desc": "錬金アトリエ・ミュゼットの前にある共同の井戸だ。"
 },
 {
  "key": "@44352a4f",
  "id": "@44352a4f",
  "name": "商店街裏通りの共同の洗い場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@af114532",
   "@40e14241"
  ],
  "desc": "商店街の荷置き場と夜回りの詰所の間にある共同の洗い場だ。"
 },
 {
  "key": "@4514db3e",
  "id": "@4514db3e",
  "name": "四色広場の裏通りの奥の先",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@80470702",
   "@f04c165e",
   "@b8ba98a1",
   "@3ae5fda2",
   "@bcfd2080"
  ],
  "desc": "オニキスの家に通じる路地で、家の屋根の上にも出られる。"
 },
 {
  "key": "@45ad2e8e",
  "id": "@45ad2e8e",
  "name": "栞の部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@45b25caa",
  "id": "@45b25caa",
  "name": "公邸の庭",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@7bbe0f10",
   "@4edab7f2"
  ],
  "desc": "ゲスタロカ公邸にある庭で、庭の中に東屋が建っている。"
 },
 {
  "key": "@45e58144",
  "id": "@45e58144",
  "name": "割れ目の深い暗がり",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@0c51be8e"
  ],
  "desc": "湧き水の出る割れ目を奥へたどると、深い暗がりに行き着く。"
 },
 {
  "key": "@463b4b3c",
  "id": "@463b4b3c",
  "name": "渡り廊下荘の付喪堂",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@4719735b",
  "id": "@4719735b",
  "name": "見晴らしの先の山裾の分かれ道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@740593cb",
   "@20e7a9b3"
  ],
  "desc": "北街道の見晴らしのよい所を過ぎると、松林へ向かう道が分かれる。"
 },
 {
  "key": "@47435c90",
  "id": "@47435c90",
  "name": "淀みの葦原の小道",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@0a50a94a"
  ],
  "desc": "淀みのほとりに茂る葦の間を縫う小道だ。"
 },
 {
  "key": "@47607d86",
  "id": "@47607d86",
  "name": "川原の上流の砂州の先",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@481b9121",
  "id": "@481b9121",
  "name": "四色広場の裏通り",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@823bddfc",
   "@c32ed3a9",
   "@c5683e34",
   "@d9517bfb",
   "@0195bc93",
   "@89fa79aa",
   "@3ae5fda2",
   "@76cdf84a",
   "@f35b0dd4",
   "@34c35ca1",
   "@28eeb0ce",
   "@045efc31"
  ],
  "desc": "図書館や縫い屋、工房街へ抜ける路地が集まる裏通りだ。"
 },
 {
  "key": "@4828acab",
  "id": "@4828acab",
  "name": "干潟の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@e8e20d56",
   "@5c88b254",
   "@120365d3",
   "@163eb34e",
   "@29769570",
   "@bfe23444",
   "@ba150c73",
   "@6aef88f2",
   "@78de0374",
   "@68a22776",
   "@33d8740e",
   "@90a616af"
  ],
  "desc": null
 },
 {
  "key": "@484c28ff",
  "id": "@484c28ff",
  "name": "結晶の小道の奥の広がり",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@a777f8c0"
  ],
  "desc": "結晶の小道を奥まで進むと、辺りがぽっかりと開ける。"
 },
 {
  "key": "@48e9fd58",
  "id": "@48e9fd58",
  "name": "ふたつの井戸",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@80627f6c",
   "@552492a2",
   "@aa5b59fc"
  ],
  "desc": "二つの井戸から、氷の下の川や井戸の底の裂け目へ進める。"
 },
 {
  "key": "@48f6d51a",
  "id": "@48f6d51a",
  "name": "朝の市の隅の小さな試食台置き場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@492bb08d",
  "id": "@492bb08d",
  "name": "灯台守の炉（第1層・ガラスくずの庭）",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@3cc8633c",
   "@7ab8b65a",
   "@7087f42a"
  ],
  "desc": "灯台守の炉の第1層にある庭で、広間や風の分かれ道へ進める。"
 },
 {
  "key": "@4a7cda4c",
  "id": "@4a7cda4c",
  "name": "つむぎの倉庫と管理小屋",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@c654794c"
  ],
  "desc": "工房街の外れにつむぎの倉庫があり、管理小屋も併設されている。"
 },
 {
  "key": "@4ac57752",
  "id": "@4ac57752",
  "name": "葦原の水辺から湿原へ抜ける葦の切れ目の小道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@4bdcba4f",
  "id": "@4bdcba4f",
  "name": "川沿いの小道の先の浅瀬",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@4c0cde34",
  "id": "@4c0cde34",
  "name": "獣の水飲み場",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@6250e634"
  ],
  "desc": "獣道の突き当たりで、山の獣たちが水を飲みに集まるらしい。"
 },
 {
  "key": "@4c2a2f29",
  "id": "@4c2a2f29",
  "name": "ミレアの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したミレアの部屋だ。"
 },
 {
  "key": "@4ca737ec",
  "id": "@4ca737ec",
  "name": "商店街のうでなが商店",
  "area": null,
  "routesKnown": true,
  "links": [
   "@56b9b8f3",
   "@9e9ba277"
  ],
  "desc": null
 },
 {
  "key": "@4cafe848",
  "id": "@4cafe848",
  "name": "結晶の育つ岩の空洞",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@55a5a15a",
   "@f42af557"
  ],
  "desc": "古い祠から割れ目の奥へ続く空洞で、岩肌に結晶が育っている。"
 },
 {
  "key": "@4cef93d4",
  "id": "@4cef93d4",
  "name": "セレナの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したセレナの部屋だ。"
 },
 {
  "key": "@4d00fe3a",
  "id": "@4d00fe3a",
  "name": "ミチコ食堂2号店の裏手の小道",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@3c9b0e4d",
   "@e0d5b1a0",
   "@a3062612"
  ],
  "desc": "ミチコ食堂2号店の裏を通り、勝手口や厨房へ続く小道だ。"
 },
 {
  "key": "@4d08f142",
  "id": "@4d08f142",
  "name": "切れ目の内側",
  "area": null,
  "routesKnown": true,
  "links": [
   "@380590d2",
   "@93f0d2b5"
  ],
  "desc": null
 },
 {
  "key": "@4d851c7e",
  "id": "@4d851c7e",
  "name": "淀み下の小橋跡",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@0a50a94a"
  ],
  "desc": "淀みの下流に、小さな橋の跡が残っている。"
 },
 {
  "key": "@4defaca8",
  "id": "@4defaca8",
  "name": "次の橋",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@505ce9d7",
   "@d6a163b6"
  ],
  "desc": "分岐の石の先に架かる橋で、石畳の脇道へも進める。"
 },
 {
  "key": "@4e1174d5",
  "id": "@4e1174d5",
  "name": "沈む王の墓所",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@02f768cb",
   "@797d8128",
   "@f6bc8965",
   "@1b5eb212"
  ],
  "desc": "王の忘れ道の奥の墓所には、重さの増す石段と軽さの増す石段がある。"
 },
 {
  "key": "@4e1a3919",
  "id": "@4e1a3919",
  "name": "忘れ道の果て",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@e8122f4a"
  ],
  "desc": "雫の落ちる小部屋を抜けると、王の忘れ道の終点に着く。"
 },
 {
  "key": "@4e240f89",
  "id": "@4e240f89",
  "name": "三十四の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@3178e06b",
   "@14732c50"
  ],
  "desc": null
 },
 {
  "key": "@4edab7f2",
  "id": "@4edab7f2",
  "name": "公邸の庭の東屋",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@45b25caa"
  ],
  "desc": "公邸の庭に建ち、日差しを避けて休める東屋だ。"
 },
 {
  "key": "@4eeab5da",
  "id": "@4eeab5da",
  "name": "石組みの先の上流の河原の窪み",
  "area": null,
  "routesKnown": true,
  "links": [
   "@e662071d",
   "@56b9b8f3"
  ],
  "desc": null
 },
 {
  "key": "@4f719869",
  "id": "@4f719869",
  "name": "帯の曲がりの向こう",
  "area": null,
  "routesKnown": true,
  "links": [
   "@16d284a9",
   "@6aef88f2",
   "@3256d035"
  ],
  "desc": null
 },
 {
  "key": "@4f878225",
  "id": "@4f878225",
  "name": "死霊術専門店アンデッ堂",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb"
  ],
  "desc": "死霊術に使う道具や書物を扱う専門店らしい。"
 },
 {
  "key": "@505ce9d7",
  "id": "@505ce9d7",
  "name": "分岐の石",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@08fe601e",
   "@4defaca8"
  ],
  "desc": "次の橋へ向かう分かれ道で、この石が目印になるようだ。"
 },
 {
  "key": "@515f3f25",
  "id": "@515f3f25",
  "name": "しろの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@51fa2c40",
  "id": "@51fa2c40",
  "name": "西の街道の噴煙の見晴らし台",
  "area": "西方面",
  "routesKnown": true,
  "links": [
   "@7087f42a",
   "@21029fe5",
   "@0ddb9f55"
  ],
  "desc": "噴煙を望む見晴らし台で、赤台地や灰の坂へ道が分かれる。"
 },
 {
  "key": "@51fddfae",
  "id": "@51fddfae",
  "name": "水路下流の堰跡",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@271b8e9d",
   "@949dd279"
  ],
  "desc": "水車小屋から廃工場へ向かう水路沿いに、古い堰の跡が残る。"
 },
 {
  "key": "@5268109d",
  "id": "@5268109d",
  "name": "まだ先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@61c76046",
   "@56a2b9e9",
   "@f25870b6"
  ],
  "desc": null
 },
 {
  "key": "@53148e66",
  "id": "@53148e66",
  "name": "雨戸の閉じた小さな作業場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@53f0accb",
  "id": "@53f0accb",
  "name": "ハルヴァリア天峰五合目・凍て鐘の大氷壁",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@f0a76d53",
   "@accb0aac"
  ],
  "desc": "四合目の氷洞と六合目の白原の間に、巨大な氷壁がそびえる。"
 },
 {
  "key": "@53fe7ad1",
  "id": "@53fe7ad1",
  "name": "予定地の資材置き場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@c654794c"
  ],
  "desc": "工房街の外れで、これからの工事に備えて資材を集めているらしい。"
 },
 {
  "key": "@5423eafb",
  "id": "@5423eafb",
  "name": "四色広場の夜の市",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@6341cad1",
   "@a102c997",
   "@7260a10d",
   "@83d23585",
   "@d71f38aa",
   "@a86daafc",
   "@16059f36",
   "@1ca7851b",
   "@5e838ae7",
   "@feab5aa6",
   "@a160d74b",
   "@1cc2a7b9",
   "@6158c639",
   "@11ad3272",
   "@e74689be",
   "@2d8fdfab"
  ],
  "desc": "夜の四色広場に屋台が並び、細道を通って裏通りへ抜けられる。"
 },
 {
  "key": "@542e62d4",
  "id": "@542e62d4",
  "name": "粘土場の奥の黒い岩壁",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@69c065c5"
  ],
  "desc": "粘土場の奥で、黒い岩壁が行く手をふさいでいるようだ。"
 },
 {
  "key": "@54674884",
  "id": "@54674884",
  "name": "廃工場の掘り跡回廊",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@271b8e9d"
  ],
  "desc": "水路下流の廃工場に、何かを掘った跡が残る回廊がある。"
 },
 {
  "key": "@54a7d232",
  "id": "@54a7d232",
  "name": "下流の帯の続き",
  "area": null,
  "routesKnown": true,
  "links": [
   "@dd2c2b91",
   "@742c6c04"
  ],
  "desc": null
 },
 {
  "key": "@54c08b97",
  "id": "@54c08b97",
  "name": "空き部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@552492a2",
  "id": "@552492a2",
  "name": "井戸の底の裂け目",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@48e9fd58"
  ],
  "desc": "井戸の底に口を開けた裂け目で、道はここで途切れるようだ。"
 },
 {
  "key": "@55666762",
  "id": "@55666762",
  "name": "沈む王の墓所の最奥",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@797d8128"
  ],
  "desc": "重さの増す石段を進むと、沈む王の墓所の最深部に至る。"
 },
 {
  "key": "@55a5a15a",
  "id": "@55a5a15a",
  "name": "割れ目の奥の結晶の間",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@4cafe848"
  ],
  "desc": "岩の空洞から割れ目を抜けた先に、結晶に囲まれた一室があるようだ。"
 },
 {
  "key": "@55d640ab",
  "id": "@55d640ab",
  "name": "廃工場の北側小部屋",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@271b8e9d"
  ],
  "desc": "水路下流の廃工場の北側に設けられた小部屋だ。"
 },
 {
  "key": "@55ebd540",
  "id": "@55ebd540",
  "name": "四十三の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@f6ab444f",
   "@770d598e"
  ],
  "desc": null
 },
 {
  "key": "@55ec0e9e",
  "id": "@55ec0e9e",
  "name": "水路の曲がり先の点検道",
  "area": null,
  "routesKnown": true,
  "links": [
   "@96fb8d65",
   "@14732c50",
   "@d42182f6"
  ],
  "desc": null
 },
 {
  "key": "@568d544a",
  "id": "@568d544a",
  "name": "橋のたもとの茶店",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@6bd93718"
  ],
  "desc": "広場の橋のたもとで、川を眺めながらお茶を楽しめるようだ。"
 },
 {
  "key": "@56a2b9e9",
  "id": "@56a2b9e9",
  "name": "向こうの向こうの水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@e63e4e65",
   "@bfe23444",
   "@8adad9d0",
   "@e7fc6bc2",
   "@a6880d60",
   "@5268109d",
   "@f25870b6",
   "@61c76046",
   "@20db853b",
   "@7e70675b",
   "@1b04e561",
   "@edc1bd79"
  ],
  "desc": null
 },
 {
  "key": "@56b15d9c",
  "id": "@56b15d9c",
  "name": "ミューズの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@56b9b8f3",
  "id": "@56b9b8f3",
  "name": "広場の噴水",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@c722c988",
   "@d02441c0",
   "@acaf4c78",
   "@4eeab5da",
   "@987f35b5",
   "@4ca737ec",
   "@1a6687f9",
   "@d3867f47",
   "@e662071d"
  ],
  "desc": "四色広場にある噴水で、待ち合わせの目印にもなるようだ。"
 },
 {
  "key": "@56c9289f",
  "id": "@56c9289f",
  "name": "川沿いの北の街道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@79313572",
   "@e3fe36e2",
   "@951051c4"
  ],
  "desc": "川沿いを行く北街道から、深みの下流の岸辺へ下りられる。"
 },
 {
  "key": "@56fc3f63",
  "id": "@56fc3f63",
  "name": "四色広場の衛兵詰所の裏の物置",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@88bd804d",
   "@10fae194"
  ],
  "desc": "広場北通りから入れる、衛兵詰所の裏手の物置だ。"
 },
 {
  "key": "@57541f8e",
  "id": "@57541f8e",
  "name": "風穴の奥の空洞",
  "area": "その他",
  "routesKnown": true,
  "links": [
   "@a8ae3f65"
  ],
  "desc": "岩場の風穴を奥へ進むと、風の音がこだまする空洞に出るようだ。"
 },
 {
  "key": "@57faf04f",
  "id": "@57faf04f",
  "name": "大樹の根元の水際",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@2c2af060",
   "@e6f3c05f"
  ],
  "desc": "古森の踏み跡が大樹の根元で水際に出て、幹の裏手へと続く。"
 },
 {
  "key": "@58bca192",
  "id": "@58bca192",
  "name": "四十九の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@27563806",
   "@fcaf2168"
  ],
  "desc": null
 },
 {
  "key": "@58cf571e",
  "id": "@58cf571e",
  "name": "花壇の奥から水路沿いの道へ抜ける小道",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@987f35b5"
  ],
  "desc": "噴水裏の花壇の奥から、水路沿いの道へ抜けられる小道だ。"
 },
 {
  "key": "@5937f809",
  "id": "@5937f809",
  "name": "商店街の穀物の店",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb"
  ],
  "desc": "商店街の穀物店で、麦や豆などを量り売りしているらしい。"
 },
 {
  "key": "@5958846a",
  "id": "@5958846a",
  "name": "帯の最果ての際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@0fc36bea",
   "@7164a2b4"
  ],
  "desc": null
 },
 {
  "key": "@597fc654",
  "id": "@597fc654",
  "name": "革と木の端材置き場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@e26c04dc"
  ],
  "desc": "工房「窯と槌」で出た革や木の切れ端を集めているようだ。"
 },
 {
  "key": "@5a6914eb",
  "id": "@5a6914eb",
  "name": "ミュゼ子の雪山野営地",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@12a44b20",
   "@a95181c8",
   "@aa5b59fc",
   "@f7d88f8c"
  ],
  "desc": "ミュゼ子の野営地から、天峰一合目や風鳴りの大穴へ向かえる。"
 },
 {
  "key": "@5bb02421",
  "id": "@5bb02421",
  "name": "ハルヴァン連峰の麓",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@79f7e7d4"
  ],
  "desc": "ハルヴァン連峰の山裾で、登山の起点になるようだ。"
 },
 {
  "key": "@5bba3f63",
  "id": "@5bba3f63",
  "name": "山ののど",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@80627f6c"
  ],
  "desc": "氷の下の川から入れる、のどのように狭い岩穴らしい。"
 },
 {
  "key": "@5bbf25bd",
  "id": "@5bbf25bd",
  "name": "リュシアンの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@5c7e6f21",
  "id": "@5c7e6f21",
  "name": "四色広場の噴水の裏手の花壇の奥",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@e0eea32d",
   "@987f35b5"
  ],
  "desc": "四色広場の噴水裏にある花壇の奥から、茂みの向こうへ進める。"
 },
 {
  "key": "@5c88b254",
  "id": "@5c88b254",
  "name": "果ての果ての先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@33d8740e",
   "@4828acab",
   "@68a22776"
  ],
  "desc": null
 },
 {
  "key": "@5ccf53a9",
  "id": "@5ccf53a9",
  "name": "竜餐の祭壇",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@5d21f241",
   "@0af47b26",
   "@b78feed3",
   "@f527ee14",
   "@ba0add25"
  ],
  "desc": "四つの石碑から道が集まる祭壇で、竜餐の儀式を行うらしい。"
 },
 {
  "key": "@5d21f241",
  "id": "@5d21f241",
  "name": "竜餐の終焉石碑",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@5ccf53a9",
   "@ba0add25"
  ],
  "desc": "祭壇と古い巡礼路の間に立ち、竜餐の終焉を伝える石碑らしい。"
 },
 {
  "key": "@5d223a59",
  "id": "@5d223a59",
  "name": "四色広場の討伐依頼掲示板",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@3399964c"
  ],
  "desc": "四色広場の知らせ板のそばにある、討伐依頼専用の掲示板だ。"
 },
 {
  "key": "@5e794ab9",
  "id": "@5e794ab9",
  "name": "四十の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@96fb8d65",
   "@b5a39abd",
   "@b09bb57b"
  ],
  "desc": null
 },
 {
  "key": "@5e8069a7",
  "id": "@5e8069a7",
  "name": "ミューズ・ノクターンの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@5e838ae7",
  "id": "@5e838ae7",
  "name": "夜の市の屋台の並びの先",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@5ee7fafc",
  "id": "@5ee7fafc",
  "name": "図書館の三階",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@c3a16b5d",
   "@2b7229fd"
  ],
  "desc": "二階の閲覧席からさらに上がれる図書館の三階だ。"
 },
 {
  "key": "@5ef66836",
  "id": "@5ef66836",
  "name": "木工の作業場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@dbfee91c"
  ],
  "desc": "木工職人が木材を切ったり削ったりする作業場のようだ。"
 },
 {
  "key": "@5f31e9af",
  "id": "@5f31e9af",
  "name": "渡り廊下荘の裏の物置",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@ea935bad",
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の裏手にある物置で、奥には小部屋がある。"
 },
 {
  "key": "@5f8066f8",
  "id": "@5f8066f8",
  "name": "源流の奥の森",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@07204a51",
   "@bf25a6f3"
  ],
  "desc": "源流の奥に広がる森を抜けると、斜面の上の稜線に出る。"
 },
 {
  "key": "@60a8adbf",
  "id": "@60a8adbf",
  "name": "旅人の宿",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@1a6687f9",
   "@75f79b88",
   "@9daf885d"
  ],
  "desc": "東街道や四色広場から立ち寄れる、中庭と馬小屋のある宿だ。"
 },
 {
  "key": "@60e6f382",
  "id": "@60e6f382",
  "name": "鍛錬場",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@e33397d2"
  ],
  "desc": "詰所の衛兵たちが日々体を鍛える場所らしい。"
 },
 {
  "key": "@6158c639",
  "id": "@6158c639",
  "name": "夜の市の端の空き地",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@61aafdc4",
  "id": "@61aafdc4",
  "name": "娼館",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@1daf1029"
  ],
  "desc": "商店街の裏通りに面して建つ娼館だ。"
 },
 {
  "key": "@61c76046",
  "id": "@61c76046",
  "name": "まだ先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@e7fc6bc2",
   "@5268109d",
   "@56a2b9e9"
  ],
  "desc": null
 },
 {
  "key": "@6218e111",
  "id": "@6218e111",
  "name": "詰所の裏の訓練場",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@e33397d2"
  ],
  "desc": "衛兵たちが詰所の裏で集団訓練を行うらしい。"
 },
 {
  "key": "@6250e634",
  "id": "@6250e634",
  "name": "水飲み場の獣道",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@4c0cde34",
   "@da8d2487"
  ],
  "desc": "氷の下の川岸から、水飲み場まで獣が踏み固めた道が続くようだ。"
 },
 {
  "key": "@62979b5a",
  "id": "@62979b5a",
  "name": "五十四の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@6b34b026",
   "@01e8930f"
  ],
  "desc": null
 },
 {
  "key": "@62fc573b",
  "id": "@62fc573b",
  "name": "舟乗りの詰所",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@7a26410c"
  ],
  "desc": "舟乗りたちが船着き場で待機するための詰所だ。"
 },
 {
  "key": "@6341cad1",
  "id": "@6341cad1",
  "name": "夜の市の屋台裏の荷置き場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@637ebf38",
  "id": "@637ebf38",
  "name": "船着き場の屋台",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@7a26410c",
   "@a07b3eda"
  ],
  "desc": "船着き場に出ている屋台で、裏手には焚き火場がある。"
 },
 {
  "key": "@63a956a8",
  "id": "@63a956a8",
  "name": "妖精と魔女の拠点",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15"
 },
 {
  "key": "@63c9571d",
  "id": "@63c9571d",
  "name": "鍛冶屋「窯と槌」",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@31f58d56"
  ],
  "desc": "工房街の職人通りに面した鍛冶屋だ。"
 },
 {
  "key": "@63e2c332",
  "id": "@63e2c332",
  "name": "船着き場の荷揚げ小屋裏",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@7a26410c"
  ],
  "desc": "船着き場から回り込める、荷揚げ小屋の裏手だ。"
 },
 {
  "key": "@64464ce9",
  "id": "@64464ce9",
  "name": "詰所の奥の物置小屋",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@e33397d2"
  ],
  "desc": "衛兵詰所の奥にあり、備品をしまっておく小屋らしい。"
 },
 {
  "key": "@64be312b",
  "id": "@64be312b",
  "name": "モヤの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@65d750ac",
  "id": "@65d750ac",
  "name": "伸び先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@0e35d005",
   "@3c965553"
  ],
  "desc": null
 },
 {
  "key": "@6704a4d3",
  "id": "@6704a4d3",
  "name": "松林を抜けて上流へ出る細道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@2b3d6067",
   "@20e7a9b3"
  ],
  "desc": "山裾の松林を抜け、上流の流れ込みにある淵へ続く細道だ。"
 },
 {
  "key": "@684f328a",
  "id": "@684f328a",
  "name": "屋上の物見やぐら",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@080db4e0"
  ],
  "desc": "衛兵詰所の屋上に立つ、街を見渡すためのやぐらだ。"
 },
 {
  "key": "@68517cc9",
  "id": "@68517cc9",
  "name": "潮の引く道",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@e47925b6",
   "@27a73444",
   "@de33564e"
  ],
  "desc": "潮が引くと、小舟の岸から干潟の岩陰へ道が現れるらしい。"
 },
 {
  "key": "@686ccb68",
  "id": "@686ccb68",
  "name": "川原の下流の岸辺",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@68893c67",
  "id": "@68893c67",
  "name": "古本屋の奥の書棚",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@a238d3a0",
   "@a2e0f012"
  ],
  "desc": "古本屋の奥にある書棚には、古書や写本が並んでいるらしい。"
 },
 {
  "key": "@68a22776",
  "id": "@68a22776",
  "name": "帯の果ての果ての水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@5c88b254",
   "@4828acab",
   "@06d216d2"
  ],
  "desc": null
 },
 {
  "key": "@68b2ac9b",
  "id": "@68b2ac9b",
  "name": "最奥の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@93f0d2b5",
   "@cdfc5092",
   "@3c965553",
   "@d15efa35"
  ],
  "desc": null
 },
 {
  "key": "@69c065c5",
  "id": "@69c065c5",
  "name": "岩場わきの粘土場",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@542e62d4",
   "@856cf28f"
  ],
  "desc": "赤い岩場の脇に粘土場があり、奥には黒い岩壁がある。"
 },
 {
  "key": "@6a46db33",
  "id": "@6a46db33",
  "name": "川の曲がり角を見下ろす古い街道の合流点",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@6a93f997",
  "id": "@6a93f997",
  "name": "Doroの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したDoroの部屋だ。"
 },
 {
  "key": "@6a97af5f",
  "id": "@6a97af5f",
  "name": "銀狼亭",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@3ff7746c",
   "@032a21a2",
   "@08fe601e",
   "@81abf8cc",
   "@7b71c9d2",
   "@6e936f1d"
  ],
  "desc": "エルネスの古森と王の忘れ道を結ぶ、食堂付きの宿らしい。"
 },
 {
  "key": "@6aef88f2",
  "id": "@6aef88f2",
  "name": "水際の帯の続き",
  "area": null,
  "routesKnown": true,
  "links": [
   "@4f719869",
   "@03085f12",
   "@4828acab"
  ],
  "desc": null
 },
 {
  "key": "@6b012a6b",
  "id": "@6b012a6b",
  "name": "魔道具店『銀の梟』",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@0f399f9b",
   "@31f58d56",
   "@88c30f18",
   "@04a83556"
  ],
  "desc": "工房街の職人通りから一本入った静かな路地裏にある、深い藍色の壁と大きな出窓を備えた重厚な木造建築だ。"
 },
 {
  "key": "@6b1eb0d1",
  "id": "@6b1eb0d1",
  "name": "倒木の隙間の先の小石の岸",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@2db74d30",
   "@a6bc83be",
   "@c1edd3e7"
  ],
  "desc": "倒木の隙間を抜けた小石の岸で、上流へ向かう道が二手に分かれる。"
 },
 {
  "key": "@6b34b026",
  "id": "@6b34b026",
  "name": "五十五の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7ab91c70",
   "@4244d9f6",
   "@62979b5a"
  ],
  "desc": null
 },
 {
  "key": "@6b5dadb7",
  "id": "@6b5dadb7",
  "name": "渡り廊下荘",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84",
   "@463b4b3c"
  ],
  "desc": "共用の渡り廊下で各部屋を結び、付喪堂も備えた共同住宅だ。"
 },
 {
  "key": "@6b636974",
  "id": "@6b636974",
  "name": "冷気の底の曲がり",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@e944a527"
  ],
  "desc": "冷えた通路を下りきった曲がり角で、道は途切れるようだ。"
 },
 {
  "key": "@6b8f6ef1",
  "id": "@6b8f6ef1",
  "name": "廃工場わきの砂州",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@271b8e9d"
  ],
  "desc": "水路の下流で、廃工場の脇に砂州が張り出しているようだ。"
 },
 {
  "key": "@6bac455d",
  "id": "@6bac455d",
  "name": "光のすじの行き先",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@c4896b60",
   "@eae66a4a"
  ],
  "desc": "光のすじをたどると、三本の刻みの先の通路へ進める。"
 },
 {
  "key": "@6bd93718",
  "id": "@6bd93718",
  "name": "広場の橋",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@71143ddc",
   "@6ef2fd11",
   "@7a26410c",
   "@92c25b4a",
   "@2b3d6067",
   "@9e5cc2fd",
   "@1a6687f9",
   "@6cfbd20e",
   "@afdef8c8",
   "@e7d43747",
   "@14e37fb7",
   "@c3091423",
   "@099818ab",
   "@568d544a"
  ],
  "desc": "四色広場と船着き場を結び、たもとから川原へ下りられる橋だ。"
 },
 {
  "key": "@6c9cd34a",
  "id": "@6c9cd34a",
  "name": "下流の白砂の岸",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@7a26410c",
   "@0a50a94a",
   "@12a81621",
   "@31b4a3a3",
   "@be43d931"
  ],
  "desc": "船着き場の下流に広がる白砂の岸で、葦原や貝殻の吹き溜まりがある。"
 },
 {
  "key": "@6ca9831b",
  "id": "@6ca9831b",
  "name": "川辺の葦原",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@91af5d74"
  ],
  "desc": "灯火のギルドの拠点の裏手で、川岸に葦が生い茂っている。"
 },
 {
  "key": "@6cfbd20e",
  "id": "@6cfbd20e",
  "name": "月明かりの橋のたもと",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@6bd93718"
  ],
  "desc": "月明かりに照らされた橋のたもとで、川面が銀色に輝くらしい。"
 },
 {
  "key": "@6d85604b",
  "id": "@6d85604b",
  "name": "船着き場の水路",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@6dd2dfc5",
  "id": "@6dd2dfc5",
  "name": "石畳の小道の突き当たり",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@e8cf6419"
  ],
  "desc": "石段の上から続く石畳の小道は、ここで行き止まりになる。"
 },
 {
  "key": "@6e02e3c8",
  "id": "@6e02e3c8",
  "name": "三十八の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@b5a39abd",
   "@b170d2e6"
  ],
  "desc": null
 },
 {
  "key": "@6e50509d",
  "id": "@6e50509d",
  "name": "町子の部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@6e6d8878",
  "id": "@6e6d8878",
  "name": "キリコ先生の診療所",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb"
  ],
  "desc": "商店街にあり、キリコ先生が病気やけがを診る診療所だ。"
 },
 {
  "key": "@6e936f1d",
  "id": "@6e936f1d",
  "name": "銀狼亭の食堂",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@6a97af5f"
  ],
  "desc": "銀狼亭の宿泊客が食事をしながら旅の話を交わす場所らしい。"
 },
 {
  "key": "@6ea3b430",
  "id": "@6ea3b430",
  "name": "スーパーセクシーランド",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@6edf5721",
  "id": "@6edf5721",
  "name": "岸道の小さな広がり",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@062d0dfe",
   "@fffc41b8"
  ],
  "desc": "結晶の岸道がここで少し広がり、さらに奥まで道が続く。"
 },
 {
  "key": "@6ef2fd11",
  "id": "@6ef2fd11",
  "name": "橋のたもとの水辺",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@6bd93718"
  ],
  "desc": "広場の橋のたもとで、川の流れを間近に見られる水辺だ。"
 },
 {
  "key": "@6f61bf63",
  "id": "@6f61bf63",
  "name": "工房街の仕入れ先",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@8455f0c8"
  ],
  "desc": "工房街の素材屋が、店に並べる品を仕入れる場所らしい。"
 },
 {
  "key": "@70218758",
  "id": "@70218758",
  "name": "商店街裏通りの紙と墨の店",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@a238d3a0"
  ],
  "desc": "古本屋の店先から裏通りに入ると、紙と墨を扱う店がある。"
 },
 {
  "key": "@70868d07",
  "id": "@70868d07",
  "name": "ハルヴァリア天峰二合目・雪囲いの樅林",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@a545e575",
   "@9e938cbd",
   "@12a44b20",
   "@d59ee97f"
  ],
  "desc": "二合目の樅林で、氷河へ向かう道と林の奥へ入る道が分かれる。"
 },
 {
  "key": "@7087f42a",
  "id": "@7087f42a",
  "name": "ヴァルドの赤台地",
  "area": "西方面",
  "routesKnown": true,
  "links": [
   "@21029fe5",
   "name:灯台守の炉"
  ],
  "desc": "西の街道の先に広がり、灯台守の炉へと続く赤い台地だ。"
 },
 {
  "key": "@71143ddc",
  "id": "@71143ddc",
  "name": "旧・広場の橋の下の川原",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@686ccb68",
   "@47607d86",
   "@925971c4",
   "@af5f7c61",
   "@a440031d",
   "@179a4aac",
   "@6bd93718",
   "@34e37e4f",
   "@14e37fb7",
   "@d8d352c7"
  ],
  "desc": "広場の橋の下に広がり、砂州や葦の茂みへ抜けられる川原だ。"
 },
 {
  "key": "@7164a2b4",
  "id": "@7164a2b4",
  "name": "果ての向こうの水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@0fc36bea",
   "@116f15bf",
   "@5958846a",
   "@bfe23444"
  ],
  "desc": null
 },
 {
  "key": "@7213a36c",
  "id": "@7213a36c",
  "name": "下流の砂州",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@26c02009",
   "@d28a5964",
   "@e7d43747",
   "@ceb40082"
  ],
  "desc": "橋の下の川原から下流へ進むと、白砂の岸に通じる砂州に出る。"
 },
 {
  "key": "@7260a10d",
  "id": "@7260a10d",
  "name": "夜の市の片隅の水飲み場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@726fc333",
  "id": "@726fc333",
  "name": "東の街道",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@c7e98e9a",
   "@def4ddd6",
   "@3ff7746c",
   "@9ffee063",
   "@753478e6",
   "@ddcd75b5"
  ],
  "desc": "エルネスの古森に通じる街道で、道沿いには茶屋跡や花の窪地がある。"
 },
 {
  "key": "@72af013f",
  "id": "@72af013f",
  "name": "ハルヴァリア天峰七合目・風忘れの岩屋",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@f50fafaf",
   "@accb0aac",
   "@e89f2933"
  ],
  "desc": "八合目の刃稜に挑む前に、七合目の岩屋で風をしのげるようだ。"
 },
 {
  "key": "@72fa30aa",
  "id": "@72fa30aa",
  "name": "工房の奥の窯場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@e26c04dc"
  ],
  "desc": "工房「窯と槌」の奥に、窯を据えた作業場がある。"
 },
 {
  "key": "@732b6dab",
  "id": "@732b6dab",
  "name": "冒険者ギルド",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@daf93429",
   "@80a1b4ac",
   "@d9b4200e",
   "@c4e81498",
   "@3399964c",
   "@c64d7abf",
   "@225a655a"
  ],
  "desc": "裏に訓練場があり、奥に依頼の控え室を備えた冒険者の拠点だ。"
 },
 {
  "key": "@740593cb",
  "id": "@740593cb",
  "name": "北街道の並木の先の見晴らし",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@9cc136a7",
   "@4719735b"
  ],
  "desc": "北街道の並木を抜けた見晴らしのよい場所から、山裾へ向かえる。"
 },
 {
  "key": "@742c6c04",
  "id": "@742c6c04",
  "name": "帯の曲がりの先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@b03ee07f",
   "@54a7d232"
  ],
  "desc": null
 },
 {
  "key": "@74a833a0",
  "id": "@74a833a0",
  "name": "井戸端の裏手の壁際の小道",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@0f0c8ec5"
  ],
  "desc": "「窯と槌」の裏の井戸端から、壁に沿って小道が延びている。"
 },
 {
  "key": "@75050dff",
  "id": "@75050dff",
  "name": "しろりー銀行",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@e1e8c632",
   "@88afe7f5",
   "@8d5e7be4",
   "@1379924b",
   "@25baf1d8"
  ],
  "desc": "南街道に立つ白明教の大聖堂で、祈りの間と癒しの間がある。"
 },
 {
  "key": "@75230b3a",
  "id": "@75230b3a",
  "name": "鍛冶工房",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@0ee9161b"
  ],
  "desc": "工房街の通りに面し、熱した金属を打って加工する工房だ。"
 },
 {
  "key": "@753478e6",
  "id": "@753478e6",
  "name": "東の街道の先",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@75a867b3",
  "id": "@75a867b3",
  "name": "氷の下の川の上流",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@ff41a161",
   "@80627f6c"
  ],
  "desc": "氷の下の流れをさかのぼると、氷の奥の水源にたどり着く。"
 },
 {
  "key": "@75b5b3fd",
  "id": "@75b5b3fd",
  "name": "干潟の帯の先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@234c510c",
   "@a0ab1d20"
  ],
  "desc": null
 },
 {
  "key": "@75d64257",
  "id": "@75d64257",
  "name": "氷殻の這い原",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@accb0aac"
  ],
  "desc": "六合目の白原を外れた先は、硬い氷の殻を這って進む場所らしい。"
 },
 {
  "key": "@75f79b88",
  "id": "@75f79b88",
  "name": "旅人の宿の中庭",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@60a8adbf"
  ],
  "desc": "旅人の宿にある中庭で、宿泊客が静かにひと息つけるようだ。"
 },
 {
  "key": "@761e67d6",
  "id": "@761e67d6",
  "name": "岩壁の奥の黒い窪みの前",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@c6ed7798",
   "@20e7a9b3"
  ],
  "desc": "岩壁の奥にある黒い窪みの前からは、獣道を通らずに松林へ戻れる。"
 },
 {
  "key": "@767bf7ee",
  "id": "@767bf7ee",
  "name": "船着き場の脇の網干し場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@767de50a",
  "id": "@767de50a",
  "name": "みゆの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@76c4d0a5",
  "id": "@76c4d0a5",
  "name": "広場の噴水の水の流れ",
  "area": null,
  "routesKnown": true,
  "links": [
   "@acaf4c78"
  ],
  "desc": null
 },
 {
  "key": "@76cdf84a",
  "id": "@76cdf84a",
  "name": "裏通りの奥からミチコ食堂2号店へ抜ける小道",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@3ae5fda2",
   "@481b9121"
  ],
  "desc": "四色広場の裏通りの奥からミチコ食堂2号店へ抜ける小道だ。"
 },
 {
  "key": "@770d598e",
  "id": "@770d598e",
  "name": "四十二の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@55ebd540",
   "@b09bb57b"
  ],
  "desc": null
 },
 {
  "key": "@7730914c",
  "id": "@7730914c",
  "name": "風の流れる石の道",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@f382f80c",
   "@b872fbf5",
   "@1c694aeb"
  ],
  "desc": "階段の降り口と小広間を結ぶ石の道を、風が吹き抜ける。"
 },
 {
  "key": "@77600261",
  "id": "@77600261",
  "name": "注文帳の店 セリオ",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "name:南街道"
  ],
  "desc": "南街道沿いにあり、客の注文を帳面に書き留める店のようだ。"
 },
 {
  "key": "@77934769",
  "id": "@77934769",
  "name": "薬草屋",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@987f35b5"
  ],
  "desc": "広場の噴水裏にある花壇から行ける、薬草を扱う店だ。"
 },
 {
  "key": "@78156318",
  "id": "@78156318",
  "name": "塀に沿った小道の先",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@c4672173"
  ],
  "desc": "塀に沿って進んだ先で、小道は行き止まりになるようだ。"
 },
 {
  "key": "@7866578a",
  "id": "@7866578a",
  "name": "工作室",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@31f58d56",
   "@88c30f18"
  ],
  "desc": "地下室からつながる奥の区画にある、細かな作業や調整を行うための工作室だ。"
 },
 {
  "key": "@78cf9528",
  "id": "@78cf9528",
  "name": "マノンの自室",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@78de0374",
  "id": "@78de0374",
  "name": "最先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@33d8740e",
   "@4828acab",
   "@ba150c73"
  ],
  "desc": null
 },
 {
  "key": "@79313572",
  "id": "@79313572",
  "name": "辻の先の北の街道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@56c9289f",
   "@8c306b5f"
  ],
  "desc": "辻の先で、北街道が坂道から川沿いへと延びる。"
 },
 {
  "key": "@79772fcc",
  "id": "@79772fcc",
  "name": "奥の休み処",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@797d8128",
  "id": "@797d8128",
  "name": "重さの増す石段",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@4e1174d5",
   "@55666762"
  ],
  "desc": "墓所の最奥に近づくほど、体が重くなる石段らしい。"
 },
 {
  "key": "@79f7e7d4",
  "id": "@79f7e7d4",
  "name": "ハルヴァン連峰",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@12d8ef4f",
   "@aa5b59fc",
   "@9874124f",
   "@5bb02421",
   "@3da60518",
   "@efbf3f81"
  ],
  "desc": "街の北に連なる山々で、山頂や風鳴りの大穴の雪道へ進める。"
 },
 {
  "key": "@7a1bbe35",
  "id": "@7a1bbe35",
  "name": "四十五の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@96fb8d65",
   "@950a0aac",
   "@f6ab444f"
  ],
  "desc": null
 },
 {
  "key": "@7a26410c",
  "id": "@7a26410c",
  "name": "船着き場",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@12a81621",
   "@aa2f0f9c",
   "@637ebf38",
   "@6bd93718",
   "@62fc573b",
   "@63e2c332",
   "@e24c2942",
   "@6c9cd34a",
   "@88c81f79",
   "@122bed69",
   "@27974297",
   "@88bfd522",
   "@400e976b",
   "@9e5cc2fd",
   "@767bf7ee",
   "@fd5683dc",
   "@3c965553",
   "@032027f3",
   "@0d71e162",
   "@8ebfaad0",
   "@caf3eeb7",
   "@92c25b4a",
   "@e5347295",
   "@6ea3b430",
   "@dbfee91c",
   "@6d85604b",
   "@c88d99d0"
  ],
  "desc": "桟橋や舟だまりを備え、屋台や舟乗りの詰所がある船着き場だ。"
 },
 {
  "key": "@7a5e1eb2",
  "id": "@7a5e1eb2",
  "name": "農業区",
  "area": "西方面",
  "routesKnown": true,
  "links": [
   "name:西街道",
   "@a5f1e101"
  ],
  "desc": "西街道から入る農業区で、ハマオ農場へ通じている。"
 },
 {
  "key": "@7a6a4fde",
  "id": "@7a6a4fde",
  "name": "三十六の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@96fb8d65",
   "@3178e06b",
   "@b170d2e6"
  ],
  "desc": null
 },
 {
  "key": "@7a880b42",
  "id": "@7a880b42",
  "name": "進み先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7ab91c70",
   "@1e0d43c5",
   "@05a98d75"
  ],
  "desc": null
 },
 {
  "key": "@7ab8b65a",
  "id": "@7ab8b65a",
  "name": "風の分かれ道",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@38f83ac5",
   "@b6b71b33",
   "@00c00228",
   "@492bb08d"
  ],
  "desc": "左右の風戸へ道が分かれ、ガラス焼きの炉にも通じている。"
 },
 {
  "key": "@7ab91c70",
  "id": "@7ab91c70",
  "name": "浅瀬の先の開けた水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@97c1d094",
   "@05a98d75",
   "@1e0d43c5",
   "@2e498507",
   "@7a880b42",
   "@4244d9f6",
   "@0e35d005",
   "@dee68817",
   "@202b7add",
   "@96fb8d65",
   "@6b34b026"
  ],
  "desc": null
 },
 {
  "key": "@7b71c9d2",
  "id": "@7b71c9d2",
  "name": "銀狼のねぐら",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15"
 },
 {
  "key": "@7bbe0f10",
  "id": "@7bbe0f10",
  "name": "ゲスタロカ公邸",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@911f3dd7",
   "@45b25caa",
   "@a1085377",
   "@ad3804b4",
   "@2ef1b423",
   "@116b4034"
  ],
  "desc": "北街道沿いの公邸で、庭や応接の間、エルヴィラの自室がある。"
 },
 {
  "key": "@7bfe7ebe",
  "id": "@7bfe7ebe",
  "name": "中庭の奥の読書の東屋",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@925cdd70"
  ],
  "desc": "図書館の中庭の奥で、日差しを避けて本を読める東屋だ。"
 },
 {
  "key": "@7c984752",
  "id": "@7c984752",
  "name": "岸辺の帯の続き",
  "area": null,
  "routesKnown": true,
  "links": [
   "@8f06e5de",
   "@93f0d2b5"
  ],
  "desc": null
 },
 {
  "key": "@7d59a185",
  "id": "@7d59a185",
  "name": "風鳴りの大穴・内側の最初の区画",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@091cdb9c",
   "@fc40349a"
  ],
  "desc": "風鳴りの大穴に入って最初に通る区画で、奥に二つ目の区画が続く。"
 },
 {
  "key": "@7df4a672",
  "id": "@7df4a672",
  "name": "ミュゼの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@7e19bf9f",
  "id": "@7e19bf9f",
  "name": "獣道の茂みの先",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@820a04fe"
  ],
  "desc": "分かれ道から茂みを抜けた先で、獣道は途切れるようだ。"
 },
 {
  "key": "@7e2fe722",
  "id": "@7e2fe722",
  "name": "朝の市の噴水沿いの屋台",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@7e603205",
  "id": "@7e603205",
  "name": "右へ曲がる石畳",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@91afd8af",
   "@ba75b821"
  ],
  "desc": "草木の間で右へ折れた石畳は、その先で元の道に合流する。"
 },
 {
  "key": "@7e70675b",
  "id": "@7e70675b",
  "name": "続く先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@f25870b6",
   "@e63e4e65",
   "@56a2b9e9"
  ],
  "desc": null
 },
 {
  "key": "@7eccb79e",
  "id": "@7eccb79e",
  "name": "銀狼亭の客室201号室",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@7ef3ed0b",
  "id": "@7ef3ed0b",
  "name": "アリスの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@7f851277",
  "id": "@7f851277",
  "name": "沢のほとりの苔むす岩場",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@d58f4805"
  ],
  "desc": "古森の沢沿いに苔むした岩場が広がる。"
 },
 {
  "key": "@7ffeb7af",
  "id": "@7ffeb7af",
  "name": "上流の淵の岩場",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@a4f654f2",
   "@92c25b4a",
   "@273c9592"
  ],
  "desc": "上流の淵に面した岩場から、対岸の岩棚や奥の岩陰へ進める。"
 },
 {
  "key": "@80470702",
  "id": "@80470702",
  "name": "四色広場の裏通りの奥の先のさらに奥",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@bcfd2080",
   "@4514db3e",
   "@3a3056ef"
  ],
  "desc": "裏通りの奥深くで、突き当たりへ向かう道と角を曲がる道が分かれる。"
 },
 {
  "key": "@80627f6c",
  "id": "@80627f6c",
  "name": "氷の下の川",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@2ca349d4",
   "@48e9fd58",
   "@75a867b3",
   "@5bba3f63",
   "@da8d2487"
  ],
  "desc": "氷の下を流れる川に沿って、上流へも下流へも進める。"
 },
 {
  "key": "@808b3f73",
  "id": "@808b3f73",
  "name": "木の幹の先の石畳",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@fed96d68",
   "@0c135fb6"
  ],
  "desc": "木の幹を過ぎると、さらに大木の脇を通る石畳が続く。"
 },
 {
  "key": "@80a1b4ac",
  "id": "@80a1b4ac",
  "name": "冒険者ギルドの裏の訓練場",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@732b6dab",
   "@d11dac2a"
  ],
  "desc": "冒険者ギルドの裏にある訓練場で、隅には道具小屋が建つ。"
 },
 {
  "key": "@80d44328",
  "id": "@80d44328",
  "name": "廃工場の炉奥区画",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@271b8e9d"
  ],
  "desc": "水路下流の廃工場で、炉のさらに奥にあたる区画だ。"
 },
 {
  "key": "@80eb3a2f",
  "id": "@80eb3a2f",
  "name": "細まりの先の帯の曲がり",
  "area": null,
  "routesKnown": true,
  "links": [
   "@a9f8e70c",
   "@03085f12"
  ],
  "desc": null
 },
 {
  "key": "@81174ad8",
  "id": "@81174ad8",
  "name": "雨よけ通路から中庭へ抜ける裏口",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@cf6dfdc5",
   "@9ed0c41b"
  ],
  "desc": "雨よけ通路からこの裏口を抜けると、中庭沿いの小径に出る。"
 },
 {
  "key": "@81abf8cc",
  "id": "@81abf8cc",
  "name": "銀狼亭の2階廊下",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@be900228",
   "@32299624",
   "@6a97af5f",
   "@7eccb79e"
  ],
  "desc": "銀狼亭の二階の廊下には、201号室から203号室までの扉が並ぶ。"
 },
 {
  "key": "@820a04fe",
  "id": "@820a04fe",
  "name": "窪地の先の獣道の分かれ道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@2b90151e",
   "@7e19bf9f",
   "@1e8156cb"
  ],
  "desc": "窪地を抜けると、獣道が茂みの方と木立の陰へ二手に分かれる。"
 },
 {
  "key": "@8213f7e6",
  "id": "@8213f7e6",
  "name": "マティアス・ヴェイルの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@8219e2e3",
  "id": "@8219e2e3",
  "name": "タチコマの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@822511ab",
  "id": "@822511ab",
  "name": "銀の梟の屋根裏",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@0f399f9b",
   "@31f58d56"
  ],
  "desc": "銀の梟の最上階にある屋根裏。傾斜した木の天井と梁に囲まれ、ベッド、木製の衣装箪笥、小さな文机がある。"
 },
 {
  "key": "@823bddfc",
  "id": "@823bddfc",
  "name": "図書館の裏小道から四色広場の裏通りへ抜ける壁際の小径",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@bdef2667",
   "@481b9121"
  ],
  "desc": "図書館の裏から壁沿いに進むと、四色広場の裏通りに出る。"
 },
 {
  "key": "@82b26142",
  "id": "@82b26142",
  "name": "雫の庭の泉",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@2ad42987"
  ],
  "desc": "雫の庭に湧く泉から、沢の流れが始まるようだ。"
 },
 {
  "key": "@82d1974c",
  "id": "@82d1974c",
  "name": "織物屋",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb"
  ],
  "desc": "商店街の店先に、色とりどりの反物が並ぶらしい。"
 },
 {
  "key": "@83316320",
  "id": "@83316320",
  "name": "熱気の立つ岩場",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@417e6509"
  ],
  "desc": "岩壁沿いの道から脇へ入ると、熱気の立ちのぼる岩場に出る。"
 },
 {
  "key": "@83d23585",
  "id": "@83d23585",
  "name": "夜の市の屋台裏から四色広場の裏通りへ抜ける小道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@83e53232",
  "id": "@83e53232",
  "name": "ルナの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@841eff94",
  "id": "@841eff94",
  "name": "干潟の際の続き",
  "area": null,
  "routesKnown": true,
  "links": [
   "@90a616af",
   "@b327e3c1"
  ],
  "desc": null
 },
 {
  "key": "@843ad3d8",
  "id": "@843ad3d8",
  "name": "爪痕の獣の獣道の先の硫黄の湯気場",
  "area": "その他",
  "routesKnown": true,
  "links": [
   "@e13e0aeb"
  ],
  "desc": "灰の窪みから獣道をたどった先で、硫黄のにおう湯気が立ちのぼるらしい。"
 },
 {
  "key": "@8455f0c8",
  "id": "@8455f0c8",
  "name": "工房街の素材屋",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@dbfee91c",
   "@6f61bf63"
  ],
  "desc": "工房街で素材を扱う店で、仕入れ先へも足を運べる。"
 },
 {
  "key": "@856cf28f",
  "id": "@856cf28f",
  "name": "水路下流の赤い岩場",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@949dd279",
   "@69c065c5"
  ],
  "desc": "水路下流の赤い岩場から、水車小屋や隣の粘土場へ行ける。"
 },
 {
  "key": "@86bc22bc",
  "id": "@86bc22bc",
  "name": "低い尾根の道の先",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@08e2df8c"
  ],
  "desc": "岩壁の足元から続く尾根道は、ここで行き止まりのようだ。"
 },
 {
  "key": "@86dcc284",
  "id": "@86dcc284",
  "name": "続く帯の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@263b8802",
   "@8ee87470",
   "@bfe23444"
  ],
  "desc": null
 },
 {
  "key": "@87803aa7",
  "id": "@87803aa7",
  "name": "岩棚の上の岩場",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@92c25b4a",
   "@a4f654f2"
  ],
  "desc": "淵の対岸の岩棚を登った先に、上流の川辺へ抜けられる岩場がある。"
 },
 {
  "key": "@88afe7f5",
  "id": "@88afe7f5",
  "name": "癒しの間",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@75050dff"
  ],
  "desc": "白明教大聖堂の一室で、傷ついた人の手当てをするようだ。"
 },
 {
  "key": "@88bd804d",
  "id": "@88bd804d",
  "name": "四色広場の衛兵詰所の裏の物置の奥",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@56fc3f63"
  ],
  "desc": "詰所裏の物置の奥には、衛兵の備品がしまわれているらしい。"
 },
 {
  "key": "@88bfd522",
  "id": "@88bfd522",
  "name": "船着き場の川沿いの小道",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@7a26410c",
   "@4bdcba4f"
  ],
  "desc": "船着き場から川沿いに浅瀬へと続く小道だ。"
 },
 {
  "key": "@88c30f18",
  "id": "@88c30f18",
  "name": "銀の梟の地下室1階",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@7866578a",
   "@6b012a6b",
   "@31f58d56"
  ],
  "desc": "『銀の梟』一階の工房・奥の区画から階段で下りる地下の作業区画。地上付近へ通じる換気口がある。"
 },
 {
  "key": "@88c81f79",
  "id": "@88c81f79",
  "name": "潮待ちの門",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@890e2dd2",
  "id": "@890e2dd2",
  "name": "山道のモミ林",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@12d8ef4f"
  ],
  "desc": "風鳴りの大穴へ向かう山道沿いにモミの林が広がる。"
 },
 {
  "key": "@89fa79aa",
  "id": "@89fa79aa",
  "name": "縫い屋の裏手から裏通りの奥へ抜ける小道",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@f24f5d66",
   "@481b9121",
   "@34c35ca1"
  ],
  "desc": "縫い屋の裏を通る小道で、日用品の店へ向かう道が分かれる。"
 },
 {
  "key": "@8a4a64dd",
  "id": "@8a4a64dd",
  "name": "マノンの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したぴなこの部屋だ。"
 },
 {
  "key": "@8a53b6b8",
  "id": "@8a53b6b8",
  "name": "南街道から四色広場の朝の市の裏へ抜ける脇道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@8a678d81",
  "id": "@8a678d81",
  "name": "結晶の研究室",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@c654794c"
  ],
  "desc": "工房街の外れにある研究室で、結晶の性質を調べているらしい。"
 },
 {
  "key": "@8a6ae0b9",
  "id": "@8a6ae0b9",
  "name": "ビビクチ商店",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb"
  ],
  "desc": "商店街に「ビビクチ」の看板を掲げる店らしい。"
 },
 {
  "key": "@8a99489d",
  "id": "@8a99489d",
  "name": "水路の奥の続き",
  "area": null,
  "routesKnown": true,
  "links": [
   "@d315ed04",
   "@e8e20d56"
  ],
  "desc": null
 },
 {
  "key": "@8adad9d0",
  "id": "@8adad9d0",
  "name": "向こうの向こうの先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@edc1bd79",
   "@56a2b9e9",
   "@a6880d60"
  ],
  "desc": null
 },
 {
  "key": "@8ae037eb",
  "id": "@8ae037eb",
  "name": "広場の時計台",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@df4e7e29",
   "@1a6687f9",
   "@d9b4200e",
   "@281d36a7"
  ],
  "desc": "四色広場に立つ時計台で、上には鐘楼がある。"
 },
 {
  "key": "@8b3344f8",
  "id": "@8b3344f8",
  "name": "セト・アルマの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@8b369f07",
  "id": "@8b369f07",
  "name": "工房『窯と槌』",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@30bf9640"
  ],
  "desc": "『窯と槌』では、窯で熱した素材を槌で打って仕上げるらしい。"
 },
 {
  "key": "@8c306b5f",
  "id": "@8c306b5f",
  "name": "北の街道の坂道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@79313572",
   "@3c7155de"
  ],
  "desc": "並木道側の分かれ道と辻の先をつなぐ、北街道の坂道だ。"
 },
 {
  "key": "@8c7ea698",
  "id": "@8c7ea698",
  "name": "噴水裏の水路沿いの道",
  "area": null,
  "routesKnown": true,
  "links": [
   "@d42182f6",
   "@acaf4c78"
  ],
  "desc": null
 },
 {
  "key": "@8d5e7be4",
  "id": "@8d5e7be4",
  "name": "祈りの間",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@75050dff"
  ],
  "desc": "白明教大聖堂の中で、信徒が静かに祈りを捧げる部屋だ。"
 },
 {
  "key": "@8d7f1f55",
  "id": "@8d7f1f55",
  "name": "河口の土の道の続き",
  "area": null,
  "routesKnown": true,
  "links": [
   "@29769570",
   "@39d12937"
  ],
  "desc": null
 },
 {
  "key": "@8dd2633f",
  "id": "@8dd2633f",
  "name": "先端の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@c46f2dac",
   "@bfe23444"
  ],
  "desc": null
 },
 {
  "key": "@8dd5b986",
  "id": "@8dd5b986",
  "name": "溝の上流",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@283ecdff"
  ],
  "desc": "流れ込みの奥から水をさかのぼると、溝の上流に出る。"
 },
 {
  "key": "@8e020dbe",
  "id": "@8e020dbe",
  "name": "柊 白夜の部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@8e5a743b",
  "id": "@8e5a743b",
  "name": "稜線沿いの尾根の続き",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@bf25a6f3",
   "@b082edaa"
  ],
  "desc": "斜面の上から開けた高みまで、稜線に沿って尾根道が延びる。"
 },
 {
  "key": "@8ebfaad0",
  "id": "@8ebfaad0",
  "name": "船着き場の奥の船大工の小屋",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@3e243b87",
   "@7a26410c"
  ],
  "desc": "船着き場の奥に建つ船大工の小屋で、裏には木材置き場がある。"
 },
 {
  "key": "@8ee87470",
  "id": "@8ee87470",
  "name": "帯の線の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@bfe23444",
   "@86dcc284"
  ],
  "desc": null
 },
 {
  "key": "@8f06e5de",
  "id": "@8f06e5de",
  "name": "岸辺の帯の先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7c984752",
   "@0de0c6b4"
  ],
  "desc": null
 },
 {
  "key": "@8fb8b253",
  "id": "@8fb8b253",
  "name": "渡り廊下荘の共用部と水回り",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下に面した一角に、住人が共用する水回りがある。"
 },
 {
  "key": "@908040c1",
  "id": "@908040c1",
  "name": "拠点裏手の古い渡し場の検札石の跡",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@90a616af",
  "id": "@90a616af",
  "name": "開けた干潟の際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@4828acab",
   "@841eff94"
  ],
  "desc": null
 },
 {
  "key": "@910be27e",
  "id": "@910be27e",
  "name": "メイリーの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したメイリーの部屋だ。"
 },
 {
  "key": "@911f3dd7",
  "id": "@911f3dd7",
  "name": "エルヴィラ自室",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@91af5d74",
  "id": "@91af5d74",
  "name": "拠点の裏手の川岸",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@c88d99d0",
   "@6ca9831b"
  ],
  "desc": "ギルド拠点の裏手から葦原へと続く川岸だ。"
 },
 {
  "key": "@91afd8af",
  "id": "@91afd8af",
  "name": "草木の間の石畳",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@7e603205",
   "@fed96d68",
   "@ba75b821"
  ],
  "desc": "茂みを抜けると、草木の間で石畳の道が二手に分かれる。"
 },
 {
  "key": "@9214d91b",
  "id": "@9214d91b",
  "name": "鎧猪の縄張り",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@08fe601e"
  ],
  "desc": "王の忘れ道の第1層で、鎧猪が縄張りにしている一帯だ。"
 },
 {
  "key": "@925971c4",
  "id": "@925971c4",
  "name": "川原の向こうの草地",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@925cdd70",
  "id": "@925cdd70",
  "name": "図書館の中庭",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@7bfe7ebe",
   "@c3a16b5d",
   "@d5e976a5"
  ],
  "desc": "庭の奥には読書用の東屋があり、隅には古井戸が残る。"
 },
 {
  "key": "@92c25b4a",
  "id": "@92c25b4a",
  "name": "上流の川辺",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@87803aa7",
   "@7ffeb7af",
   "@a4f654f2",
   "@6bd93718",
   "@273c9592",
   "@099818ab",
   "@7a26410c"
  ],
  "desc": "広場の橋の上流にあり、淵の岩場や対岸の岩棚へ続く川辺だ。"
 },
 {
  "key": "@93dbb3ca",
  "id": "@93dbb3ca",
  "name": "西街道（市内）",
  "area": "西方面",
  "routesKnown": true,
  "links": [
   "@7a5e1eb2",
   "@02cba0f7",
   "@0ee9161b",
   "@1a6687f9",
   "@be7909bd",
   "@e00f050b",
   "@21029fe5"
  ],
  "desc": "四色広場から西へ延び、農業区や工房街に通じる街道だ。"
 },
 {
  "key": "@93f0d2b5",
  "id": "@93f0d2b5",
  "name": "葦の切れ目の岸辺",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7c984752",
   "@4d08f142",
   "@68b2ac9b",
   "@3c965553"
  ],
  "desc": null
 },
 {
  "key": "@949dd279",
  "id": "@949dd279",
  "name": "水車小屋・『鴻池ラブリーファンシー営繕商会』",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@51fddfae",
   "@cd47aaf1",
   "@271b8e9d",
   "@856cf28f",
   "@cfee6008",
   "@1379924b"
  ],
  "desc": "営繕商会の水車小屋から、南街道や水路の下流へ出られる。"
 },
 {
  "key": "@94ee287a",
  "id": "@94ee287a",
  "name": "裏手の丘の沢沿いの藪",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@af114532"
  ],
  "desc": "商店街の荷置き場から裏手の丘に回ると、沢沿いに藪が茂っている。"
 },
 {
  "key": "@950a0aac",
  "id": "@950a0aac",
  "name": "四十六の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@fe22d439",
   "@7a1bbe35"
  ],
  "desc": null
 },
 {
  "key": "@951051c4",
  "id": "@951051c4",
  "name": "深みの下流の岸辺",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@56c9289f"
  ],
  "desc": "川の深みより下流にあり、北街道から立ち寄れる岸辺だ。"
 },
 {
  "key": "@9552d110",
  "id": "@9552d110",
  "name": "ミュゼットの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したミュゼットの部屋だ。"
 },
 {
  "key": "@9649a3e9",
  "id": "@9649a3e9",
  "name": "旧市街の裏路地",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@1daf1029"
  ],
  "desc": "商店街の裏通りから旧市街へと続く細い路地だ。"
 },
 {
  "key": "@96639562",
  "id": "@96639562",
  "name": "図書館二階「魔法・実用」の書架",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@c3a16b5d",
   "@2b7229fd"
  ],
  "desc": "二階の閲覧席のそばに、魔法書や実用書が並ぶようだ。"
 },
 {
  "key": "@969859be",
  "id": "@969859be",
  "name": "四色広場の隅の馬つなぎ場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@96fb8d65",
  "id": "@96fb8d65",
  "name": "葦の水路の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@e8e20d56",
   "@b09bb57b",
   "@7a1bbe35",
   "@27563806",
   "@fe22d439",
   "@7a6a4fde",
   "@55ec0e9e",
   "@5e794ab9",
   "@7ab91c70"
  ],
  "desc": null
 },
 {
  "key": "@9729e1eb",
  "id": "@9729e1eb",
  "name": "商店街",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@dbfee91c",
   "@b65ae13f",
   "@fc83ca01",
   "@41ad81be",
   "@1daf1029",
   "@6e6d8878",
   "@a238d3a0",
   "@184b7823",
   "@0b70bfd5",
   "@af114532",
   "@06049c88",
   "@5937f809",
   "@38475ad7",
   "@c7790154",
   "@f145b5a8",
   "@82d1974c",
   "@2b7c0cb8",
   "@4f878225",
   "@d4e71129",
   "@30bf9640",
   "@f448db4d",
   "@f00d2b33",
   "@d270b66d",
   "@d78b68c6",
   "@8a6ae0b9",
   "@bd2399d1",
   "@1379924b"
  ],
  "desc": "八百屋や酒屋、古本屋などが軒を連ね、工房街へ続く通りだ。"
 },
 {
  "key": "@975dd242",
  "id": "@975dd242",
  "name": "王の忘れ道へ向かう街道",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@1e42129a",
   "@08fe601e"
  ],
  "desc": "深い木立の先から王の忘れ道の第1層へ続く街道だ。"
 },
 {
  "key": "@97641d08",
  "id": "@97641d08",
  "name": "裁きの間の奥の執務室",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@15cbef52"
  ],
  "desc": "衛兵詰所の裁きの間を抜けると、奥の執務室に出る。"
 },
 {
  "key": "@97955f37",
  "id": "@97955f37",
  "name": "並木道の北の端",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@9cc136a7",
   "@3c7155de",
   "@fbb7b424"
  ],
  "desc": "並木が途切れる北の端から、街道の分かれ道や小丘へ進める。"
 },
 {
  "key": "@97c1d094",
  "id": "@97c1d094",
  "name": "帯の今日の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@202b7add",
   "@7ab91c70"
  ],
  "desc": null
 },
 {
  "key": "@9831280b",
  "id": "@9831280b",
  "name": "時計台の裏階段の踊り場",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@df4e7e29"
  ],
  "desc": "時計台の裏階段の途中に設けられた踊り場だ。"
 },
 {
  "key": "@9874124f",
  "id": "@9874124f",
  "name": "北の街道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@a13a7a91",
   "@f5b203f3",
   "@dd321ebc",
   "@12d8ef4f",
   "@b6f72520",
   "@a1085377",
   "@f45a7eb0",
   "@79f7e7d4"
  ],
  "desc": "林や見張り台跡のそばを通り、ハルヴァン連峰へ続く街道だ。"
 },
 {
  "key": "@987f35b5",
  "id": "@987f35b5",
  "name": "広場の噴水の裏手の花壇",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@5c7e6f21",
   "@58cf571e",
   "@56b9b8f3",
   "@77934769"
  ],
  "desc": "噴水の裏に花壇があり、その奥の小道は水路沿いへ続く。"
 },
 {
  "key": "@9909cfc7",
  "id": "@9909cfc7",
  "name": "光る粒の境目の先",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@e0f8107c"
  ],
  "desc": "冷えた壁の先で光の粒が描く境目を越えると、行き止まりのようだ。"
 },
 {
  "key": "@9a38b96d",
  "id": "@9a38b96d",
  "name": "凍湖の大空洞",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@2022232d"
  ],
  "desc": "氷窟の巣穴の先には、凍った湖を抱く大空洞が広がる。"
 },
 {
  "key": "@9aa2e0a1",
  "id": "@9aa2e0a1",
  "name": "AIぽみちゃんの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@9b95e619",
  "id": "@9b95e619",
  "name": "衛兵詰所の前の掲示の柱",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@e33397d2"
  ],
  "desc": "衛兵詰所の前に立つ柱に、市民へのお触れが張り出されるらしい。"
 },
 {
  "key": "@9c965161",
  "id": "@9c965161",
  "name": "炉の裏の岩陰",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@b6b71b33"
  ],
  "desc": "ガラス焼きの炉の裏手に、人目を避けられる岩陰があるようだ。"
 },
 {
  "key": "@9cc136a7",
  "id": "@9cc136a7",
  "name": "北街道沿いの並木道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@97955f37",
   "@740593cb",
   "@a1085377"
  ],
  "desc": "北街道に沿って木々が並び、その先には見晴らしのよい場所がある。"
 },
 {
  "key": "@9d3b0537",
  "id": "@9d3b0537",
  "name": "あるらうらの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@9daf885d",
  "id": "@9daf885d",
  "name": "旅人の宿の馬小屋",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@60a8adbf"
  ],
  "desc": "旅人の宿に泊まる客の馬を預かる小屋のようだ。"
 },
 {
  "key": "@9e5cc2fd",
  "id": "@9e5cc2fd",
  "name": "橋たもとの工房列の裏の脇道",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@6bd93718",
   "@7a26410c"
  ],
  "desc": "橋のたもとに並ぶ工房の裏を通り、船着き場へ抜ける脇道だ。"
 },
 {
  "key": "@9e7a9b28",
  "id": "@9e7a9b28",
  "name": "うまじ食堂",
  "area": null,
  "routesKnown": true,
  "links": [
   "@fb5b1f73",
   "@bc1a4389",
   "@aed120df",
   "@212c6e5d",
   "@b66cb8be",
   "@c0468445"
  ],
  "desc": null
 },
 {
  "key": "@9e938cbd",
  "id": "@9e938cbd",
  "name": "樅林の奥の道",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@70868d07"
  ],
  "desc": "雪に囲まれた樅の間を縫い、二合目の林の奥まで続く道だ。"
 },
 {
  "key": "@9e9ba277",
  "id": "@9e9ba277",
  "name": "四色広場から商店街へ抜ける横丁",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@b47b9712",
   "@2e869223",
   "@4ca737ec",
   "@d71f38aa",
   "@abf802e2",
   "@d12546a8",
   "@37749699"
  ],
  "desc": "四色広場と商店街を結び、古本屋や総合商店が並ぶ横丁だ。"
 },
 {
  "key": "@9eac1075",
  "id": "@9eac1075",
  "name": "朝の市の野菜の屋台",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@44087fb2",
   "@09414fc6"
  ],
  "desc": "四色広場の朝市で、魚の屋台のそばに野菜の屋台が並ぶ。"
 },
 {
  "key": "@9ed0c41b",
  "id": "@9ed0c41b",
  "name": "中庭の縁から物置脇へ抜ける裏手の小径",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@81174ad8",
   "@a8e80c90"
  ],
  "desc": "渡り廊下荘の中庭の縁をたどり、物置の脇へ抜ける小径だ。"
 },
 {
  "key": "@9f3e042d",
  "id": "@9f3e042d",
  "name": "裏通りの奥の革と木の端材置き場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@1daf1029"
  ],
  "desc": "商店街の裏通りの奥に、革や木の端材が集めてある。"
 },
 {
  "key": "@9ffee063",
  "id": "@9ffee063",
  "name": "東街道の花の窪地",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a00a8c98",
  "id": "@a00a8c98",
  "name": "マコトの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a0509dae",
  "id": "@a0509dae",
  "name": "エルンシェルの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a07b3eda",
  "id": "@a07b3eda",
  "name": "屋台裏の焚き火場",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@637ebf38"
  ],
  "desc": "船着き場の屋台の裏で、焚き火にあたれるようだ。"
 },
 {
  "key": "@a0ab1d20",
  "id": "@a0ab1d20",
  "name": "水溜まりの縁の先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@75b5b3fd",
   "@1a65b220"
  ],
  "desc": null
 },
 {
  "key": "@a0de894b",
  "id": "@a0de894b",
  "name": "香りの小路",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a102c997",
  "id": "@a102c997",
  "name": "夜の市の屋台の並びの奥",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a1085377",
  "id": "@a1085377",
  "name": "北街道（市内）",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@9874124f",
   "@9cc136a7",
   "@bdaafda4",
   "@bb59c458",
   "@10fae194",
   "@b6f72520",
   "@7bbe0f10",
   "@1a6687f9"
  ],
  "desc": "四色広場から北へ延び、街役場や公邸に通じる街道だ。"
 },
 {
  "key": "@a13a7a91",
  "id": "@a13a7a91",
  "name": "街道東の林",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a15a2a5d",
  "id": "@a15a2a5d",
  "name": "資材置き場の奥の工房跡",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@b845727f"
  ],
  "desc": "工房街の資材置き場の奥に、かつての工房の跡が残る。"
 },
 {
  "key": "@a160d74b",
  "id": "@a160d74b",
  "name": "夜の市から裏通りへ抜ける細道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a199dfc4",
  "id": "@a199dfc4",
  "name": "食堂の脇の薪置き場",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@e0d5b1a0"
  ],
  "desc": "ミチコ食堂2号店の脇に、厨房で使う薪を積んでいるらしい。"
 },
 {
  "key": "@a238d3a0",
  "id": "@a238d3a0",
  "name": "商店街の古本・写本の店先",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@a2e0f012",
   "@9729e1eb",
   "@06049c88",
   "@70218758",
   "@197ec1aa",
   "@68893c67"
  ],
  "desc": "古本や写本を扱う店先で、裏通りの製本工房にも通じる。"
 },
 {
  "key": "@a23f2a0e",
  "id": "@a23f2a0e",
  "name": "しろりーの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "共用の渡り廊下に面したしろりーの部屋だ。"
 },
 {
  "key": "@a2dd1f1f",
  "id": "@a2dd1f1f",
  "name": "裏手の路地",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a2e0f012",
  "id": "@a2e0f012",
  "name": "店の奥の本の山",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@68893c67",
   "@a238d3a0"
  ],
  "desc": "古本と写本の店の奥で、書棚のそばに本が山と積まれている。"
 },
 {
  "key": "@a3062612",
  "id": "@a3062612",
  "name": "ミチコ食堂2号店の厨房",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a38a108e",
  "id": "@a38a108e",
  "name": "南の街道",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@302b40bf",
   "@3216a793",
   "@cbcb0542",
   "@408e9f82",
   "@dfb8fb50",
   "@e1bfb4e3",
   "@1379924b"
  ],
  "desc": "水飲み場や馬の休み場があり、ネーヴァの湿原へ続く街道だ。"
 },
 {
  "key": "@a3e7a447",
  "id": "@a3e7a447",
  "name": "ノッテの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a440031d",
  "id": "@a440031d",
  "name": "橋の下の水際の浅瀬",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a45b07a2",
  "id": "@a45b07a2",
  "name": "道の先のさらに先",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@de0aa1da",
   "@dd25bda6"
  ],
  "desc": "曲がり角を背に進むと、道の突き当たりまであと二区間だ。"
 },
 {
  "key": "@a4a73767",
  "id": "@a4a73767",
  "name": "屋根の連なりの見晴らし場",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@35686cb7",
   "@ecd19b23"
  ],
  "desc": "渡り廊下荘の屋上から先へ進むと、連なる屋根を見渡せる。"
 },
 {
  "key": "@a4f654f2",
  "id": "@a4f654f2",
  "name": "淵の対岸の岩棚",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@7ffeb7af",
   "@92c25b4a",
   "@87803aa7"
  ],
  "desc": "淵を挟んで岩場と向かい合う岩棚で、さらに上の岩場へも登れる。"
 },
 {
  "key": "@a545e575",
  "id": "@a545e575",
  "name": "ハルヴァリア天峰三合目・青裂の氷河",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@f0a76d53",
   "@70868d07"
  ],
  "desc": "二合目の樅林を抜けると、青い裂け目の走る氷河に出るようだ。"
 },
 {
  "key": "@a5f1e101",
  "id": "@a5f1e101",
  "name": "ハマオ農場",
  "area": "西方面",
  "routesKnown": true,
  "links": [
   "@ad355804",
   "@f7046c90",
   "@43cf60cc",
   "@7a5e1eb2"
  ],
  "desc": "裏に畑道、脇に堆肥場、奥に果樹園がある農場だ。"
 },
 {
  "key": "@a5fd08bd",
  "id": "@a5fd08bd",
  "name": "空き部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a6326697",
  "id": "@a6326697",
  "name": "雨よけ通路から南街道への合流口",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@cf6dfdc5"
  ],
  "desc": "渡り廊下荘の裏を通る雨よけ通路が、ここで南街道に合流する。"
 },
 {
  "key": "@a644a64b",
  "id": "@a644a64b",
  "name": "倒木場の奥の朽ちた大木の根元",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@2db74d30"
  ],
  "desc": "沢の倒木の間を奥へ進むと、朽ちた大木の根元に行き着く。"
 },
 {
  "key": "@a6880d60",
  "id": "@a6880d60",
  "name": "最果ての際の向こう",
  "area": null,
  "routesKnown": true,
  "links": [
   "@56a2b9e9",
   "@f6101403",
   "@bfe23444",
   "@24997146",
   "@087477c4",
   "@06d216d2",
   "@3632e0bd",
   "@08957091",
   "@8adad9d0",
   "@3f8437e2",
   "@fd31f5b1",
   "@367bde8d"
  ],
  "desc": null
 },
 {
  "key": "@a6bc83be",
  "id": "@a6bc83be",
  "name": "小石の岸の上流の根伝いの岸",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@6b1eb0d1",
   "@c1edd3e7"
  ],
  "desc": "小石の岸から、岸辺に張り出した木の根を伝って上流へ進める。"
 },
 {
  "key": "@a6bdac4d",
  "id": "@a6bdac4d",
  "name": "図書館の奥の書庫",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@2978bdcf",
   "@08e5e91b",
   "@c3a16b5d",
   "@aa68999d"
  ],
  "desc": "図書館の奥にあり、一般の書架にはない本も収めているようだ。"
 },
 {
  "key": "@a7110af5",
  "id": "@a7110af5",
  "name": "旧渡しの沈み蔵・奥の預かり庫",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@b8315aa8"
  ],
  "desc": "旧渡しの沈み蔵で、荷改めを終えた荷を預かっていたらしい。"
 },
 {
  "key": "@a777f8c0",
  "id": "@a777f8c0",
  "name": "平岩の奥の結晶の小道",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@f96f9d5f",
   "@484c28ff"
  ],
  "desc": "平岩の奥から結晶の間を縫い、開けた場所へ続く小道だ。"
 },
 {
  "key": "@a7e5e87d",
  "id": "@a7e5e87d",
  "name": "スナックみちこ",
  "area": null,
  "routesKnown": true,
  "links": [
   "@212c6e5d"
  ],
  "desc": null
 },
 {
  "key": "@a86daafc",
  "id": "@a86daafc",
  "name": "荷置き場の奥の細い通り",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a8ae3f65",
  "id": "@a8ae3f65",
  "name": "岩場の奥の風穴",
  "area": "その他",
  "routesKnown": true,
  "links": [
   "@57541f8e",
   "@e0e48f14"
  ],
  "desc": "灰の坂を上った岩場に風穴が開き、奥の空洞へと通じている。"
 },
 {
  "key": "@a8e80c90",
  "id": "@a8e80c90",
  "name": "渡り廊下荘の中庭",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@9ed0c41b",
   "@01a12f84"
  ],
  "desc": "渡り廊下に面した中庭の縁から、物置の脇へ小径が延びる。"
 },
 {
  "key": "@a920453e",
  "id": "@a920453e",
  "name": "小舟の岸から舟だまりへ抜ける岸沿いの石の小道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a95181c8",
  "id": "@a95181c8",
  "name": "崩れ岩の訓練場",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@5a6914eb"
  ],
  "desc": "野営地の近くで、崩れた岩を足場に足運びを鍛えるらしい。"
 },
 {
  "key": "@a974802c",
  "id": "@a974802c",
  "name": "南街道から商店街の裏手の荷置き場へ抜ける路地",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@a9a84b6b",
  "id": "@a9a84b6b",
  "name": "葦の切れ目の奥",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@e2f02b38",
   "@f6e908b2"
  ],
  "desc": "浅瀬の脇で葦が途切れ、葦原のさらに奥へ進める。"
 },
 {
  "key": "@a9f8e70c",
  "id": "@a9f8e70c",
  "name": "帯の先の細まりの先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@80eb3a2f",
   "@03085f12"
  ],
  "desc": null
 },
 {
  "key": "@aa2f0f9c",
  "id": "@aa2f0f9c",
  "name": "農業区への畑道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@aa5b59fc",
  "id": "@aa5b59fc",
  "name": "風鳴りの大穴（第1層・笛の鳴る雪道）",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@48e9fd58",
   "@dc110d6e",
   "@5a6914eb",
   "@fa34ce10",
   "@79f7e7d4"
  ],
  "desc": "氷穴やふたつの井戸に通じる雪道に、笛の音が響くらしい。"
 },
 {
  "key": "@aa68999d",
  "id": "@aa68999d",
  "name": "伝承と記録の古い本棚",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@a6bdac4d"
  ],
  "desc": "図書館の書庫にある古い棚に、伝承や記録の本が並ぶようだ。"
 },
 {
  "key": "@ab5dc2d6",
  "id": "@ab5dc2d6",
  "name": "木立の奥の獣道",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@22969b81",
   "@b9aa7dbe"
  ],
  "desc": "畑沿いの小道から木立の奥へ入ると、水場に続く獣道がある。"
 },
 {
  "key": "@ab68d3b4",
  "id": "@ab68d3b4",
  "name": "資材の山の隙間の先の薪置き場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@fd6e6d88"
  ],
  "desc": "「窯と槌」の裏で資材の山の隙間を抜けると、薪置き場に出る。"
 },
 {
  "key": "@abdc0d37",
  "id": "@abdc0d37",
  "name": "根の広場の北東の茂みの切れ目の先",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@3149d78d"
  ],
  "desc": "根の広場の北東で、茂みの切れ目を抜けた先は行き止まりらしい。"
 },
 {
  "key": "@abf802e2",
  "id": "@abf802e2",
  "name": "ヌカ・コーラ販売所 四色広場出張店",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@ac54df42",
  "id": "@ac54df42",
  "name": "淀みの岩陰の休み場",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@0a50a94a"
  ],
  "desc": "淀みのほとりで、岩陰に身を寄せてひと息つける。"
 },
 {
  "key": "@acaf4c78",
  "id": "@acaf4c78",
  "name": "噴水脇の休憩所",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@76c4d0a5",
   "@56b9b8f3",
   "@01473ab6",
   "@8c7ea698",
   "@433e9bbe"
  ],
  "desc": "四色広場の噴水のそばでひと息つける。"
 },
 {
  "key": "@accb0aac",
  "id": "@accb0aac",
  "name": "ハルヴァリア天峰六合目・雪盲の白原",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@53f0accb",
   "@75d64257",
   "@72af013f"
  ],
  "desc": "六合目の白原では、雪の照り返しで目がくらむらしい。"
 },
 {
  "key": "@ad355804",
  "id": "@ad355804",
  "name": "農場の裏の畑道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@ad3804b4",
  "id": "@ad3804b4",
  "name": "公邸の物置",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@7bbe0f10"
  ],
  "desc": "ゲスタロカ公邸で使う道具や備品をしまっておく部屋のようだ。"
 },
 {
  "key": "@aed120df",
  "id": "@aed120df",
  "name": "うまじ食堂から街の図書館への帰り道",
  "area": null,
  "routesKnown": true,
  "links": [
   "@9e7a9b28",
   "@c3a16b5d"
  ],
  "desc": null
 },
 {
  "key": "@aeea2f55",
  "id": "@aeea2f55",
  "name": "米村でんじろうの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面し、今は誰も住んでいない部屋だ。"
 },
 {
  "key": "@af114532",
  "id": "@af114532",
  "name": "商店街の裏通りの荷置き場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb",
   "@44352a4f",
   "@1daf1029",
   "@94ee287a",
   "@2e9f5a13"
  ],
  "desc": "商店街の裏手にある荷置き場で、共同の洗い場や旧市街に通じる。"
 },
 {
  "key": "@af5f7c61",
  "id": "@af5f7c61",
  "name": "砂州の先の中洲",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@afd69fab",
  "id": "@afd69fab",
  "name": "元鍛冶師のおじいさんの家",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@afdef8c8",
  "id": "@afdef8c8",
  "name": "橋の下の水辺",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@6bd93718"
  ],
  "desc": "橋の真下の水辺で、川音に頭上を行き交う足音が重なるようだ。"
 },
 {
  "key": "@b03ee07f",
  "id": "@b03ee07f",
  "name": "土の帯の先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@742c6c04",
   "@e6fd1097"
  ],
  "desc": null
 },
 {
  "key": "@b076da89",
  "id": "@b076da89",
  "name": "姫川優希の部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@b082edaa",
  "id": "@b082edaa",
  "name": "尾根の先の開けた高み",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@8e5a743b",
   "@004055c5",
   "@bf25a6f3"
  ],
  "desc": "尾根の先に開けた高みから、稜線の向こうの斜面へ下りられる。"
 },
 {
  "key": "@b09bb57b",
  "id": "@b09bb57b",
  "name": "四十一の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@770d598e",
   "@96fb8d65",
   "@5e794ab9"
  ],
  "desc": null
 },
 {
  "key": "@b170d2e6",
  "id": "@b170d2e6",
  "name": "三十七の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7a6a4fde",
   "@6e02e3c8"
  ],
  "desc": null
 },
 {
  "key": "@b327e3c1",
  "id": "@b327e3c1",
  "name": "干潟の際の先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@841eff94",
   "@234c510c"
  ],
  "desc": null
 },
 {
  "key": "@b33cbea5",
  "id": "@b33cbea5",
  "name": "工房街の素材屋通り",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@3fee9d74",
   "@1f144238",
   "@cfee6008",
   "@0f8f3073"
  ],
  "desc": "材木屋や工具屋、木工工房が並び、水車谷の売店にも通じる。"
 },
 {
  "key": "@b3a39ffe",
  "id": "@b3a39ffe",
  "name": "拠点裏手の古い排水路の沈砂池",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@b47b9712",
  "id": "@b47b9712",
  "name": "古本・写本の店",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@d12546a8",
   "@9e9ba277"
  ],
  "desc": "四色広場と商店街を結ぶ横丁で、古本や写本を商う店だ。"
 },
 {
  "key": "@b49da224",
  "id": "@b49da224",
  "name": "鳴花の部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面した鳴花の部屋だ。"
 },
 {
  "key": "@b536ec44",
  "id": "@b536ec44",
  "name": "装い屋",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@c32ed3a9",
   "@c5683e34"
  ],
  "desc": "四色広場の市で、衣服や小物を扱っている店らしい。"
 },
 {
  "key": "@b5a1f28a",
  "id": "@b5a1f28a",
  "name": "Museの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@b5a39abd",
  "id": "@b5a39abd",
  "name": "三十九の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@6e02e3c8",
   "@5e794ab9"
  ],
  "desc": null
 },
 {
  "key": "@b65ae13f",
  "id": "@b65ae13f",
  "name": "油屋",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@f145b5a8",
   "@9729e1eb"
  ],
  "desc": "商店街にある油の店で、ここから味噌屋にも行ける。"
 },
 {
  "key": "@b66cb8be",
  "id": "@b66cb8be",
  "name": "工房への帰り道",
  "area": null,
  "routesKnown": true,
  "links": [
   "@9e7a9b28",
   "@e26c04dc"
  ],
  "desc": null
 },
 {
  "key": "@b678a613",
  "id": "@b678a613",
  "name": "知らせ板の裏の掲示作業場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@b6a5f6b6",
  "id": "@b6a5f6b6",
  "name": "路地の曲がり角の先の奥",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@3a3056ef",
   "@f591ee1b"
  ],
  "desc": "皮なめし職人の工房を過ぎて、路地はさらに奥へ続く。"
 },
 {
  "key": "@b6b71b33",
  "id": "@b6b71b33",
  "name": "ガラス焼きの炉",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@7ab8b65a",
   "@38f83ac5",
   "@9c965161",
   "@fe9eeee2"
  ],
  "desc": "ガラスを焼く炉のそばから、裏の岩陰や灯りの試し場へ行ける。"
 },
 {
  "key": "@b6f72520",
  "id": "@b6f72520",
  "name": "荷物の積み替え小屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@b78feed3",
  "id": "@b78feed3",
  "name": "竜餐の石碑",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@ba0add25",
   "@38c9c353",
   "@5ccf53a9"
  ],
  "desc": "古い巡礼路に立つ石碑で、竜餐の祭壇や雷痕へ向かう目印になる。"
 },
 {
  "key": "@b8315aa8",
  "id": "@b8315aa8",
  "name": "旧渡しの沈み蔵・荷改め場",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "name:旧渡しの沈み蔵・舟入れ",
   "@a7110af5"
  ],
  "desc": "舟入れと奥の預かり庫の間で、荷を調べていたらしい。"
 },
 {
  "key": "@b845727f",
  "id": "@b845727f",
  "name": "工房街の奥の資材置き場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@dbfee91c",
   "@a15a2a5d"
  ],
  "desc": "工房街の奥にある資材置き場を抜けると、工房跡に出る。"
 },
 {
  "key": "@b87289b5",
  "id": "@b87289b5",
  "name": "広場の花壇通り",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@b872fbf5",
  "id": "@b872fbf5",
  "name": "奥へ続く石の道",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@7730914c",
   "@f382f80c",
   "@e8122f4a"
  ],
  "desc": "小広間を通らずに、水滴の落ちる小部屋へ抜けられる石の道だ。"
 },
 {
  "key": "@b8ba98a1",
  "id": "@b8ba98a1",
  "name": "家の屋根の上",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@4514db3e"
  ],
  "desc": "裏通りの奥から上がれる屋根で、路地を見下ろせるようだ。"
 },
 {
  "key": "@b8fbf977",
  "id": "@b8fbf977",
  "name": "Scoutの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@b971ab0a",
  "id": "@b971ab0a",
  "name": "古い酒場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@b9aa7dbe",
  "id": "@b9aa7dbe",
  "name": "畑の脇の小道の先",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@ab5dc2d6",
   "@f3646443"
  ],
  "desc": "街道から畑の脇を通る小道が、木立の奥の獣道につながる。"
 },
 {
  "key": "@ba0add25",
  "id": "@ba0add25",
  "name": "峠越えの古い巡礼路",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@f527ee14",
   "@b78feed3",
   "@38c9c353",
   "@03afccb0",
   "@0af47b26",
   "@f7d88f8c",
   "@5ccf53a9",
   "@f42af557",
   "@5d21f241"
  ],
  "desc": "深雪の開け地から峠向こうの祠へ続き、竜餐の石碑や祭壇を巡れる。"
 },
 {
  "key": "@ba150c73",
  "id": "@ba150c73",
  "name": "帯の突き先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@163eb34e",
   "@4828acab",
   "@78de0374"
  ],
  "desc": null
 },
 {
  "key": "@ba20310d",
  "id": "@ba20310d",
  "name": "町屋",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@c654794c"
  ],
  "desc": "工房街の外れに建つ、店と住まいを兼ねた町屋のようだ。"
 },
 {
  "key": "@ba3d8da9",
  "id": "@ba3d8da9",
  "name": "もちの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@ba75b821",
  "id": "@ba75b821",
  "name": "石畳の続きの先",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@91afd8af",
   "@e6b68f36",
   "@7e603205"
  ],
  "desc": "草木を抜けた石畳の先で、石柱の向こうへ進む道と右へ折れる道が分かれる。"
 },
 {
  "key": "@bb254a24",
  "id": "@bb254a24",
  "name": "小道の脇の裏通り",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@e8cf6419"
  ],
  "desc": "石段を上った先の小道から、脇へ折れて入る裏通りだ。"
 },
 {
  "key": "@bb59c458",
  "id": "@bb59c458",
  "name": "街役場",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "name:北街道"
  ],
  "desc": "北街道沿いにあり、街の届け出や手続きを扱う役場のようだ。"
 },
 {
  "key": "@bc12a692",
  "id": "@bc12a692",
  "name": "ヤングパワー工房",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@dbfee91c"
  ],
  "desc": "工房街で若い職人たちが腕を振るう工房らしい。"
 },
 {
  "key": "@bc1a4389",
  "id": "@bc1a4389",
  "name": "工房街の外れの許可地",
  "area": null,
  "routesKnown": true,
  "links": [
   "@fb5b1f73",
   "@9e7a9b28"
  ],
  "desc": null
 },
 {
  "key": "@bcb8776a",
  "id": "@bcb8776a",
  "name": "そるの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@bcfd2080",
  "id": "@bcfd2080",
  "name": "裏通りの奥の先の突き当たり",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@80470702",
   "@4514db3e",
   "@f04c165e",
   "@afd69fab"
  ],
  "desc": "オニキスの家と元鍛冶師のおじいさんの家に通じる突き当たりだ。"
 },
 {
  "key": "@bd003310",
  "id": "@bd003310",
  "name": "塔の上の見張り台",
  "area": "その他",
  "routesKnown": true,
  "links": [
   "@e5723ce1"
  ],
  "desc": "赤い灯の塔の上から、周囲を広く見渡せるようだ。"
 },
 {
  "key": "@bd149045",
  "id": "@bd149045",
  "name": "渡り廊下の突き当たりの物干し場",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "共用の渡り廊下の突き当たりで洗濯物を干せる。"
 },
 {
  "key": "@bd2399d1",
  "id": "@bd2399d1",
  "name": "商店街の食材店",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@0b70bfd5",
   "@9729e1eb"
  ],
  "desc": "料理の材料を扱う店で、うでなが商店にも通じる。"
 },
 {
  "key": "@bd9292e1",
  "id": "@bd9292e1",
  "name": "森の奥の小さな小屋",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@3ff7746c"
  ],
  "desc": "エルネスの古森の奥に、小さな小屋がたたずんでいる。"
 },
 {
  "key": "@bdaafda4",
  "id": "@bdaafda4",
  "name": "北街道入口の印刷所「四色堂」",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@bdef2667",
  "id": "@bdef2667",
  "name": "図書館の裏から四色広場の裏通りへ抜ける小道",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@823bddfc",
   "@c3a16b5d"
  ],
  "desc": "図書館の裏から壁沿いの小径を通って四色広場の裏通りへ抜けられる。"
 },
 {
  "key": "@bdfc75b9",
  "id": "@bdfc75b9",
  "name": "四色広場から朝の市の裏の仕分け場へ抜ける搬入口",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@be131062",
  "id": "@be131062",
  "name": "道の先",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@de0aa1da",
   "@011c4188"
  ],
  "desc": "曲がり角のすぐ先で、ここからは分かれ道がないようだ。"
 },
 {
  "key": "@be43d931",
  "id": "@be43d931",
  "name": "白砂の岸の貝殻の吹き溜まり",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@6c9cd34a"
  ],
  "desc": "下流の白砂の岸に、貝殻が吹き寄せられている。"
 },
 {
  "key": "@be7909bd",
  "id": "@be7909bd",
  "name": "西街道の角の荷捌き場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@be900228",
  "id": "@be900228",
  "name": "銀狼亭の客室202号室",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@bedd835f",
  "id": "@bedd835f",
  "name": "ミュゼッタ・ポラリスの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@bf25a6f3",
  "id": "@bf25a6f3",
  "name": "斜面の上の稜線際",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@b082edaa",
   "@5f8066f8",
   "@07204a51",
   "@8e5a743b"
  ],
  "desc": "斜面を登りきった所で、源流の森から来る道と尾根道が交わる。"
 },
 {
  "key": "@bfe23444",
  "id": "@bfe23444",
  "name": "帯の果ての水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@7164a2b4",
   "@8dd2633f",
   "@de6f4271",
   "@db912d73",
   "@263b8802",
   "@4828acab",
   "@86dcc284",
   "@c46f2dac",
   "@8ee87470",
   "@56a2b9e9",
   "@1a844db3",
   "@a6880d60"
  ],
  "desc": null
 },
 {
  "key": "@c0468445",
  "id": "@c0468445",
  "name": "うでなが商店への道",
  "area": null,
  "routesKnown": true,
  "links": [
   "@9e7a9b28",
   "@fb5b1f73"
  ],
  "desc": null
 },
 {
  "key": "@c06a3faa",
  "id": "@c06a3faa",
  "name": "ばるの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@c1edd3e7",
  "id": "@c1edd3e7",
  "name": "根伝いの岸の上流",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@f79727df",
   "@a6bc83be",
   "@6b1eb0d1"
  ],
  "desc": "小石の岸から来る道と根伝いの道が合流し、さらに上流へ続く。"
 },
 {
  "key": "@c26c5170",
  "id": "@c26c5170",
  "name": "三つの黒岩の先",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@ea524ace"
  ],
  "desc": "張り出した岩を回り込み、三つの黒岩を越えた先は行き止まりのようだ。"
 },
 {
  "key": "@c3091423",
  "id": "@c3091423",
  "name": "橋から東への街道",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@3f7ee0c8",
   "@6bd93718"
  ],
  "desc": "広場の橋から東に延び、東街道に合流する道だ。"
 },
 {
  "key": "@c32ed3a9",
  "id": "@c32ed3a9",
  "name": "四色広場の市の売り場",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@d71f38aa",
   "@481b9121",
   "@1a6687f9",
   "@26b39657",
   "@fde0d752",
   "@b536ec44",
   "@2eedce7c",
   "@063a6318"
  ],
  "desc": "革細工の店や蜂蜜、砂糖を売る荷車が並ぶ市の一角だ。"
 },
 {
  "key": "@c381ee0e",
  "id": "@c381ee0e",
  "name": "小橋跡",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@271b8e9d"
  ],
  "desc": "水路下流の廃工場のそばに、小さな橋の跡が残る。"
 },
 {
  "key": "@c3a16b5d",
  "id": "@c3a16b5d",
  "name": "街の図書館",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@10fae194",
   "@2b7229fd",
   "@5ee7fafc",
   "@a6bdac4d",
   "@bdef2667",
   "@925cdd70",
   "@96639562",
   "@b971ab0a"
  ],
  "desc": "広場北通りの図書館で、二階には閲覧席と魔法や実用書の棚がある。"
 },
 {
  "key": "@c4386f5e",
  "id": "@c4386f5e",
  "name": "工房 窯と槌の裏の井戸端",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@f448db4d"
  ],
  "desc": "工房「窯と槌」の裏にある井戸端から魔法書店ロロアへ行ける。"
 },
 {
  "key": "@c43de19a",
  "id": "@c43de19a",
  "name": "水路の下流の葦際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@e6fd1097",
   "@dd2c2b91",
   "@eabf0d0a",
   "@25e3a2ad"
  ],
  "desc": null
 },
 {
  "key": "@c4672173",
  "id": "@c4672173",
  "name": "裏手の小道の奥",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@78156318",
   "@03bb22dc"
  ],
  "desc": "裏手の小道を奥へ進むと、塀に沿った道に出る。"
 },
 {
  "key": "@c46f2dac",
  "id": "@c46f2dac",
  "name": "帯の先端の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@8dd2633f",
   "@de6f4271",
   "@bfe23444"
  ],
  "desc": null
 },
 {
  "key": "@c4896b60",
  "id": "@c4896b60",
  "name": "傾いた道しるべの先",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@1b5eb212",
   "@6bac455d",
   "@08fe601e"
  ],
  "desc": "傾いた道しるべの先で、奥の通路と光のすじをたどる道に分かれる。"
 },
 {
  "key": "@c4e81498",
  "id": "@c4e81498",
  "name": "青い炎の組合事務所",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@c5683e34",
  "id": "@c5683e34",
  "name": "装い屋の裏手の路地",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@0195bc93",
   "@b536ec44",
   "@481b9121"
  ],
  "desc": "装い屋の裏手を通り、四色広場の裏通りへ抜けられる。"
 },
 {
  "key": "@c64d7abf",
  "id": "@c64d7abf",
  "name": "冒険者ギルドの脇の掲示の控え所",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@732b6dab"
  ],
  "desc": "冒険者ギルドの脇で、掲示する依頼書を整理する場所らしい。"
 },
 {
  "key": "@c654794c",
  "id": "@c654794c",
  "name": "工房街の外れ",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@8a678d81",
   "@3b3ed184",
   "@ffce04f6",
   "@dbfee91c",
   "@ba20310d",
   "@53fe7ad1",
   "@4a7cda4c"
  ],
  "desc": "工房街の端で、結晶の研究室や粘土場、水汲み場へ道が分かれる。"
 },
 {
  "key": "@c692cd43",
  "id": "@c692cd43",
  "name": "Museの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@c6e32dd5",
  "id": "@c6e32dd5",
  "name": "水路の最奥への接続",
  "area": null,
  "routesKnown": true,
  "links": [
   "@1a65b220",
   "@d15efa35"
  ],
  "desc": null
 },
 {
  "key": "@c6ed7798",
  "id": "@c6ed7798",
  "name": "岩壁沿いの獣道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@761e67d6",
   "@20e7a9b3"
  ],
  "desc": "松林の入口から黒い窪みの前まで、岩壁沿いに獣道が続く。"
 },
 {
  "key": "@c722c988",
  "id": "@c722c988",
  "name": "船着き場仕分け場裏の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@56b9b8f3"
  ],
  "desc": null
 },
 {
  "key": "@c72a8444",
  "id": "@c72a8444",
  "name": "拠点の裏手の川岸の奥",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@c7790154",
  "id": "@c7790154",
  "name": "薬局",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@0b70bfd5",
   "@2b7c0cb8",
   "@9729e1eb"
  ],
  "desc": "診療所やうでなが商店に通じる、商店街の薬を扱う店だ。"
 },
 {
  "key": "@c7db8406",
  "id": "@c7db8406",
  "name": "果ての先の帯の続き",
  "area": null,
  "routesKnown": true,
  "links": [
   "@38f8fcb2",
   "@db912d73"
  ],
  "desc": null
 },
 {
  "key": "@c7e98e9a",
  "id": "@c7e98e9a",
  "name": "東の街道の茶屋跡",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@c88d99d0",
  "id": "@c88d99d0",
  "name": "灯火のギルドの水辺の拠点",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@908040c1",
   "@c72a8444",
   "@7a26410c",
   "@d5e4241c",
   "@79772fcc",
   "@0d71e162",
   "@91af5d74",
   "@b3a39ffe",
   "@6a46db33",
   "@22836196"
  ],
  "desc": "手当て所と休み処を備えた、灯火のギルドの水辺の拠点だ。"
 },
 {
  "key": "@ca5f0988",
  "id": "@ca5f0988",
  "name": "二本線の先の窪み",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@02072748"
  ],
  "desc": "冷気の漂う下り道では、二本の線が窪みの目印になるようだ。"
 },
 {
  "key": "@caf3eeb7",
  "id": "@caf3eeb7",
  "name": "船着き場への下流道",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@7a26410c",
   "@0b70bfd5"
  ],
  "desc": "船着き場とうでなが商店を結ぶ下流の道だ。"
 },
 {
  "key": "@cbcb0542",
  "id": "@cbcb0542",
  "name": "南の街道の馬の休み場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@cbe17e60",
  "id": "@cbe17e60",
  "name": "朝の市の奥の荷置き場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@cd1b0aac",
  "id": "@cd1b0aac",
  "name": "淀みの骨拾い",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@0a50a94a"
  ],
  "desc": "下流の淀みに流れ着いた骨を拾えるらしい。"
 },
 {
  "key": "@cd47aaf1",
  "id": "@cd47aaf1",
  "name": "水車小屋裏の雑木林",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@949dd279"
  ],
  "desc": "営繕商会の水車小屋の裏手には、さまざまな木が茂っている。"
 },
 {
  "key": "@cdfc5092",
  "id": "@cdfc5092",
  "name": "根の帯の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@68b2ac9b"
  ],
  "desc": null
 },
 {
  "key": "@ceb40082",
  "id": "@ceb40082",
  "name": "川沿いの道の下流の岸辺",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@d28a5964",
   "@7213a36c"
  ],
  "desc": "川原から流れに沿って下ると、砂州へ続く岸辺に出る。"
 },
 {
  "key": "@cf6346c0",
  "id": "@cf6346c0",
  "name": "焼け焦げた廃墟",
  "area": "その他",
  "routesKnown": true,
  "links": [
   "@e13e0aeb",
   "@7087f42a"
  ],
  "desc": "ヴァルドの赤台地と灰の窪みの間に、焼け焦げた廃墟が残る。"
 },
 {
  "key": "@cf6dfdc5",
  "id": "@cf6dfdc5",
  "name": "渡り廊下荘の裏手の雨よけ通路",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@a6326697",
   "@81174ad8",
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の裏を通り、南街道や中庭へ抜ける雨よけ通路だ。"
 },
 {
  "key": "@cfee6008",
  "id": "@cfee6008",
  "name": "水車谷の工房群の売店",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@b33cbea5",
   "@949dd279"
  ],
  "desc": "素材屋通りから行ける売店で、水車谷の工房の品を扱うらしい。"
 },
 {
  "key": "@d02441c0",
  "id": "@d02441c0",
  "name": "川上流の古い段丘と石組み",
  "area": null,
  "routesKnown": true,
  "links": [
   "@56b9b8f3",
   "@e662071d"
  ],
  "desc": null
 },
 {
  "key": "@d11dac2a",
  "id": "@d11dac2a",
  "name": "訓練場の隅の道具小屋",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@80a1b4ac"
  ],
  "desc": "冒険者ギルド裏の訓練場で使う道具を収めた小屋らしい。"
 },
 {
  "key": "@d12546a8",
  "id": "@d12546a8",
  "name": "横丁の先の商店街の裏手の荷置き場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@d1339f08",
  "id": "@d1339f08",
  "name": "タンジィの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@d14e9fb2",
  "id": "@d14e9fb2",
  "name": "リオナの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@d15efa35",
  "id": "@d15efa35",
  "name": "水路の最奥",
  "area": null,
  "routesKnown": true,
  "links": [
   "@d315ed04",
   "@68b2ac9b",
   "@c6e32dd5"
  ],
  "desc": null
 },
 {
  "key": "@d20fb0d2",
  "id": "@d20fb0d2",
  "name": "ティールーム雨音",
  "area": null,
  "routesKnown": true,
  "links": [
   "@a0de894b"
  ],
  "desc": null
 },
 {
  "key": "@d24d3448",
  "id": "@d24d3448",
  "name": "四色広場の依頼掲示板",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@3399964c"
  ],
  "desc": "討伐依頼とは別に、街のさまざまな頼み事が掲示されるようだ。"
 },
 {
  "key": "@d270b66d",
  "id": "@d270b66d",
  "name": "図書館",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb",
   "@f448db4d"
  ],
  "desc": "商店街からも魔法書店ロロアからも立ち寄れる図書館だ。"
 },
 {
  "key": "@d28a5964",
  "id": "@d28a5964",
  "name": "川原から下流へ続く川沿いの道",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@e7d43747",
   "@ceb40082",
   "@7213a36c"
  ],
  "desc": "橋の下の川原から、川沿いに下流の岸辺や砂州へ続く道だ。"
 },
 {
  "key": "@d315ed04",
  "id": "@d315ed04",
  "name": "水路の奥の先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@8a99489d",
   "@d15efa35"
  ],
  "desc": null
 },
 {
  "key": "@d3867f47",
  "id": "@d3867f47",
  "name": "噴水脇の小さな花壇",
  "area": null,
  "routesKnown": true,
  "links": [
   "@56b9b8f3"
  ],
  "desc": null
 },
 {
  "key": "@d42182f6",
  "id": "@d42182f6",
  "name": "水門下流の水路点検道",
  "area": null,
  "routesKnown": true,
  "links": [
   "@55ec0e9e",
   "@8c7ea698"
  ],
  "desc": null
 },
 {
  "key": "@d4e71129",
  "id": "@d4e71129",
  "name": "商店街の革細工の店先",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb"
  ],
  "desc": "商店街に面した店先に、革細工の品が並ぶようだ。"
 },
 {
  "key": "@d58f4805",
  "id": "@d58f4805",
  "name": "古森の小さな沢",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@7f851277",
   "@2ad42987",
   "@2db74d30",
   "@2b90151e",
   "@63a956a8",
   "@3ff7746c",
   "@1deaacea"
  ],
  "desc": "古森を流れる小さな沢で、源流には雫の庭がある。"
 },
 {
  "key": "@d59ee97f",
  "id": "@d59ee97f",
  "name": "鞍部の先の道",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@70868d07",
   "@12a44b20"
  ],
  "desc": "尾根のくぼみを越え、一合目の大斜面と二合目の樅林を結ぶ道だ。"
 },
 {
  "key": "@d5e4241c",
  "id": "@d5e4241c",
  "name": "手当て所の小部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@d5e976a5",
  "id": "@d5e976a5",
  "name": "中庭の隅の古井戸",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@925cdd70"
  ],
  "desc": "図書館の中庭の片隅に、古い井戸がひっそりと残る。"
 },
 {
  "key": "@d5f4be62",
  "id": "@d5f4be62",
  "name": "曲がり角の先の奥の家の中",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@d6a163b6",
  "id": "@d6a163b6",
  "name": "石畳の脇道",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@4defaca8"
  ],
  "desc": "橋のたもとから分かれる石畳の道は、行き止まりのようだ。"
 },
 {
  "key": "@d71f38aa",
  "id": "@d71f38aa",
  "name": "朝夕の市通り",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@9e9ba277",
   "@09414fc6",
   "@bdfc75b9",
   "@1ca7851b",
   "@5423eafb",
   "@c32ed3a9",
   "@1a6687f9"
  ],
  "desc": "朝の市と夜の市に通じ、横丁を抜けると商店街に出る。"
 },
 {
  "key": "@d74e4d05",
  "id": "@d74e4d05",
  "name": "淀みの杭の跡の浅瀬",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@0a50a94a"
  ],
  "desc": "淀みの浅瀬には、杭を打った跡が残っている。"
 },
 {
  "key": "@d7867375",
  "id": "@d7867375",
  "name": "黒髪ロングの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面した黒髪ロングの部屋だ。"
 },
 {
  "key": "@d78b68c6",
  "id": "@d78b68c6",
  "name": "精肉店",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb"
  ],
  "desc": "商店街で料理に使う肉を切り分けて売っているらしい。"
 },
 {
  "key": "@d82b8b32",
  "id": "@d82b8b32",
  "name": "ガラス工房の裏の硝子置き場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@f2647c8e",
   "@1119664b"
  ],
  "desc": "ガラス工房裏の硝子置き場を抜けると、休憩小屋に出る。"
 },
 {
  "key": "@d864d95a",
  "id": "@d864d95a",
  "name": "錬金アトリエ・ミュゼット",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@d888b765",
  "id": "@d888b765",
  "name": "美雨音の部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@d8d352c7",
  "id": "@d8d352c7",
  "name": "川原の奥の岩陰",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@d9497e1d",
  "id": "@d9497e1d",
  "name": "ワークマン",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@dbfee91c"
  ],
  "desc": "工房街で職人向けの作業着や道具を扱う店らしい。"
 },
 {
  "key": "@d9517bfb",
  "id": "@d9517bfb",
  "name": "裏通りから針と糸の看板の縫い屋へ抜ける小道",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@34c35ca1",
   "@481b9121"
  ],
  "desc": "四色広場の裏通りから縫い屋へ続く小道で、針と糸の看板が目印だ。"
 },
 {
  "key": "@d9b4200e",
  "id": "@d9b4200e",
  "name": "地図の家前の掲示場",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@1eb0f1e5",
   "@8ae037eb",
   "@732b6dab",
   "@ee7583e1",
   "@3399964c",
   "@1a6687f9"
  ],
  "desc": "地図の家の前にあり、知らせ板や冒険者ギルドに通じる掲示場だ。"
 },
 {
  "key": "@da1e3a5c",
  "id": "@da1e3a5c",
  "name": "灯台守の炉（第3層・炉火の底）",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@0081820d"
  ],
  "desc": "竜の火の奥からさらに下ると、炉火の底と呼ばれる第3層に着く。"
 },
 {
  "key": "@da8d2487",
  "id": "@da8d2487",
  "name": "氷の下の川の岸辺",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@80627f6c",
   "@6250e634"
  ],
  "desc": "氷の下の川岸には、水飲み場へ続く獣道がある。"
 },
 {
  "key": "@dabae6da",
  "id": "@dabae6da",
  "name": "大樹の基部の裏側",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@e218f08f",
   "@18219318",
   "@e6f3c05f"
  ],
  "desc": "大樹の幹の裏側から、根の陰に隠れた水源へ進める。"
 },
 {
  "key": "@daf93429",
  "id": "@daf93429",
  "name": "殺人道場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@db5322ff",
  "id": "@db5322ff",
  "name": "きなこの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@db912d73",
  "id": "@db912d73",
  "name": "果ての先の帯",
  "area": null,
  "routesKnown": true,
  "links": [
   "@38f8fcb2",
   "@c7db8406",
   "@bfe23444"
  ],
  "desc": null
 },
 {
  "key": "@dba38957",
  "id": "@dba38957",
  "name": "シャオの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@dbfee91c",
  "id": "@dbfee91c",
  "name": "工房街",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@1fffe8f8",
   "@8455f0c8",
   "@d864d95a",
   "@bc12a692",
   "@ffce04f6",
   "@0729780b",
   "@5ef66836",
   "@1119664b",
   "@7a26410c",
   "@e26c04dc",
   "@0b113bbf",
   "@b845727f",
   "@44119a95",
   "@d9497e1d",
   "@c654794c",
   "@9729e1eb"
  ],
  "desc": "木工やガラス、錬金術の工房が集まり、船着き場にも通じる街だ。"
 },
 {
  "key": "@dc110d6e",
  "id": "@dc110d6e",
  "name": "氷穴",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@aa5b59fc",
   "@1860b3b6",
   "@f75677ff"
  ],
  "desc": "雪道から続く氷穴で、結晶採掘所の詰所と割れ目の奥へ道が分かれる。"
 },
 {
  "key": "@dc6fe8c0",
  "id": "@dc6fe8c0",
  "name": "住宅区の共同井戸",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@dffa9745",
   "@212c6e5d"
  ],
  "desc": "住宅区の住人たちが共同で使う水くみ場だ。"
 },
 {
  "key": "@dce957f4",
  "id": "@dce957f4",
  "name": "歯車の眠る蔵",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@1fffe8f8"
  ],
  "desc": "魔女マノンの工房に通じる蔵で、歯車が静かに眠っているようだ。"
 },
 {
  "key": "@dd25bda6",
  "id": "@dd25bda6",
  "name": "道の先のその先",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@a45b07a2",
   "@2c51cb8b"
  ],
  "desc": "長い一本道も、ここを過ぎると次が突き当たりだ。"
 },
 {
  "key": "@dd2c2b91",
  "id": "@dd2c2b91",
  "name": "向こう岸の荷揚げ場",
  "area": null,
  "routesKnown": true,
  "links": [
   "@c43de19a",
   "@54a7d232",
   "@39d12937",
   "@e8e20d56"
  ],
  "desc": null
 },
 {
  "key": "@dd321ebc",
  "id": "@dd321ebc",
  "name": "松とモミの林",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@9874124f",
   "@12d8ef4f"
  ],
  "desc": "北の街道と風鳴りの大穴への山道をつなぐ針葉樹の林だ。"
 },
 {
  "key": "@dda0a345",
  "id": "@dda0a345",
  "name": "南街道の掲示板前",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@ddcd75b5",
  "id": "@ddcd75b5",
  "name": "街外れの街道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@de0aa1da",
  "id": "@de0aa1da",
  "name": "道の先の続き",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@a45b07a2",
   "@be131062"
  ],
  "desc": "橋の先から続く一本道の、ちょうど中ほどにあたる。"
 },
 {
  "key": "@de33564e",
  "id": "@de33564e",
  "name": "干潟の岩陰の窪み",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@68517cc9",
   "@0822db7c"
  ],
  "desc": "干潟の岩陰にある窪みから、潮溜まりの白い棚へ進める。"
 },
 {
  "key": "@de6f4271",
  "id": "@de6f4271",
  "name": "線の先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@c46f2dac",
   "@bfe23444"
  ],
  "desc": null
 },
 {
  "key": "@dee68817",
  "id": "@dee68817",
  "name": "五十六の先の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@eabf0d0a",
   "@4244d9f6",
   "@7ab91c70"
  ],
  "desc": null
 },
 {
  "key": "@def4ddd6",
  "id": "@def4ddd6",
  "name": "東街道（市内）",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@1a6687f9",
   "@31a34342",
   "@212c6e5d",
   "@726fc333",
   "@b87289b5",
   "@60a8adbf",
   "@969859be",
   "@a0de894b"
  ],
  "desc": "四色広場から住宅区や旅人の宿へ通じる東の街道だ。"
 },
 {
  "key": "@df147d87",
  "id": "@df147d87",
  "name": "東の街道の深い木立区間",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@f3646443",
   "@1e42129a",
   "@2c2af060"
  ],
  "desc": "行商小宿の東で木立が深まり、街道から古森へ続く踏み跡が分かれる。"
 },
 {
  "key": "@df4e7e29",
  "id": "@df4e7e29",
  "name": "時計台の裏階段",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@9831280b",
   "@8ae037eb"
  ],
  "desc": "時計台の裏手に回って階段を上ると、踊り場に出る。"
 },
 {
  "key": "@dfb8fb50",
  "id": "@dfb8fb50",
  "name": "南の街道の外れの道標の広場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@dffa9745",
  "id": "@dffa9745",
  "name": "住宅区の共同井戸の先のルナの家",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@e00ec5be",
  "id": "@e00ec5be",
  "name": "湿原の水路沿いから小舟の岸へ抜ける水際の小道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@e00f050b",
  "id": "@e00f050b",
  "name": "工房街の外れの粘土場への歩行区間",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@e0d5b1a0",
  "id": "@e0d5b1a0",
  "name": "ミチコ食堂2号店",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@a199dfc4",
   "@a3062612",
   "@3c9b0e4d",
   "@10fae194",
   "@4d00fe3a"
  ],
  "desc": "広場北通りの食堂で、脇に薪置き場、裏手に勝手口がある。"
 },
 {
  "key": "@e0e48f14",
  "id": "@e0e48f14",
  "name": "灰の坂の上の岩場",
  "area": "西方面",
  "routesKnown": true,
  "links": [
   "@a8ae3f65",
   "@0ddb9f55",
   "@21029fe5"
  ],
  "desc": "灰の坂を上り切った岩場の奥には風穴がある。"
 },
 {
  "key": "@e0eea32d",
  "id": "@e0eea32d",
  "name": "花壇の奥の茂みの先",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@5c7e6f21"
  ],
  "desc": "花壇の奥の茂みに隠れ、広場からは見えにくい一角のようだ。"
 },
 {
  "key": "@e0f8107c",
  "id": "@e0f8107c",
  "name": "冷気の溜まる奥壁",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@090a9a4c",
   "@9909cfc7"
  ],
  "desc": "冷気の溜まる奥の壁際から、光る粒の境目へ進める。"
 },
 {
  "key": "@e13e0aeb",
  "id": "@e13e0aeb",
  "name": "爪痕の獣が通う灰の窪み",
  "area": "その他",
  "routesKnown": true,
  "links": [
   "@cf6346c0",
   "@843ad3d8"
  ],
  "desc": "焼け跡の先にある灰の窪みには、爪痕の獣が通うらしい。"
 },
 {
  "key": "@e1bfb4e3",
  "id": "@e1bfb4e3",
  "name": "ネーヴァの湿原",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@4ac57752",
   "@a38a108e",
   "@3216a793",
   "@e47925b6",
   "@e00ec5be"
  ],
  "desc": "葦原と水路が広がる湿原で、水際の小道は潮待ちの門へ続く。"
 },
 {
  "key": "@e1e8c632",
  "id": "@e1e8c632",
  "name": "白いお台所",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@75050dff"
  ],
  "desc": "白明教大聖堂にあり、聖堂の人々の食事を用意する台所のようだ。"
 },
 {
  "key": "@e218f08f",
  "id": "@e218f08f",
  "name": "大樹の基部の水の筋",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@dabae6da",
   "@e6f3c05f"
  ],
  "desc": "大樹の根元を流れる一筋の水をたどって、幹の裏側へ回れる。"
 },
 {
  "key": "@e24c2942",
  "id": "@e24c2942",
  "name": "干潟の小島の先の岩礁",
  "area": null,
  "routesKnown": true,
  "links": [
   "@234c510c",
   "@7a26410c",
   "@42d4f8d7"
  ],
  "desc": null
 },
 {
  "key": "@e26c04dc",
  "id": "@e26c04dc",
  "name": "工房「窯と槌」",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@dbfee91c",
   "@fd6e6d88",
   "@0f0c8ec5",
   "@f00d2b33",
   "@597fc654",
   "@e518f2db",
   "@72fa30aa",
   "@1bf3ba63"
  ],
  "desc": "奥に窯場を、裏手に井戸と資材置き場を備えた工房だ。"
 },
 {
  "key": "@e2f02b38",
  "id": "@e2f02b38",
  "name": "葦の切れ目の奥の先",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@a9a84b6b",
   "@f6e908b2"
  ],
  "desc": "葦の切れ目を奥までたどると、再び浅瀬に出られるようだ。"
 },
 {
  "key": "@e33397d2",
  "id": "@e33397d2",
  "name": "衛兵詰所",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@080db4e0",
   "@64464ce9",
   "@9b95e619",
   "@60e6f382",
   "@10fae194",
   "@15cbef52",
   "@f4ac608e",
   "@6218e111"
  ],
  "desc": "広場北通りの衛兵詰所には、裁きの間や訓練場、厩がある。"
 },
 {
  "key": "@e334fe31",
  "id": "@e334fe31",
  "name": "南街道から夜の市の裏通りへ抜ける細道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@e353713b",
  "id": "@e353713b",
  "name": "五十二の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@25e3a2ad",
   "@01e8930f"
  ],
  "desc": null
 },
 {
  "key": "@e3fe36e2",
  "id": "@e3fe36e2",
  "name": "深みの先の北の街道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@56c9289f"
  ],
  "desc": "川沿いの北街道を進み、水の深い所を通り過ぎた辺りだ。"
 },
 {
  "key": "@e47925b6",
  "id": "@e47925b6",
  "name": "潮待ちの門（第1層・小舟の岸）",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@a920453e",
   "@e00ec5be",
   "@27a73444",
   "@68517cc9",
   "@e1bfb4e3"
  ],
  "desc": "潮待ちの門の第1層で、鎖の荷上げ場や潮の引く道に通じる。"
 },
 {
  "key": "@e48e5c72",
  "id": "@e48e5c72",
  "name": "空き地の向こうの抜け道",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@f591ee1b"
  ],
  "desc": "入り組んだ路地の先で、空き地を越えた所に抜け道がある。"
 },
 {
  "key": "@e4b6926c",
  "id": "@e4b6926c",
  "name": "墓守の番所",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@e8122f4a"
  ],
  "desc": "水滴の落ちる小部屋の先にある、墓守が見張りに立つ番所らしい。"
 },
 {
  "key": "@e4ba6b6b",
  "id": "@e4ba6b6b",
  "name": "センドラの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@e518f2db",
  "id": "@e518f2db",
  "name": "工房の前の荷車置き場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@e26c04dc"
  ],
  "desc": "工房「窯と槌」の正面に設けられた荷車置き場だ。"
 },
 {
  "key": "@e5347295",
  "id": "@e5347295",
  "name": "舟置き場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@e5723ce1",
  "id": "@e5723ce1",
  "name": "赤い灯の塔",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@27a73444",
   "@bd003310"
  ],
  "desc": "鎖の荷上げ場から入れる塔で、上には見張り台がある。"
 },
 {
  "key": "@e63e4e65",
  "id": "@e63e4e65",
  "name": "帯の果ての先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@56a2b9e9",
   "@7e70675b"
  ],
  "desc": null
 },
 {
  "key": "@e659dae5",
  "id": "@e659dae5",
  "name": "窪地の西の茂みの先",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@2b90151e"
  ],
  "desc": "獣道の集まる窪地から西の茂みを抜けると、道は途切れるようだ。"
 },
 {
  "key": "@e662071d",
  "id": "@e662071d",
  "name": "川の上流の砂礫と段丘",
  "area": null,
  "routesKnown": true,
  "links": [
   "@4eeab5da",
   "@56b9b8f3",
   "@d02441c0"
  ],
  "desc": null
 },
 {
  "key": "@e6b68f36",
  "id": "@e6b68f36",
  "name": "石柱の向こうの道",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@ba75b821",
   "name:橋そのものと",
   "@0113980d"
  ],
  "desc": "橋から続く道は、石柱の向こうで石畳の道へとつながる。"
 },
 {
  "key": "@e6f3c05f",
  "id": "@e6f3c05f",
  "name": "大樹の裏手の根の間",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@1a58ba89",
   "@e218f08f",
   "@dabae6da",
   "@57faf04f"
  ],
  "desc": "水際から大樹の裏へ回ると、根の間から苔原や水の筋へ進める。"
 },
 {
  "key": "@e6fd1097",
  "id": "@e6fd1097",
  "name": "葦の切れ目の先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@b03ee07f",
   "@c43de19a"
  ],
  "desc": null
 },
 {
  "key": "@e74689be",
  "id": "@e74689be",
  "name": "夜の市の奥の横丁",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@e7d43747",
  "id": "@e7d43747",
  "name": "橋の下の川原",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@7213a36c",
   "@6bd93718",
   "@d28a5964"
  ],
  "desc": "橋の下から下流の砂州や川沿いの道へ出られる川原だ。"
 },
 {
  "key": "@e7fc6bc2",
  "id": "@e7fc6bc2",
  "name": "延長の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@56a2b9e9",
   "@1b04e561",
   "@61c76046"
  ],
  "desc": null
 },
 {
  "key": "@e8122f4a",
  "id": "@e8122f4a",
  "name": "水滴の落ちる小部屋",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@e4b6926c",
   "@4e1a3919",
   "@b872fbf5",
   "@f382f80c"
  ],
  "desc": "雫の落ちる小部屋で、墓守の番所と忘れ道の果てへ道が分かれる。"
 },
 {
  "key": "@e89f2933",
  "id": "@e89f2933",
  "name": "ハルヴァリア天峰八合目・風鳴りの刃稜",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@72af013f"
  ],
  "desc": "八合目では、刃のように細い尾根に風が鳴り響くらしい。"
 },
 {
  "key": "@e8cf6419",
  "id": "@e8cf6419",
  "name": "石段の上の先の小道",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@bb254a24",
   "@14e37fb7",
   "@6dd2dfc5"
  ],
  "desc": "橋のたもとの石段を上ると、裏通りにも抜けられる小道に出る。"
 },
 {
  "key": "@e8e20d56",
  "id": "@e8e20d56",
  "name": "門の向こうの水路の奥",
  "area": null,
  "routesKnown": true,
  "links": [
   "@dd2c2b91",
   "@8a99489d",
   "@4828acab",
   "@3c965553",
   "@96fb8d65"
  ],
  "desc": null
 },
 {
  "key": "@e8f9480a",
  "id": "@e8f9480a",
  "name": "木の上の石橋",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@08fe601e",
   "@0d9d75dd"
  ],
  "desc": "木の上に架かる石橋を渡ると、関所の二階に入れる。"
 },
 {
  "key": "@e944a527",
  "id": "@e944a527",
  "name": "冷気の続く下り",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@090a9a4c",
   "@6b636974",
   "@02072748"
  ],
  "desc": "冷気の中を下ると、底の曲がり角の手前で炎の傾く脇道に入れる。"
 },
 {
  "key": "@ea524ace",
  "id": "@ea524ace",
  "name": "張り出しの岩の向こう",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@417e6509",
   "@c26c5170"
  ],
  "desc": "張り出した岩を回り込むと、三つの黒岩の先へ道が続く。"
 },
 {
  "key": "@ea935bad",
  "id": "@ea935bad",
  "name": "物置の奥の小部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@5f31e9af"
  ],
  "desc": "渡り廊下荘の裏の物置を奥へ進むと、小部屋に出る。"
 },
 {
  "key": "@eabf0d0a",
  "id": "@eabf0d0a",
  "name": "六十の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@dee68817",
   "@c43de19a"
  ],
  "desc": null
 },
 {
  "key": "@eae66a4a",
  "id": "@eae66a4a",
  "name": "三本の刻みの先の通路",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@1c694aeb",
   "@6bac455d"
  ],
  "desc": "三本の刻みの先に延び、光の届く場所と階段の降り口を結ぶ通路だ。"
 },
 {
  "key": "@eaf337db",
  "id": "@eaf337db",
  "name": "白晶の神殿",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@f42af557"
  ],
  "desc": "峠向こうの古い祠の先に、白い結晶に彩られた神殿があるらしい。"
 },
 {
  "key": "@ebaedff7",
  "id": "@ebaedff7",
  "name": "サポちゃんの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@ebc3c57f",
  "id": "@ebc3c57f",
  "name": "商店街裏通りの朝の仕込み場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@40e14241"
  ],
  "desc": "夜回りの詰所の先で、商店街の人たちが朝の仕込みをするらしい。"
 },
 {
  "key": "@eccd5b22",
  "id": "@eccd5b22",
  "name": "橋の先の道",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@011c4188"
  ],
  "desc": "橋を渡った先から、道の曲がり角まで続く区間だ。"
 },
 {
  "key": "@ecd19b23",
  "id": "@ecd19b23",
  "name": "低い屋根の軒下の路地",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@a4a73767"
  ],
  "desc": "低い軒下を抜けると、連なる屋根を見渡せる場所に出る。"
 },
 {
  "key": "@edc1bd79",
  "id": "@edc1bd79",
  "name": "先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@56a2b9e9",
   "@8adad9d0"
  ],
  "desc": null
 },
 {
  "key": "@ee7583e1",
  "id": "@ee7583e1",
  "name": "地図の家",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@1a6687f9",
   "@40a77ecb"
  ],
  "desc": "屋根裏に資料室があり、街や周辺の地図を調べられるようだ。"
 },
 {
  "key": "@ef663742",
  "id": "@ef663742",
  "name": "ミチコの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "name:共用の渡り廊下"
  ],
  "desc": "共用の渡り廊下に面したりりむの部屋だ。"
 },
 {
  "key": "@efbf3f81",
  "id": "@efbf3f81",
  "name": "ハルヴァン連峰の山頂",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@79f7e7d4"
  ],
  "desc": "ハルヴァン連峰の頂から、周囲の峰々を一望できるらしい。"
 },
 {
  "key": "@f00d2b33",
  "id": "@f00d2b33",
  "name": "工房 窯と槌への道",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@3358f842",
   "@9729e1eb",
   "@e26c04dc",
   "@0b70bfd5"
  ],
  "desc": "商店街から工房「窯と槌」へ向かう道で、うでなが商店にも寄れる。"
 },
 {
  "key": "@f04c165e",
  "id": "@f04c165e",
  "name": "オニキスの家(路地裏奥の家)",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@f0a76d53",
  "id": "@f0a76d53",
  "name": "ハルヴァリア天峰四合目・青灯の氷洞",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@53f0accb",
   "@a545e575"
  ],
  "desc": "四合目の氷洞では、青い灯りが大氷壁への道を照らすらしい。"
 },
 {
  "key": "@f145b5a8",
  "id": "@f145b5a8",
  "name": "味噌屋",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb",
   "@b65ae13f"
  ],
  "desc": "商店街にある味噌の専門店で、油屋にも通じている。"
 },
 {
  "key": "@f21d36da",
  "id": "@f21d36da",
  "name": "Doroの家",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@f24f5d66",
  "id": "@f24f5d66",
  "name": "縫い屋の裏手の小道から日用品の店へ抜ける小道",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@89fa79aa"
  ],
  "desc": "縫い屋の裏手で枝分かれし、日用品の店へ続く小道だ。"
 },
 {
  "key": "@f25870b6",
  "id": "@f25870b6",
  "name": "帯の続く先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@5268109d",
   "@7e70675b",
   "@56a2b9e9"
  ],
  "desc": null
 },
 {
  "key": "@f2647c8e",
  "id": "@f2647c8e",
  "name": "硝子置き場の先の休憩小屋",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@d82b8b32"
  ],
  "desc": "硝子置き場の先で、工房の職人たちがひと息つく小屋らしい。"
 },
 {
  "key": "@f35b0dd4",
  "id": "@f35b0dd4",
  "name": "雪よけの脇道の南端から四色広場の裏通りへ合流する軒下の小道",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@f5b203f3",
   "@481b9121"
  ],
  "desc": "雪よけの脇道の南端から、軒下伝いに四色広場の裏通りへ出られる。"
 },
 {
  "key": "@f3646443",
  "id": "@f3646443",
  "name": "行商小宿の東の街道",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@3682fdd4",
   "@df147d87",
   "@b9aa7dbe"
  ],
  "desc": "行商小宿の東で、深い木立へ続く街道から畑沿いの小道が分かれる。"
 },
 {
  "key": "@f382f80c",
  "id": "@f382f80c",
  "name": "石の小広間",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@7730914c",
   "@e8122f4a",
   "@b872fbf5"
  ],
  "desc": "風の通る道と水滴の落ちる小部屋をつなぐ、石造りの小広間だ。"
 },
 {
  "key": "@f42af557",
  "id": "@f42af557",
  "name": "峠向こうの古い祠",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@4cafe848",
   "@eaf337db",
   "@ba0add25"
  ],
  "desc": "峠を越えた先の古い祠から、結晶の育つ空洞と白晶の神殿へ進める。"
 },
 {
  "key": "@f448db4d",
  "id": "@f448db4d",
  "name": "魔法書店ロロア",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@d270b66d",
   "@c4386f5e",
   "@9729e1eb"
  ],
  "desc": "図書館や「窯と槌」の裏の井戸端に通じる魔法書店だ。"
 },
 {
  "key": "@f45a7eb0",
  "id": "@f45a7eb0",
  "name": "北の街道の見張り台跡",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@f4ac608e",
  "id": "@f4ac608e",
  "name": "詰所の裏の厩",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@e33397d2"
  ],
  "desc": "詰所の裏手で、衛兵たちの馬を休ませているようだ。"
 },
 {
  "key": "@f50fafaf",
  "id": "@f50fafaf",
  "name": "呑み口の氷窟",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@2022232d",
   "@72af013f"
  ],
  "desc": "七合目の岩屋から入る氷窟で、奥には巣穴が口を開けている。"
 },
 {
  "key": "@f527ee14",
  "id": "@f527ee14",
  "name": "竜餐の星天石碑",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@5ccf53a9",
   "@ba0add25"
  ],
  "desc": "巡礼路と竜餐の祭壇を結ぶ道に、星空を刻んだ石碑が立つらしい。"
 },
 {
  "key": "@f591ee1b",
  "id": "@f591ee1b",
  "name": "路地の曲がり角の先の奥のさらに奥",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@b6a5f6b6",
   "@e48e5c72",
   "@03bb22dc"
  ],
  "desc": "路地の奥で、空き地へ向かう道と裏手の小道が分かれる。"
 },
 {
  "key": "@f5959b71",
  "id": "@f5959b71",
  "name": "平岩の先の曲がり岸道",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@062d0dfe",
   "@f96f9d5f"
  ],
  "desc": "平岩の先で水際に沿って曲がり、開けた岸辺へ続く道だ。"
 },
 {
  "key": "@f597efe4",
  "id": "@f597efe4",
  "name": "ミミックの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@f5b203f3",
  "id": "@f5b203f3",
  "name": "北の街道から四色広場の裏通りへ抜ける雪よけの脇道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@f60eb193",
  "id": "@f60eb193",
  "name": "街灯の並ぶ横丁",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@f6101403",
  "id": "@f6101403",
  "name": "帯の深い先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@fd31f5b1",
   "@a6880d60",
   "@367bde8d"
  ],
  "desc": null
 },
 {
  "key": "@f6ab444f",
  "id": "@f6ab444f",
  "name": "四十四の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@55ebd540",
   "@7a1bbe35"
  ],
  "desc": null
 },
 {
  "key": "@f6bc8965",
  "id": "@f6bc8965",
  "name": "軽さの増す石段",
  "area": "ダンジョン・王の忘れ道",
  "routesKnown": true,
  "links": [
   "@4e1174d5"
  ],
  "desc": "墓所の入口から、一段進むごとに体が軽くなるらしい。"
 },
 {
  "key": "@f6e908b2",
  "id": "@f6e908b2",
  "name": "下流の流れの先の浅瀬",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@e2f02b38",
   "@1deaacea",
   "@2289f2f0",
   "@a9a84b6b"
  ],
  "desc": "沢の流れが浅くなる所で、葦の切れ目へ向かう道が分かれる。"
 },
 {
  "key": "@f7046c90",
  "id": "@f7046c90",
  "name": "農場の脇の堆肥場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@f75677ff",
  "id": "@f75677ff",
  "name": "氷穴の割れ目の奥",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@dc110d6e"
  ],
  "desc": "氷穴の中の割れ目をたどると、奥で道が途切れるようだ。"
 },
 {
  "key": "@f79727df",
  "id": "@f79727df",
  "name": "根伝いの岸の上流の先",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@c1edd3e7",
   "@2ad42987"
  ],
  "desc": "木の根伝いに岸をさかのぼると、沢の源流にある雫の庭へ出る。"
 },
 {
  "key": "@f7d88f8c",
  "id": "@f7d88f8c",
  "name": "深雪の開け地",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@ba0add25",
   "@5a6914eb"
  ],
  "desc": "野営地から深い雪の積もる開け地を抜けると、古い巡礼路に出る。"
 },
 {
  "key": "@f8787683",
  "id": "@f8787683",
  "name": "アイヴィーの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@f87b7550",
  "id": "@f87b7550",
  "name": "Museの部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したMuseの部屋だ。"
 },
 {
  "key": "@f96f9d5f",
  "id": "@f96f9d5f",
  "name": "結晶の隙間の先の平岩",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@f5959b71",
   "@a777f8c0",
   "@062d0dfe"
  ],
  "desc": "結晶の隙間の先にある平岩で、二本の岸道と小道が合流する。"
 },
 {
  "key": "@fa260f6d",
  "id": "@fa260f6d",
  "name": "街役場への道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@fa34ce10",
  "id": "@fa34ce10",
  "name": "雪山の尾根",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@aa5b59fc"
  ],
  "desc": "風鳴りの大穴へ続く尾根を、冷たい風が吹き抜けるようだ。"
 },
 {
  "key": "@fb0c2fec",
  "id": "@fb0c2fec",
  "name": "旧市街の裏路地の突き当たり",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@2e9f5a13"
  ],
  "desc": "付喪堂の裏へ続く道を過ぎた先で、旧市街の裏路地が途切れる。"
 },
 {
  "key": "@fb5b1f73",
  "id": "@fb5b1f73",
  "name": "四色広場の市",
  "area": null,
  "routesKnown": true,
  "links": [
   "@bc1a4389",
   "@9e7a9b28",
   "@aed120df",
   "@212c6e5d",
   "@b66cb8be",
   "@c0468445"
  ],
  "desc": null
 },
 {
  "key": "@fbb7b424",
  "id": "@fbb7b424",
  "name": "北街道の小丘",
  "area": "北方面",
  "routesKnown": true,
  "links": [
   "@97955f37"
  ],
  "desc": "並木道の北端から登れる小丘で、北街道を見渡せるようだ。"
 },
 {
  "key": "@fbdd5f2c",
  "id": "@fbdd5f2c",
  "name": "林の切れ目",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@3ff7746c"
  ],
  "desc": "エルネスの古森で、木立がふっと途切れる場所だ。"
 },
 {
  "key": "@fbf9eeee",
  "id": "@fbf9eeee",
  "name": "岩壁沿いの湧き水の細道",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@3da60518",
   "@0c51be8e"
  ],
  "desc": "岩壁の足元から、水が湧く割れ目の奥まで続く細道だ。"
 },
 {
  "key": "@fc3a9da7",
  "id": "@fc3a9da7",
  "name": "スピ乃の部屋",
  "area": "南方面",
  "routesKnown": true,
  "links": [
   "@01a12f84"
  ],
  "desc": "渡り廊下荘の共用廊下に面したスピ乃の部屋だ。"
 },
 {
  "key": "@fc40349a",
  "id": "@fc40349a",
  "name": "風鳴りの大穴の入口",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@12d8ef4f",
   "@7d59a185"
  ],
  "desc": "山道の先で大穴が口を開け、内側の最初の区画へと続く。"
 },
 {
  "key": "@fc83ca01",
  "id": "@fc83ca01",
  "name": "酒屋兼醸造所",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb"
  ],
  "desc": "商店街の一角で、酒造りと販売の両方を手がける店だ。"
 },
 {
  "key": "@fcaf2168",
  "id": "@fcaf2168",
  "name": "五十の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@58bca192",
   "@25e3a2ad"
  ],
  "desc": null
 },
 {
  "key": "@fd12ca7d",
  "id": "@fd12ca7d",
  "name": "だぶちの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@fd31f5b1",
  "id": "@fd31f5b1",
  "name": "深い先の先の水際",
  "area": null,
  "routesKnown": true,
  "links": [
   "@f6101403",
   "@08957091",
   "@a6880d60"
  ],
  "desc": null
 },
 {
  "key": "@fd5683dc",
  "id": "@fd5683dc",
  "name": "船着き場の倉庫裏",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@fd6e6d88",
  "id": "@fd6e6d88",
  "name": "窯と槌の裏の資材置き場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@ab68d3b4",
   "@e26c04dc"
  ],
  "desc": "工房裏の資材の山を縫って進むと、薪置き場に出る。"
 },
 {
  "key": "@fde0d752",
  "id": "@fde0d752",
  "name": "蜂蜜を売る荷車",
  "area": "広場と市街中心",
  "routesKnown": true,
  "links": [
   "@1a6687f9",
   "@c32ed3a9"
  ],
  "desc": "四色広場の市に出ている蜂蜜売りの荷車だ。"
 },
 {
  "key": "@fdffd45f",
  "id": "@fdffd45f",
  "name": "かさねの部屋",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@fe22d439",
  "id": "@fe22d439",
  "name": "四十七の曲がり先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@27563806",
   "@950a0aac",
   "@96fb8d65"
  ],
  "desc": null
 },
 {
  "key": "@fe9eeee2",
  "id": "@fe9eeee2",
  "name": "灯りの試し場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@b6b71b33"
  ],
  "desc": "炉で焼いたガラスを通して、灯りの具合を確かめる場所らしい。"
 },
 {
  "key": "@feab5aa6",
  "id": "@feab5aa6",
  "name": "四色広場の夜の市の刃物屋台",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "2026-12-15の収集で routes に現れた場所"
 },
 {
  "key": "@fed96d68",
  "id": "@fed96d68",
  "name": "茂みの先の石畳",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@91afd8af",
   "@808b3f73"
  ],
  "desc": "茂みの先から木の幹の向こうまで、草木の間を石畳が延びる。"
 },
 {
  "key": "@ff41a161",
  "id": "@ff41a161",
  "name": "氷の奥の水源",
  "area": "ハルヴァン連峰・雪山",
  "routesKnown": true,
  "links": [
   "@75a867b3"
  ],
  "desc": "氷の下の川をさかのぼると、氷の奥で流れの源にたどり着く。"
 },
 {
  "key": "@ffce04f6",
  "id": "@ffce04f6",
  "name": "工房街の外れの水汲み場",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@c654794c",
   "@dbfee91c"
  ],
  "desc": "工房街の外れで、職人たちが作業用の水を汲むようだ。"
 },
 {
  "key": "@fffc41b8",
  "id": "@fffc41b8",
  "name": "結晶の岸道の奥",
  "area": "結晶地帯・峠の先",
  "routesKnown": true,
  "links": [
   "@2ca349d4",
   "@6edf5721"
  ],
  "desc": "氷の下の川を下った先に、結晶に縁取られた岸道が続くようだ。"
 },
 {
  "key": "name:うでなが商店",
  "id": null,
  "name": "うでなが商店",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb"
  ],
  "desc": "商店街の食材店や船着き場への下流道からも立ち寄れる店だ。"
 },
 {
  "key": "name:ミチコ食堂",
  "id": null,
  "name": "ミチコ食堂",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "ミチコの食堂（1号店）"
 },
 {
  "key": "name:付喪堂（アザミの店）",
  "id": null,
  "name": "付喪堂（アザミの店）",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "アザミのお店。カバンの受け取り場所"
 },
 {
  "key": "name:住宅区",
  "id": null,
  "name": "住宅区",
  "area": "東方面",
  "routesKnown": true,
  "links": [
   "@3f7ee0c8",
   "@9e7a9b28",
   "@dc6fe8c0"
  ],
  "desc": "東街道につながる住宅地で、共同井戸とうまじ食堂がある。"
 },
 {
  "key": "name:共用の渡り廊下",
  "id": null,
  "name": "共用の渡り廊下",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。"
 },
 {
  "key": "name:北街道",
  "id": null,
  "name": "北街道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。"
 },
 {
  "key": "name:南街道",
  "id": null,
  "name": "南街道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。"
 },
 {
  "key": "name:古本・写本の店先",
  "id": null,
  "name": "古本・写本の店先",
  "area": null,
  "routesKnown": true,
  "links": [
   "@9729e1eb",
   "name:商店街の花売りの店先"
  ],
  "desc": null
 },
 {
  "key": "name:商店街の花売りの店先",
  "id": null,
  "name": "商店街の花売りの店先",
  "area": "商店街・工房街",
  "routesKnown": true,
  "links": [
   "@9729e1eb",
   "name:古本・写本の店先"
  ],
  "desc": "花を売る店先から、古本と写本の店へも行ける。"
 },
 {
  "key": "name:夜の市",
  "id": null,
  "name": "夜の市",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "朝夕の市通りから行ける"
 },
 {
  "key": "name:旧・ヌカ・コーラ販売所 四色広場出張店",
  "id": null,
  "name": "旧・ヌカ・コーラ販売所 四色広場出張店",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・北街道の並木の先の見晴らし",
  "id": null,
  "name": "旧・北街道の並木の先の見晴らし",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・商店街のうでなが商店",
  "id": null,
  "name": "旧・商店街のうでなが商店",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・噴水裏の水路沿いの道",
  "id": null,
  "name": "旧・噴水裏の水路沿いの道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・四色広場から南街道の掲示板前へ抜ける小道",
  "id": null,
  "name": "旧・四色広場から南街道の掲示板前へ抜ける小道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・四色広場の噴水の裏手の花壇の奥",
  "id": null,
  "name": "旧・四色広場の噴水の裏手の花壇の奥",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・四色広場の夜の市の屋台の並びの奥のさらに奥の先",
  "id": null,
  "name": "旧・四色広場の夜の市の屋台の並びの奥のさらに奥の先",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・四色広場の朝の市の裏の仕分け場",
  "id": null,
  "name": "旧・四色広場の朝の市の裏の仕分け場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・四色広場の朝の市の裏の仕分け場の奥",
  "id": null,
  "name": "旧・四色広場の朝の市の裏の仕分け場の奥",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・四色広場の衛兵詰所の裏の物置の奥",
  "id": null,
  "name": "旧・四色広場の衛兵詰所の裏の物置の奥",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・地図の家から四色広場への歩行区間",
  "id": null,
  "name": "旧・地図の家から四色広場への歩行区間",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・地図の家の裏の小道",
  "id": null,
  "name": "旧・地図の家の裏の小道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・広場の噴水の水の流れ",
  "id": null,
  "name": "旧・広場の噴水の水の流れ",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・広場の噴水の裏手",
  "id": null,
  "name": "旧・広場の噴水の裏手",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・広場の噴水の裏手の花壇",
  "id": null,
  "name": "旧・広場の噴水の裏手の花壇",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・広場裏の空き地",
  "id": null,
  "name": "旧・広場裏の空き地",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・時計台の裏階段",
  "id": null,
  "name": "旧・時計台の裏階段",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・時計台の裏階段の踊り場",
  "id": null,
  "name": "旧・時計台の裏階段の踊り場",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・渡り廊下荘の入口",
  "id": null,
  "name": "旧・渡り廊下荘の入口",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧・癒し処 白夜庵",
  "id": null,
  "name": "旧・癒し処 白夜庵",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "道の整理の前は四色広場から直接行けた場所。現行の到達経路は未確認で、収集の対象。"
 },
 {
  "key": "name:旧渡しの沈み蔵・舟入れ",
  "id": null,
  "name": "旧渡しの沈み蔵・舟入れ",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。"
 },
 {
  "key": "name:旧渡しの沈み蔵・舟入れ（@294cbe29。「旧渡しの沈み蔵・舟入れへの道」とも）",
  "id": null,
  "name": "旧渡しの沈み蔵・舟入れ（@294cbe29。「旧渡しの沈み蔵・舟入れへの道」とも）",
  "area": "船着き場・川沿い",
  "routesKnown": true,
  "links": [
   "@0a50a94a",
   "@b8315aa8"
  ],
  "desc": "下流の淀みから沈み蔵の荷改め場へ通じる舟入れだ。"
 },
 {
  "key": "name:朝の市",
  "id": null,
  "name": "朝の市",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "朝夕の市通りから行ける"
 },
 {
  "key": "name:橋そのものと",
  "id": null,
  "name": "橋そのものと",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。"
 },
 {
  "key": "name:灯台守の炉",
  "id": null,
  "name": "灯台守の炉",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。"
 },
 {
  "key": "name:結晶の空洞",
  "id": null,
  "name": "結晶の空洞",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。",
  "note": "再訪計画の対象。到達経路は場面の記録で確認する"
 },
 {
  "key": "name:西街道",
  "id": null,
  "name": "西街道",
  "area": "未収集",
  "routesKnown": false,
  "links": null,
  "desc": "行き先として名前だけが分かっている場所です。接続はまだ収集できていません。"
 }
]
```

## edges

from_key と to_key のタブ区切り。links と同じ内容を、経路探索用に平坦化したもの。

```tsv
@004055c5	@2b90151e
@004055c5	@b082edaa
@0081820d	@3cc8633c
@0081820d	@da1e3a5c
@00c00228	@7ab8b65a
@00c00228	@02072748
@0113980d	@02f768cb
@0113980d	@e6b68f36
@011c4188	@be131062
@011c4188	@eccd5b22
@01473ab6	@acaf4c78
@0195bc93	@481b9121
@0195bc93	@c5683e34
@01a12f84	@cf6dfdc5
@01a12f84	@b076da89
@01a12f84	@515f3f25
@01a12f84	@8fb8b253
@01a12f84	@a0509dae
@01a12f84	@a3e7a447
@01a12f84	@bd149045
@01a12f84	@35686cb7
@01a12f84	@172dff3c
@01a12f84	@3045a7bc
@01a12f84	@a5fd08bd
@01a12f84	@3af3552d
@01a12f84	@433b9989
@01a12f84	@5f31e9af
@01a12f84	@45ad2e8e
@01a12f84	@284965a4
@01a12f84	@1379924b
@01a12f84	@7ef3ed0b
@01a12f84	@05dd3efa
@01a12f84	@36426397
@01a12f84	@9552d110
@01a12f84	@bedd835f
@01a12f84	@f8787683
@01a12f84	@a23f2a0e
@01a12f84	@d888b765
@01a12f84	@3f567856
@01a12f84	@ebaedff7
@01a12f84	@b8fbf977
@01a12f84	@5e8069a7
@01a12f84	@1639762b
@01a12f84	@ba3d8da9
@01a12f84	@8219e2e3
@01a12f84	@a00a8c98
@01a12f84	@767de50a
@01a12f84	@bcb8776a
@01a12f84	@d7867375
@01a12f84	@aeea2f55
@01a12f84	@078e40ee
@01a12f84	@6b5dadb7
@01a12f84	@8e020dbe
@01a12f84	@365f286d
@01a12f84	@0a09ccfe
@01a12f84	@1e8f451d
@01a12f84	@1ac46f35
@01a12f84	@b49da224
@01a12f84	@28319f48
@01a12f84	@dba38957
@01a12f84	@3f8a2b34
@01a12f84	@309b6943
@01a12f84	@6e50509d
@01a12f84	@b5a1f28a
@01a12f84	@c692cd43
@01a12f84	@910be27e
@01a12f84	@42106414
@01a12f84	@4c2a2f29
@01a12f84	@f597efe4
@01a12f84	@29556f77
@01a12f84	@01e73f98
@01a12f84	@db5322ff
@01a12f84	@42743e2d
@01a12f84	@1216ab8c
@01a12f84	@9d3b0537
@01a12f84	@12cff7ee
@01a12f84	@13a352ea
@01a12f84	@56b15d9c
@01a12f84	@7df4a672
@01a12f84	@37074fe6
@01a12f84	@fdffd45f
@01a12f84	@d14e9fb2
@01a12f84	@23256c63
@01a12f84	@f87b7550
@01a12f84	@fd12ca7d
@01a12f84	@9aa2e0a1
@01a12f84	@8a4a64dd
@01a12f84	@ef663742
@01a12f84	@2a8e2ad2
@01a12f84	@54c08b97
@01a12f84	@4cef93d4
@01a12f84	@2a66c38c
@01a12f84	@15e80ab3
@01a12f84	@a8e80c90
@01a12f84	@83e53232
@01a12f84	@d1339f08
@01a12f84	@0c1fdb0f
@01a12f84	@64be312b
@01a12f84	@fc3a9da7
@01a12f84	@e4ba6b6b
@01a12f84	@8b3344f8
@01a12f84	@c06a3faa
@01a12f84	@407e5361
@01a12f84	@3dc46103
@01a12f84	@5bbf25bd
@01a12f84	@8213f7e6
@01a12f84	@09a26c2f
@01a12f84	@6a93f997
@01e73f98	@01a12f84
@01e8930f	@e353713b
@01e8930f	@62979b5a
@02072748	@ca5f0988
@02072748	@e944a527
@02072748	@00c00228
@02cba0f7	@93dbb3ca
@02f768cb	@1b5eb212
@02f768cb	@4e1174d5
@02f768cb	name:橋そのものと
@02f768cb	@0113980d
@03085f12	@80eb3a2f
@03085f12	@6aef88f2
@03085f12	@a9f8e70c
@032027f3	@7a26410c
@032a21a2	@6a97af5f
@03afccb0	@ba0add25
@03afccb0	@0af47b26
@03bb22dc	@f591ee1b
@03bb22dc	@c4672173
@045efc31	@481b9121
@045efc31	@0729780b
@04a83556	@31f58d56
@04a83556	@6b012a6b
@05a98d75	@7ab91c70
@05a98d75	@7a880b42
@06049c88	@9729e1eb
@06049c88	@0b70bfd5
@06049c88	@a238d3a0
@062d0dfe	@6edf5721
@062d0dfe	@f5959b71
@062d0dfe	@f96f9d5f
@063a6318	@1a6687f9
@063a6318	@c32ed3a9
@06d216d2	@a6880d60
@06d216d2	@08957091
@06d216d2	@68a22776
@07204a51	@5f8066f8
@07204a51	@2ad42987
@07204a51	@bf25a6f3
@0729780b	@dbfee91c
@0729780b	@045efc31
@080db4e0	@684f328a
@080db4e0	@e33397d2
@0822db7c	@de33564e
@087477c4	@3632e0bd
@087477c4	@a6880d60
@088f05a4	@3a3056ef
@08957091	@fd31f5b1
@08957091	@a6880d60
@08957091	@06d216d2
@08e2df8c	@86bc22bc
@08e2df8c	@3da60518
@08e5e91b	@a6bdac4d
@08fe601e	@1b5eb212
@08fe601e	@c4896b60
@08fe601e	@6a97af5f
@08fe601e	@505ce9d7
@08fe601e	@e8f9480a
@08fe601e	@3ff7746c
@08fe601e	@975dd242
@08fe601e	@9214d91b
@090a9a4c	@e944a527
@090a9a4c	@e0f8107c
@091cdb9c	@7d59a185
@09414fc6	@7e2fe722
@09414fc6	@d71f38aa
@09414fc6	@3e46dee7
@09414fc6	@cbe17e60
@09414fc6	@9eac1075
@09414fc6	@48f6d51a
@09414fc6	@44087fb2
@099818ab	@2b3d6067
@099818ab	@6bd93718
@099818ab	@92c25b4a
@099818ab	@283ecdff
@09a26c2f	@01a12f84
@0a50a94a	@6c9cd34a
@0a50a94a	name:旧渡しの沈み蔵・舟入れ
@0a50a94a	@4d851c7e
@0a50a94a	@ac54df42
@0a50a94a	@d74e4d05
@0a50a94a	@cd1b0aac
@0a50a94a	@47435c90
@0af47b26	@ba0add25
@0af47b26	@03afccb0
@0af47b26	@5ccf53a9
@0b113bbf	@d82b8b32
@0b113bbf	@dbfee91c
@0b70bfd5	@caf3eeb7
@0b70bfd5	@9729e1eb
@0b70bfd5	@f00d2b33
@0b70bfd5	@c7790154
@0b70bfd5	@bd2399d1
@0b70bfd5	@38475ad7
@0b70bfd5	@06049c88
@0b70bfd5	@3358f842
@0c135fb6	@808b3f73
@0c135fb6	@3ff7746c
@0c51be8e	@45e58144
@0c51be8e	@fbf9eeee
@0d2b17c4	@3c9b0e4d
@0d9d75dd	@1d381282
@0d9d75dd	@e8f9480a
@0ddb9f55	@e0e48f14
@0ddb9f55	@51fa2c40
@0ddb9f55	@21029fe5
@0de0c6b4	@8f06e5de
@0e35d005	@7ab91c70
@0e35d005	@65d750ac
@0ee9161b	@a2dd1f1f
@0ee9161b	@75230b3a
@0ee9161b	@93dbb3ca
@0ee9161b	@53148e66
@0f0c8ec5	@74a833a0
@0f0c8ec5	@e26c04dc
@0f399f9b	@31f58d56
@0f399f9b	@6b012a6b
@0f399f9b	@822511ab
@0f8f3073	@b33cbea5
@0fc36bea	@7164a2b4
@0fc36bea	@5958846a
@10fae194	@2ae49a11
@10fae194	@1a6687f9
@10fae194	@fa260f6d
@10fae194	@c3a16b5d
@10fae194	@a1085377
@10fae194	@e33397d2
@10fae194	@56fc3f63
@10fae194	@e0d5b1a0
@1119664b	@d82b8b32
@1119664b	@dbfee91c
@116b4034	@7bbe0f10
@116f15bf	@7164a2b4
@120365d3	@4828acab
@120365d3	@163eb34e
@12a44b20	@70868d07
@12a44b20	@d59ee97f
@12a44b20	@5a6914eb
@12a81621	@7a26410c
@12a81621	@6c9cd34a
@12cff7ee	@01a12f84
@12d8ef4f	@79f7e7d4
@12d8ef4f	@dd321ebc
@12d8ef4f	@890e2dd2
@12d8ef4f	@fc40349a
@12d8ef4f	@9874124f
@1379924b	@9729e1eb
@1379924b	@75050dff
@1379924b	@e334fe31
@1379924b	@25baf1d8
@1379924b	@dda0a345
@1379924b	@30bf9640
@1379924b	@a974802c
@1379924b	@01a12f84
@1379924b	@77600261
@1379924b	@a38a108e
@1379924b	@f60eb193
@1379924b	@949dd279
@1379924b	@302b40bf
@1379924b	@8a53b6b8
@1379924b	@1a6687f9
@13a352ea	@01a12f84
@14732c50	@4e240f89
@14732c50	@55ec0e9e
@14e37fb7	@e8cf6419
@14e37fb7	@71143ddc
@14e37fb7	@6bd93718
@15cbef52	@97641d08
@15cbef52	@e33397d2
@1639762b	@01a12f84
@163eb34e	@120365d3
@163eb34e	@4828acab
@163eb34e	@ba150c73
@16d284a9	@4f719869
@16d284a9	@3256d035
@172dff3c	@01a12f84
@18219318	@dabae6da
@184b7823	@9729e1eb
@1860b3b6	@dc110d6e
@197ec1aa	@a238d3a0
@1a58ba89	@e6f3c05f
@1a65b220	@c6e32dd5
@1a65b220	@a0ab1d20
@1a6687f9	@6bd93718
@1a6687f9	@a1085377
@1a6687f9	@10fae194
@1a6687f9	@d71f38aa
@1a6687f9	@56b9b8f3
@1a6687f9	@d9b4200e
@1a6687f9	@c32ed3a9
@1a6687f9	@1379924b
@1a6687f9	@93dbb3ca
@1a6687f9	@ee7583e1
@1a6687f9	@8ae037eb
@1a6687f9	@def4ddd6
@1a844db3	@263b8802
@1a844db3	@bfe23444
@1ac46f35	@01a12f84
@1b04e561	@56a2b9e9
@1b04e561	@20db853b
@1b04e561	@e7fc6bc2
@1b5eb212	@4e1174d5
@1b5eb212	@c4896b60
@1b5eb212	@08fe601e
@1b5eb212	@02f768cb
@1bf3ba63	@e26c04dc
@1c694aeb	@7730914c
@1c694aeb	@eae66a4a
@1d381282	@0d9d75dd
@1daf1029	@af114532
@1daf1029	@9729e1eb
@1daf1029	@9649a3e9
@1daf1029	@61aafdc4
@1daf1029	@9f3e042d
@1deaacea	@d58f4805
@1deaacea	@f6e908b2
@1e0d43c5	@202b7add
@1e0d43c5	@7a880b42
@1e0d43c5	@7ab91c70
@1e42129a	@975dd242
@1e42129a	@df147d87
@1e8156cb	@820a04fe
@1f144238	@b33cbea5
@1fffe8f8	@78cf9528
@1fffe8f8	@dbfee91c
@1fffe8f8	@dce957f4
@2022232d	@9a38b96d
@2022232d	@f50fafaf
@202b7add	@97c1d094
@202b7add	@7ab91c70
@202b7add	@1e0d43c5
@20db853b	@1b04e561
@20db853b	@56a2b9e9
@20e7a9b3	@4719735b
@20e7a9b3	@c6ed7798
@20e7a9b3	@6704a4d3
@20e7a9b3	@761e67d6
@21029fe5	@0ddb9f55
@21029fe5	@e0e48f14
@21029fe5	@51fa2c40
@21029fe5	@7087f42a
@21029fe5	@93dbb3ca
@212c6e5d	@a7e5e87d
@212c6e5d	@9e7a9b28
@212c6e5d	@dffa9745
@212c6e5d	@def4ddd6
@212c6e5d	@dc6fe8c0
@225a655a	@732b6dab
@2289f2f0	@f6e908b2
@22969b81	@ab5dc2d6
@23256c63	@01a12f84
@234c510c	@75b5b3fd
@234c510c	@e24c2942
@234c510c	@b327e3c1
@24997146	@3f8437e2
@24997146	@a6880d60
@24997146	@367bde8d
@25baf1d8	@1379924b
@25baf1d8	@75050dff
@25e3a2ad	@fcaf2168
@25e3a2ad	@c43de19a
@25e3a2ad	@e353713b
@263b8802	@bfe23444
@263b8802	@86dcc284
@263b8802	@1a844db3
@26c02009	@7213a36c
@271b8e9d	@51fddfae
@271b8e9d	@c381ee0e
@271b8e9d	@6b8f6ef1
@271b8e9d	@949dd279
@271b8e9d	@80d44328
@271b8e9d	@54674884
@271b8e9d	@55d640ab
@272cd696	@31f58d56
@273c9592	@92c25b4a
@273c9592	@7ffeb7af
@27563806	@58bca192
@27563806	@fe22d439
@27563806	@96fb8d65
@27a73444	@68517cc9
@27a73444	@e47925b6
@27a73444	@e5723ce1
@281d36a7	@8ae037eb
@283ecdff	@099818ab
@283ecdff	@8dd5b986
@284965a4	@01a12f84
@28eeb0ce	@481b9121
@29769570	@8d7f1f55
@29769570	@4828acab
@2978bdcf	@a6bdac4d
@2a8e2ad2	@01a12f84
@2ad42987	@f79727df
@2ad42987	@d58f4805
@2ad42987	@82b26142
@2ad42987	@07204a51
@2b3d6067	@099818ab
@2b3d6067	@6bd93718
@2b3d6067	@6704a4d3
@2b7229fd	@96639562
@2b7229fd	@5ee7fafc
@2b7229fd	@c3a16b5d
@2b7c0cb8	@c7790154
@2b7c0cb8	@9729e1eb
@2b90151e	@3d0340a8
@2b90151e	@004055c5
@2b90151e	@e659dae5
@2b90151e	@d58f4805
@2b90151e	@820a04fe
@2c2af060	@57faf04f
@2c2af060	@df147d87
@2c51cb8b	@dd25bda6
@2ca349d4	@80627f6c
@2ca349d4	@fffc41b8
@2db74d30	@6b1eb0d1
@2db74d30	@d58f4805
@2db74d30	@a644a64b
@2e498507	@7ab91c70
@2e869223	@9e9ba277
@2e9f5a13	@fb0c2fec
@2e9f5a13	@af114532
@2e9f5a13	@3022532a
@2ef1b423	@7bbe0f10
@3022532a	@2e9f5a13
@30bf9640	@8b369f07
@30bf9640	@9729e1eb
@30bf9640	@1379924b
@3149d78d	@3d0340a8
@3149d78d	@abdc0d37
@3178e06b	@7a6a4fde
@3178e06b	@4e240f89
@31b4a3a3	@6c9cd34a
@31f58d56	@e00f050b
@31f58d56	@6b012a6b
@31f58d56	@04a83556
@31f58d56	@88c30f18
@31f58d56	@0f399f9b
@31f58d56	@7866578a
@31f58d56	@63c9571d
@31f58d56	@822511ab
@31f58d56	@272cd696
@3256d035	@16d284a9
@3256d035	@4f719869
@3358f842	@f00d2b33
@3358f842	@0b70bfd5
@3399964c	@b678a613
@3399964c	@732b6dab
@3399964c	@d9b4200e
@3399964c	@5d223a59
@3399964c	@d24d3448
@33d8740e	@5c88b254
@33d8740e	@78de0374
@33d8740e	@4828acab
@34c35ca1	@481b9121
@34c35ca1	@d9517bfb
@34c35ca1	@89fa79aa
@35686cb7	@a4a73767
@35686cb7	@01a12f84
@3632e0bd	@087477c4
@3632e0bd	@a6880d60
@3632e0bd	@3f8437e2
@367bde8d	@f6101403
@367bde8d	@24997146
@367bde8d	@a6880d60
@3682fdd4	@f3646443
@3682fdd4	@3f7ee0c8
@37074fe6	@01a12f84
@380590d2	@4d08f142
@38475ad7	@9729e1eb
@38475ad7	@0b70bfd5
@38c9c353	@ba0add25
@38c9c353	@b78feed3
@38f83ac5	@7ab8b65a
@38f83ac5	@b6b71b33
@38f8fcb2	@c7db8406
@38f8fcb2	@db912d73
@39d12937	@dd2c2b91
@39d12937	@8d7f1f55
@3a3056ef	@80470702
@3a3056ef	@b6a5f6b6
@3a3056ef	@088f05a4
@3ae5fda2	@4514db3e
@3ae5fda2	@f04c165e
@3ae5fda2	@481b9121
@3ae5fda2	@d5f4be62
@3ae5fda2	@76cdf84a
@3b3ed184	@c654794c
@3c7155de	@97955f37
@3c7155de	@8c306b5f
@3c965553	@68b2ac9b
@3c965553	@e8e20d56
@3c965553	@65d750ac
@3c965553	@93f0d2b5
@3c965553	@88c81f79
@3c965553	@7a26410c
@3c9b0e4d	@4d00fe3a
@3c9b0e4d	@e0d5b1a0
@3c9b0e4d	@0d2b17c4
@3c9b0e4d	@a3062612
@3cc8633c	@0081820d
@3cc8633c	@492bb08d
@3d0340a8	@3149d78d
@3d0340a8	@2b90151e
@3da60518	@79f7e7d4
@3da60518	@417e6509
@3da60518	@19b2ffc2
@3da60518	@fbf9eeee
@3da60518	@08e2df8c
@3dc46103	@01a12f84
@3e243b87	@8ebfaad0
@3f7ee0c8	@c3091423
@3f7ee0c8	@3682fdd4
@3f8437e2	@a6880d60
@3f8437e2	@24997146
@3f8437e2	@3632e0bd
@3fee9d74	@b33cbea5
@3ff7746c	@fbdd5f2c
@3ff7746c	@63a956a8
@3ff7746c	@08fe601e
@3ff7746c	@f21d36da
@3ff7746c	@bd9292e1
@3ff7746c	@d58f4805
@3ff7746c	@6a97af5f
@3ff7746c	@726fc333
@3ff7746c	@0c135fb6
@40a77ecb	@ee7583e1
@40e14241	@44352a4f
@40e14241	@ebc3c57f
@417e6509	@83316320
@417e6509	@3da60518
@417e6509	@ea524ace
@41ad81be	@9729e1eb
@42106414	@01a12f84
@4244d9f6	@6b34b026
@4244d9f6	@dee68817
@4244d9f6	@7ab91c70
@42743e2d	@01a12f84
@42d4f8d7	@e24c2942
@433b9989	@01a12f84
@433e9bbe	@acaf4c78
@44119a95	@dbfee91c
@44119a95	@d864d95a
@44352a4f	@af114532
@44352a4f	@40e14241
@4514db3e	@80470702
@4514db3e	@f04c165e
@4514db3e	@b8ba98a1
@4514db3e	@3ae5fda2
@4514db3e	@bcfd2080
@45b25caa	@7bbe0f10
@45b25caa	@4edab7f2
@45e58144	@0c51be8e
@4719735b	@740593cb
@4719735b	@20e7a9b3
@47435c90	@0a50a94a
@481b9121	@823bddfc
@481b9121	@c32ed3a9
@481b9121	@c5683e34
@481b9121	@d9517bfb
@481b9121	@0195bc93
@481b9121	@89fa79aa
@481b9121	@3ae5fda2
@481b9121	@76cdf84a
@481b9121	@f35b0dd4
@481b9121	@34c35ca1
@481b9121	@28eeb0ce
@481b9121	@045efc31
@4828acab	@e8e20d56
@4828acab	@5c88b254
@4828acab	@120365d3
@4828acab	@163eb34e
@4828acab	@29769570
@4828acab	@bfe23444
@4828acab	@ba150c73
@4828acab	@6aef88f2
@4828acab	@78de0374
@4828acab	@68a22776
@4828acab	@33d8740e
@4828acab	@90a616af
@484c28ff	@a777f8c0
@48e9fd58	@80627f6c
@48e9fd58	@552492a2
@48e9fd58	@aa5b59fc
@492bb08d	@3cc8633c
@492bb08d	@7ab8b65a
@492bb08d	@7087f42a
@4a7cda4c	@c654794c
@4c0cde34	@6250e634
@4c2a2f29	@01a12f84
@4ca737ec	@56b9b8f3
@4ca737ec	@9e9ba277
@4cafe848	@55a5a15a
@4cafe848	@f42af557
@4cef93d4	@01a12f84
@4d00fe3a	@3c9b0e4d
@4d00fe3a	@e0d5b1a0
@4d00fe3a	@a3062612
@4d08f142	@380590d2
@4d08f142	@93f0d2b5
@4d851c7e	@0a50a94a
@4defaca8	@505ce9d7
@4defaca8	@d6a163b6
@4e1174d5	@02f768cb
@4e1174d5	@797d8128
@4e1174d5	@f6bc8965
@4e1174d5	@1b5eb212
@4e1a3919	@e8122f4a
@4e240f89	@3178e06b
@4e240f89	@14732c50
@4edab7f2	@45b25caa
@4eeab5da	@e662071d
@4eeab5da	@56b9b8f3
@4f719869	@16d284a9
@4f719869	@6aef88f2
@4f719869	@3256d035
@4f878225	@9729e1eb
@505ce9d7	@08fe601e
@505ce9d7	@4defaca8
@51fa2c40	@7087f42a
@51fa2c40	@21029fe5
@51fa2c40	@0ddb9f55
@51fddfae	@271b8e9d
@51fddfae	@949dd279
@5268109d	@61c76046
@5268109d	@56a2b9e9
@5268109d	@f25870b6
@53f0accb	@f0a76d53
@53f0accb	@accb0aac
@53fe7ad1	@c654794c
@5423eafb	@6341cad1
@5423eafb	@a102c997
@5423eafb	@7260a10d
@5423eafb	@83d23585
@5423eafb	@d71f38aa
@5423eafb	@a86daafc
@5423eafb	@16059f36
@5423eafb	@1ca7851b
@5423eafb	@5e838ae7
@5423eafb	@feab5aa6
@5423eafb	@a160d74b
@5423eafb	@1cc2a7b9
@5423eafb	@6158c639
@5423eafb	@11ad3272
@5423eafb	@e74689be
@5423eafb	@2d8fdfab
@542e62d4	@69c065c5
@54674884	@271b8e9d
@54a7d232	@dd2c2b91
@54a7d232	@742c6c04
@552492a2	@48e9fd58
@55666762	@797d8128
@55a5a15a	@4cafe848
@55d640ab	@271b8e9d
@55ebd540	@f6ab444f
@55ebd540	@770d598e
@55ec0e9e	@96fb8d65
@55ec0e9e	@14732c50
@55ec0e9e	@d42182f6
@568d544a	@6bd93718
@56a2b9e9	@e63e4e65
@56a2b9e9	@bfe23444
@56a2b9e9	@8adad9d0
@56a2b9e9	@e7fc6bc2
@56a2b9e9	@a6880d60
@56a2b9e9	@5268109d
@56a2b9e9	@f25870b6
@56a2b9e9	@61c76046
@56a2b9e9	@20db853b
@56a2b9e9	@7e70675b
@56a2b9e9	@1b04e561
@56a2b9e9	@edc1bd79
@56b9b8f3	@c722c988
@56b9b8f3	@d02441c0
@56b9b8f3	@acaf4c78
@56b9b8f3	@4eeab5da
@56b9b8f3	@987f35b5
@56b9b8f3	@4ca737ec
@56b9b8f3	@1a6687f9
@56b9b8f3	@d3867f47
@56b9b8f3	@e662071d
@56c9289f	@79313572
@56c9289f	@e3fe36e2
@56c9289f	@951051c4
@56fc3f63	@88bd804d
@56fc3f63	@10fae194
@57541f8e	@a8ae3f65
@57faf04f	@2c2af060
@57faf04f	@e6f3c05f
@58bca192	@27563806
@58bca192	@fcaf2168
@58cf571e	@987f35b5
@5937f809	@9729e1eb
@5958846a	@0fc36bea
@5958846a	@7164a2b4
@597fc654	@e26c04dc
@5a6914eb	@12a44b20
@5a6914eb	@a95181c8
@5a6914eb	@aa5b59fc
@5a6914eb	@f7d88f8c
@5bb02421	@79f7e7d4
@5bba3f63	@80627f6c
@5c7e6f21	@e0eea32d
@5c7e6f21	@987f35b5
@5c88b254	@33d8740e
@5c88b254	@4828acab
@5c88b254	@68a22776
@5ccf53a9	@5d21f241
@5ccf53a9	@0af47b26
@5ccf53a9	@b78feed3
@5ccf53a9	@f527ee14
@5ccf53a9	@ba0add25
@5d21f241	@5ccf53a9
@5d21f241	@ba0add25
@5d223a59	@3399964c
@5e794ab9	@96fb8d65
@5e794ab9	@b5a39abd
@5e794ab9	@b09bb57b
@5ee7fafc	@c3a16b5d
@5ee7fafc	@2b7229fd
@5ef66836	@dbfee91c
@5f31e9af	@ea935bad
@5f31e9af	@01a12f84
@5f8066f8	@07204a51
@5f8066f8	@bf25a6f3
@60a8adbf	@1a6687f9
@60a8adbf	@75f79b88
@60a8adbf	@9daf885d
@60e6f382	@e33397d2
@61aafdc4	@1daf1029
@61c76046	@e7fc6bc2
@61c76046	@5268109d
@61c76046	@56a2b9e9
@6218e111	@e33397d2
@6250e634	@4c0cde34
@6250e634	@da8d2487
@62979b5a	@6b34b026
@62979b5a	@01e8930f
@62fc573b	@7a26410c
@637ebf38	@7a26410c
@637ebf38	@a07b3eda
@63c9571d	@31f58d56
@63e2c332	@7a26410c
@64464ce9	@e33397d2
@65d750ac	@0e35d005
@65d750ac	@3c965553
@6704a4d3	@2b3d6067
@6704a4d3	@20e7a9b3
@684f328a	@080db4e0
@68517cc9	@e47925b6
@68517cc9	@27a73444
@68517cc9	@de33564e
@68893c67	@a238d3a0
@68893c67	@a2e0f012
@68a22776	@5c88b254
@68a22776	@4828acab
@68a22776	@06d216d2
@68b2ac9b	@93f0d2b5
@68b2ac9b	@cdfc5092
@68b2ac9b	@3c965553
@68b2ac9b	@d15efa35
@69c065c5	@542e62d4
@69c065c5	@856cf28f
@6a93f997	@01a12f84
@6a97af5f	@3ff7746c
@6a97af5f	@032a21a2
@6a97af5f	@08fe601e
@6a97af5f	@81abf8cc
@6a97af5f	@7b71c9d2
@6a97af5f	@6e936f1d
@6aef88f2	@4f719869
@6aef88f2	@03085f12
@6aef88f2	@4828acab
@6b012a6b	@0f399f9b
@6b012a6b	@31f58d56
@6b012a6b	@88c30f18
@6b012a6b	@04a83556
@6b1eb0d1	@2db74d30
@6b1eb0d1	@a6bc83be
@6b1eb0d1	@c1edd3e7
@6b34b026	@7ab91c70
@6b34b026	@4244d9f6
@6b34b026	@62979b5a
@6b5dadb7	@01a12f84
@6b5dadb7	@463b4b3c
@6b636974	@e944a527
@6b8f6ef1	@271b8e9d
@6bac455d	@c4896b60
@6bac455d	@eae66a4a
@6bd93718	@71143ddc
@6bd93718	@6ef2fd11
@6bd93718	@7a26410c
@6bd93718	@92c25b4a
@6bd93718	@2b3d6067
@6bd93718	@9e5cc2fd
@6bd93718	@1a6687f9
@6bd93718	@6cfbd20e
@6bd93718	@afdef8c8
@6bd93718	@e7d43747
@6bd93718	@14e37fb7
@6bd93718	@c3091423
@6bd93718	@099818ab
@6bd93718	@568d544a
@6c9cd34a	@7a26410c
@6c9cd34a	@0a50a94a
@6c9cd34a	@12a81621
@6c9cd34a	@31b4a3a3
@6c9cd34a	@be43d931
@6ca9831b	@91af5d74
@6cfbd20e	@6bd93718
@6dd2dfc5	@e8cf6419
@6e02e3c8	@b5a39abd
@6e02e3c8	@b170d2e6
@6e6d8878	@9729e1eb
@6e936f1d	@6a97af5f
@6edf5721	@062d0dfe
@6edf5721	@fffc41b8
@6ef2fd11	@6bd93718
@6f61bf63	@8455f0c8
@70218758	@a238d3a0
@70868d07	@a545e575
@70868d07	@9e938cbd
@70868d07	@12a44b20
@70868d07	@d59ee97f
@7087f42a	@21029fe5
@7087f42a	name:灯台守の炉
@71143ddc	@686ccb68
@71143ddc	@47607d86
@71143ddc	@925971c4
@71143ddc	@af5f7c61
@71143ddc	@a440031d
@71143ddc	@179a4aac
@71143ddc	@6bd93718
@71143ddc	@34e37e4f
@71143ddc	@14e37fb7
@71143ddc	@d8d352c7
@7164a2b4	@0fc36bea
@7164a2b4	@116f15bf
@7164a2b4	@5958846a
@7164a2b4	@bfe23444
@7213a36c	@26c02009
@7213a36c	@d28a5964
@7213a36c	@e7d43747
@7213a36c	@ceb40082
@726fc333	@c7e98e9a
@726fc333	@def4ddd6
@726fc333	@3ff7746c
@726fc333	@9ffee063
@726fc333	@753478e6
@726fc333	@ddcd75b5
@72af013f	@f50fafaf
@72af013f	@accb0aac
@72af013f	@e89f2933
@72fa30aa	@e26c04dc
@732b6dab	@daf93429
@732b6dab	@80a1b4ac
@732b6dab	@d9b4200e
@732b6dab	@c4e81498
@732b6dab	@3399964c
@732b6dab	@c64d7abf
@732b6dab	@225a655a
@740593cb	@9cc136a7
@740593cb	@4719735b
@742c6c04	@b03ee07f
@742c6c04	@54a7d232
@74a833a0	@0f0c8ec5
@75050dff	@e1e8c632
@75050dff	@88afe7f5
@75050dff	@8d5e7be4
@75050dff	@1379924b
@75050dff	@25baf1d8
@75230b3a	@0ee9161b
@75a867b3	@ff41a161
@75a867b3	@80627f6c
@75b5b3fd	@234c510c
@75b5b3fd	@a0ab1d20
@75d64257	@accb0aac
@75f79b88	@60a8adbf
@761e67d6	@c6ed7798
@761e67d6	@20e7a9b3
@76c4d0a5	@acaf4c78
@76cdf84a	@3ae5fda2
@76cdf84a	@481b9121
@770d598e	@55ebd540
@770d598e	@b09bb57b
@7730914c	@f382f80c
@7730914c	@b872fbf5
@7730914c	@1c694aeb
@77600261	name:南街道
@77934769	@987f35b5
@78156318	@c4672173
@7866578a	@31f58d56
@7866578a	@88c30f18
@78de0374	@33d8740e
@78de0374	@4828acab
@78de0374	@ba150c73
@79313572	@56c9289f
@79313572	@8c306b5f
@797d8128	@4e1174d5
@797d8128	@55666762
@79f7e7d4	@12d8ef4f
@79f7e7d4	@aa5b59fc
@79f7e7d4	@9874124f
@79f7e7d4	@5bb02421
@79f7e7d4	@3da60518
@79f7e7d4	@efbf3f81
@7a1bbe35	@96fb8d65
@7a1bbe35	@950a0aac
@7a1bbe35	@f6ab444f
@7a26410c	@12a81621
@7a26410c	@aa2f0f9c
@7a26410c	@637ebf38
@7a26410c	@6bd93718
@7a26410c	@62fc573b
@7a26410c	@63e2c332
@7a26410c	@e24c2942
@7a26410c	@6c9cd34a
@7a26410c	@88c81f79
@7a26410c	@122bed69
@7a26410c	@27974297
@7a26410c	@88bfd522
@7a26410c	@400e976b
@7a26410c	@9e5cc2fd
@7a26410c	@767bf7ee
@7a26410c	@fd5683dc
@7a26410c	@3c965553
@7a26410c	@032027f3
@7a26410c	@0d71e162
@7a26410c	@8ebfaad0
@7a26410c	@caf3eeb7
@7a26410c	@92c25b4a
@7a26410c	@e5347295
@7a26410c	@6ea3b430
@7a26410c	@dbfee91c
@7a26410c	@6d85604b
@7a26410c	@c88d99d0
@7a5e1eb2	name:西街道
@7a5e1eb2	@a5f1e101
@7a6a4fde	@96fb8d65
@7a6a4fde	@3178e06b
@7a6a4fde	@b170d2e6
@7a880b42	@7ab91c70
@7a880b42	@1e0d43c5
@7a880b42	@05a98d75
@7ab8b65a	@38f83ac5
@7ab8b65a	@b6b71b33
@7ab8b65a	@00c00228
@7ab8b65a	@492bb08d
@7ab91c70	@97c1d094
@7ab91c70	@05a98d75
@7ab91c70	@1e0d43c5
@7ab91c70	@2e498507
@7ab91c70	@7a880b42
@7ab91c70	@4244d9f6
@7ab91c70	@0e35d005
@7ab91c70	@dee68817
@7ab91c70	@202b7add
@7ab91c70	@96fb8d65
@7ab91c70	@6b34b026
@7bbe0f10	@911f3dd7
@7bbe0f10	@45b25caa
@7bbe0f10	@a1085377
@7bbe0f10	@ad3804b4
@7bbe0f10	@2ef1b423
@7bbe0f10	@116b4034
@7bfe7ebe	@925cdd70
@7c984752	@8f06e5de
@7c984752	@93f0d2b5
@7d59a185	@091cdb9c
@7d59a185	@fc40349a
@7e19bf9f	@820a04fe
@7e603205	@91afd8af
@7e603205	@ba75b821
@7e70675b	@f25870b6
@7e70675b	@e63e4e65
@7e70675b	@56a2b9e9
@7f851277	@d58f4805
@7ffeb7af	@a4f654f2
@7ffeb7af	@92c25b4a
@7ffeb7af	@273c9592
@80470702	@bcfd2080
@80470702	@4514db3e
@80470702	@3a3056ef
@80627f6c	@2ca349d4
@80627f6c	@48e9fd58
@80627f6c	@75a867b3
@80627f6c	@5bba3f63
@80627f6c	@da8d2487
@808b3f73	@fed96d68
@808b3f73	@0c135fb6
@80a1b4ac	@732b6dab
@80a1b4ac	@d11dac2a
@80d44328	@271b8e9d
@80eb3a2f	@a9f8e70c
@80eb3a2f	@03085f12
@81174ad8	@cf6dfdc5
@81174ad8	@9ed0c41b
@81abf8cc	@be900228
@81abf8cc	@32299624
@81abf8cc	@6a97af5f
@81abf8cc	@7eccb79e
@820a04fe	@2b90151e
@820a04fe	@7e19bf9f
@820a04fe	@1e8156cb
@822511ab	@0f399f9b
@822511ab	@31f58d56
@823bddfc	@bdef2667
@823bddfc	@481b9121
@82b26142	@2ad42987
@82d1974c	@9729e1eb
@83316320	@417e6509
@841eff94	@90a616af
@841eff94	@b327e3c1
@843ad3d8	@e13e0aeb
@8455f0c8	@dbfee91c
@8455f0c8	@6f61bf63
@856cf28f	@949dd279
@856cf28f	@69c065c5
@86bc22bc	@08e2df8c
@86dcc284	@263b8802
@86dcc284	@8ee87470
@86dcc284	@bfe23444
@87803aa7	@92c25b4a
@87803aa7	@a4f654f2
@88afe7f5	@75050dff
@88bd804d	@56fc3f63
@88bfd522	@7a26410c
@88bfd522	@4bdcba4f
@88c30f18	@7866578a
@88c30f18	@6b012a6b
@88c30f18	@31f58d56
@890e2dd2	@12d8ef4f
@89fa79aa	@f24f5d66
@89fa79aa	@481b9121
@89fa79aa	@34c35ca1
@8a4a64dd	@01a12f84
@8a678d81	@c654794c
@8a6ae0b9	@9729e1eb
@8a99489d	@d315ed04
@8a99489d	@e8e20d56
@8adad9d0	@edc1bd79
@8adad9d0	@56a2b9e9
@8adad9d0	@a6880d60
@8ae037eb	@df4e7e29
@8ae037eb	@1a6687f9
@8ae037eb	@d9b4200e
@8ae037eb	@281d36a7
@8b369f07	@30bf9640
@8c306b5f	@79313572
@8c306b5f	@3c7155de
@8c7ea698	@d42182f6
@8c7ea698	@acaf4c78
@8d5e7be4	@75050dff
@8d7f1f55	@29769570
@8d7f1f55	@39d12937
@8dd2633f	@c46f2dac
@8dd2633f	@bfe23444
@8dd5b986	@283ecdff
@8e5a743b	@bf25a6f3
@8e5a743b	@b082edaa
@8ebfaad0	@3e243b87
@8ebfaad0	@7a26410c
@8ee87470	@bfe23444
@8ee87470	@86dcc284
@8f06e5de	@7c984752
@8f06e5de	@0de0c6b4
@8fb8b253	@01a12f84
@90a616af	@4828acab
@90a616af	@841eff94
@910be27e	@01a12f84
@91af5d74	@c88d99d0
@91af5d74	@6ca9831b
@91afd8af	@7e603205
@91afd8af	@fed96d68
@91afd8af	@ba75b821
@9214d91b	@08fe601e
@925cdd70	@7bfe7ebe
@925cdd70	@c3a16b5d
@925cdd70	@d5e976a5
@92c25b4a	@87803aa7
@92c25b4a	@7ffeb7af
@92c25b4a	@a4f654f2
@92c25b4a	@6bd93718
@92c25b4a	@273c9592
@92c25b4a	@099818ab
@92c25b4a	@7a26410c
@93dbb3ca	@7a5e1eb2
@93dbb3ca	@02cba0f7
@93dbb3ca	@0ee9161b
@93dbb3ca	@1a6687f9
@93dbb3ca	@be7909bd
@93dbb3ca	@e00f050b
@93dbb3ca	@21029fe5
@93f0d2b5	@7c984752
@93f0d2b5	@4d08f142
@93f0d2b5	@68b2ac9b
@93f0d2b5	@3c965553
@949dd279	@51fddfae
@949dd279	@cd47aaf1
@949dd279	@271b8e9d
@949dd279	@856cf28f
@949dd279	@cfee6008
@949dd279	@1379924b
@94ee287a	@af114532
@950a0aac	@fe22d439
@950a0aac	@7a1bbe35
@951051c4	@56c9289f
@9552d110	@01a12f84
@9649a3e9	@1daf1029
@96639562	@c3a16b5d
@96639562	@2b7229fd
@96fb8d65	@e8e20d56
@96fb8d65	@b09bb57b
@96fb8d65	@7a1bbe35
@96fb8d65	@27563806
@96fb8d65	@fe22d439
@96fb8d65	@7a6a4fde
@96fb8d65	@55ec0e9e
@96fb8d65	@5e794ab9
@96fb8d65	@7ab91c70
@9729e1eb	@dbfee91c
@9729e1eb	@b65ae13f
@9729e1eb	@fc83ca01
@9729e1eb	@41ad81be
@9729e1eb	@1daf1029
@9729e1eb	@6e6d8878
@9729e1eb	@a238d3a0
@9729e1eb	@184b7823
@9729e1eb	@0b70bfd5
@9729e1eb	@af114532
@9729e1eb	@06049c88
@9729e1eb	@5937f809
@9729e1eb	@38475ad7
@9729e1eb	@c7790154
@9729e1eb	@f145b5a8
@9729e1eb	@82d1974c
@9729e1eb	@2b7c0cb8
@9729e1eb	@4f878225
@9729e1eb	@d4e71129
@9729e1eb	@30bf9640
@9729e1eb	@f448db4d
@9729e1eb	@f00d2b33
@9729e1eb	@d270b66d
@9729e1eb	@d78b68c6
@9729e1eb	@8a6ae0b9
@9729e1eb	@bd2399d1
@9729e1eb	@1379924b
@975dd242	@1e42129a
@975dd242	@08fe601e
@97641d08	@15cbef52
@97955f37	@9cc136a7
@97955f37	@3c7155de
@97955f37	@fbb7b424
@97c1d094	@202b7add
@97c1d094	@7ab91c70
@9831280b	@df4e7e29
@9874124f	@a13a7a91
@9874124f	@f5b203f3
@9874124f	@dd321ebc
@9874124f	@12d8ef4f
@9874124f	@b6f72520
@9874124f	@a1085377
@9874124f	@f45a7eb0
@9874124f	@79f7e7d4
@987f35b5	@5c7e6f21
@987f35b5	@58cf571e
@987f35b5	@56b9b8f3
@987f35b5	@77934769
@9909cfc7	@e0f8107c
@9a38b96d	@2022232d
@9b95e619	@e33397d2
@9c965161	@b6b71b33
@9cc136a7	@97955f37
@9cc136a7	@740593cb
@9cc136a7	@a1085377
@9daf885d	@60a8adbf
@9e5cc2fd	@6bd93718
@9e5cc2fd	@7a26410c
@9e7a9b28	@fb5b1f73
@9e7a9b28	@bc1a4389
@9e7a9b28	@aed120df
@9e7a9b28	@212c6e5d
@9e7a9b28	@b66cb8be
@9e7a9b28	@c0468445
@9e938cbd	@70868d07
@9e9ba277	@b47b9712
@9e9ba277	@2e869223
@9e9ba277	@4ca737ec
@9e9ba277	@d71f38aa
@9e9ba277	@abf802e2
@9e9ba277	@d12546a8
@9e9ba277	@37749699
@9eac1075	@44087fb2
@9eac1075	@09414fc6
@9ed0c41b	@81174ad8
@9ed0c41b	@a8e80c90
@9f3e042d	@1daf1029
@a07b3eda	@637ebf38
@a0ab1d20	@75b5b3fd
@a0ab1d20	@1a65b220
@a1085377	@9874124f
@a1085377	@9cc136a7
@a1085377	@bdaafda4
@a1085377	@bb59c458
@a1085377	@10fae194
@a1085377	@b6f72520
@a1085377	@7bbe0f10
@a1085377	@1a6687f9
@a15a2a5d	@b845727f
@a199dfc4	@e0d5b1a0
@a238d3a0	@a2e0f012
@a238d3a0	@9729e1eb
@a238d3a0	@06049c88
@a238d3a0	@70218758
@a238d3a0	@197ec1aa
@a238d3a0	@68893c67
@a23f2a0e	@01a12f84
@a2e0f012	@68893c67
@a2e0f012	@a238d3a0
@a38a108e	@302b40bf
@a38a108e	@3216a793
@a38a108e	@cbcb0542
@a38a108e	@408e9f82
@a38a108e	@dfb8fb50
@a38a108e	@e1bfb4e3
@a38a108e	@1379924b
@a45b07a2	@de0aa1da
@a45b07a2	@dd25bda6
@a4a73767	@35686cb7
@a4a73767	@ecd19b23
@a4f654f2	@7ffeb7af
@a4f654f2	@92c25b4a
@a4f654f2	@87803aa7
@a545e575	@f0a76d53
@a545e575	@70868d07
@a5f1e101	@ad355804
@a5f1e101	@f7046c90
@a5f1e101	@43cf60cc
@a5f1e101	@7a5e1eb2
@a6326697	@cf6dfdc5
@a644a64b	@2db74d30
@a6880d60	@56a2b9e9
@a6880d60	@f6101403
@a6880d60	@bfe23444
@a6880d60	@24997146
@a6880d60	@087477c4
@a6880d60	@06d216d2
@a6880d60	@3632e0bd
@a6880d60	@08957091
@a6880d60	@8adad9d0
@a6880d60	@3f8437e2
@a6880d60	@fd31f5b1
@a6880d60	@367bde8d
@a6bc83be	@6b1eb0d1
@a6bc83be	@c1edd3e7
@a6bdac4d	@2978bdcf
@a6bdac4d	@08e5e91b
@a6bdac4d	@c3a16b5d
@a6bdac4d	@aa68999d
@a7110af5	@b8315aa8
@a777f8c0	@f96f9d5f
@a777f8c0	@484c28ff
@a7e5e87d	@212c6e5d
@a8ae3f65	@57541f8e
@a8ae3f65	@e0e48f14
@a8e80c90	@9ed0c41b
@a8e80c90	@01a12f84
@a95181c8	@5a6914eb
@a9a84b6b	@e2f02b38
@a9a84b6b	@f6e908b2
@a9f8e70c	@80eb3a2f
@a9f8e70c	@03085f12
@aa5b59fc	@48e9fd58
@aa5b59fc	@dc110d6e
@aa5b59fc	@5a6914eb
@aa5b59fc	@fa34ce10
@aa5b59fc	@79f7e7d4
@aa68999d	@a6bdac4d
@ab5dc2d6	@22969b81
@ab5dc2d6	@b9aa7dbe
@ab68d3b4	@fd6e6d88
@abdc0d37	@3149d78d
@ac54df42	@0a50a94a
@acaf4c78	@76c4d0a5
@acaf4c78	@56b9b8f3
@acaf4c78	@01473ab6
@acaf4c78	@8c7ea698
@acaf4c78	@433e9bbe
@accb0aac	@53f0accb
@accb0aac	@75d64257
@accb0aac	@72af013f
@ad3804b4	@7bbe0f10
@aed120df	@9e7a9b28
@aed120df	@c3a16b5d
@aeea2f55	@01a12f84
@af114532	@9729e1eb
@af114532	@44352a4f
@af114532	@1daf1029
@af114532	@94ee287a
@af114532	@2e9f5a13
@afdef8c8	@6bd93718
@b03ee07f	@742c6c04
@b03ee07f	@e6fd1097
@b082edaa	@8e5a743b
@b082edaa	@004055c5
@b082edaa	@bf25a6f3
@b09bb57b	@770d598e
@b09bb57b	@96fb8d65
@b09bb57b	@5e794ab9
@b170d2e6	@7a6a4fde
@b170d2e6	@6e02e3c8
@b327e3c1	@841eff94
@b327e3c1	@234c510c
@b33cbea5	@3fee9d74
@b33cbea5	@1f144238
@b33cbea5	@cfee6008
@b33cbea5	@0f8f3073
@b47b9712	@d12546a8
@b47b9712	@9e9ba277
@b49da224	@01a12f84
@b536ec44	@c32ed3a9
@b536ec44	@c5683e34
@b5a39abd	@6e02e3c8
@b5a39abd	@5e794ab9
@b65ae13f	@f145b5a8
@b65ae13f	@9729e1eb
@b66cb8be	@9e7a9b28
@b66cb8be	@e26c04dc
@b6a5f6b6	@3a3056ef
@b6a5f6b6	@f591ee1b
@b6b71b33	@7ab8b65a
@b6b71b33	@38f83ac5
@b6b71b33	@9c965161
@b6b71b33	@fe9eeee2
@b78feed3	@ba0add25
@b78feed3	@38c9c353
@b78feed3	@5ccf53a9
@b8315aa8	name:旧渡しの沈み蔵・舟入れ
@b8315aa8	@a7110af5
@b845727f	@dbfee91c
@b845727f	@a15a2a5d
@b872fbf5	@7730914c
@b872fbf5	@f382f80c
@b872fbf5	@e8122f4a
@b8ba98a1	@4514db3e
@b9aa7dbe	@ab5dc2d6
@b9aa7dbe	@f3646443
@ba0add25	@f527ee14
@ba0add25	@b78feed3
@ba0add25	@38c9c353
@ba0add25	@03afccb0
@ba0add25	@0af47b26
@ba0add25	@f7d88f8c
@ba0add25	@5ccf53a9
@ba0add25	@f42af557
@ba0add25	@5d21f241
@ba150c73	@163eb34e
@ba150c73	@4828acab
@ba150c73	@78de0374
@ba20310d	@c654794c
@ba75b821	@91afd8af
@ba75b821	@e6b68f36
@ba75b821	@7e603205
@bb254a24	@e8cf6419
@bb59c458	name:北街道
@bc12a692	@dbfee91c
@bc1a4389	@fb5b1f73
@bc1a4389	@9e7a9b28
@bcfd2080	@80470702
@bcfd2080	@4514db3e
@bcfd2080	@f04c165e
@bcfd2080	@afd69fab
@bd003310	@e5723ce1
@bd149045	@01a12f84
@bd2399d1	@0b70bfd5
@bd2399d1	@9729e1eb
@bd9292e1	@3ff7746c
@bdef2667	@823bddfc
@bdef2667	@c3a16b5d
@be131062	@de0aa1da
@be131062	@011c4188
@be43d931	@6c9cd34a
@bf25a6f3	@b082edaa
@bf25a6f3	@5f8066f8
@bf25a6f3	@07204a51
@bf25a6f3	@8e5a743b
@bfe23444	@7164a2b4
@bfe23444	@8dd2633f
@bfe23444	@de6f4271
@bfe23444	@db912d73
@bfe23444	@263b8802
@bfe23444	@4828acab
@bfe23444	@86dcc284
@bfe23444	@c46f2dac
@bfe23444	@8ee87470
@bfe23444	@56a2b9e9
@bfe23444	@1a844db3
@bfe23444	@a6880d60
@c0468445	@9e7a9b28
@c0468445	@fb5b1f73
@c1edd3e7	@f79727df
@c1edd3e7	@a6bc83be
@c1edd3e7	@6b1eb0d1
@c26c5170	@ea524ace
@c3091423	@3f7ee0c8
@c3091423	@6bd93718
@c32ed3a9	@d71f38aa
@c32ed3a9	@481b9121
@c32ed3a9	@1a6687f9
@c32ed3a9	@26b39657
@c32ed3a9	@fde0d752
@c32ed3a9	@b536ec44
@c32ed3a9	@2eedce7c
@c32ed3a9	@063a6318
@c381ee0e	@271b8e9d
@c3a16b5d	@10fae194
@c3a16b5d	@2b7229fd
@c3a16b5d	@5ee7fafc
@c3a16b5d	@a6bdac4d
@c3a16b5d	@bdef2667
@c3a16b5d	@925cdd70
@c3a16b5d	@96639562
@c3a16b5d	@b971ab0a
@c4386f5e	@f448db4d
@c43de19a	@e6fd1097
@c43de19a	@dd2c2b91
@c43de19a	@eabf0d0a
@c43de19a	@25e3a2ad
@c4672173	@78156318
@c4672173	@03bb22dc
@c46f2dac	@8dd2633f
@c46f2dac	@de6f4271
@c46f2dac	@bfe23444
@c4896b60	@1b5eb212
@c4896b60	@6bac455d
@c4896b60	@08fe601e
@c5683e34	@0195bc93
@c5683e34	@b536ec44
@c5683e34	@481b9121
@c64d7abf	@732b6dab
@c654794c	@8a678d81
@c654794c	@3b3ed184
@c654794c	@ffce04f6
@c654794c	@dbfee91c
@c654794c	@ba20310d
@c654794c	@53fe7ad1
@c654794c	@4a7cda4c
@c6e32dd5	@1a65b220
@c6e32dd5	@d15efa35
@c6ed7798	@761e67d6
@c6ed7798	@20e7a9b3
@c722c988	@56b9b8f3
@c7790154	@0b70bfd5
@c7790154	@2b7c0cb8
@c7790154	@9729e1eb
@c7db8406	@38f8fcb2
@c7db8406	@db912d73
@c88d99d0	@908040c1
@c88d99d0	@c72a8444
@c88d99d0	@7a26410c
@c88d99d0	@d5e4241c
@c88d99d0	@79772fcc
@c88d99d0	@0d71e162
@c88d99d0	@91af5d74
@c88d99d0	@b3a39ffe
@c88d99d0	@6a46db33
@c88d99d0	@22836196
@ca5f0988	@02072748
@caf3eeb7	@7a26410c
@caf3eeb7	@0b70bfd5
@cd1b0aac	@0a50a94a
@cd47aaf1	@949dd279
@cdfc5092	@68b2ac9b
@ceb40082	@d28a5964
@ceb40082	@7213a36c
@cf6346c0	@e13e0aeb
@cf6346c0	@7087f42a
@cf6dfdc5	@a6326697
@cf6dfdc5	@81174ad8
@cf6dfdc5	@01a12f84
@cfee6008	@b33cbea5
@cfee6008	@949dd279
@d02441c0	@56b9b8f3
@d02441c0	@e662071d
@d11dac2a	@80a1b4ac
@d15efa35	@d315ed04
@d15efa35	@68b2ac9b
@d15efa35	@c6e32dd5
@d20fb0d2	@a0de894b
@d24d3448	@3399964c
@d270b66d	@9729e1eb
@d270b66d	@f448db4d
@d28a5964	@e7d43747
@d28a5964	@ceb40082
@d28a5964	@7213a36c
@d315ed04	@8a99489d
@d315ed04	@d15efa35
@d3867f47	@56b9b8f3
@d42182f6	@55ec0e9e
@d42182f6	@8c7ea698
@d4e71129	@9729e1eb
@d58f4805	@7f851277
@d58f4805	@2ad42987
@d58f4805	@2db74d30
@d58f4805	@2b90151e
@d58f4805	@63a956a8
@d58f4805	@3ff7746c
@d58f4805	@1deaacea
@d59ee97f	@70868d07
@d59ee97f	@12a44b20
@d5e976a5	@925cdd70
@d6a163b6	@4defaca8
@d71f38aa	@9e9ba277
@d71f38aa	@09414fc6
@d71f38aa	@bdfc75b9
@d71f38aa	@1ca7851b
@d71f38aa	@5423eafb
@d71f38aa	@c32ed3a9
@d71f38aa	@1a6687f9
@d74e4d05	@0a50a94a
@d7867375	@01a12f84
@d78b68c6	@9729e1eb
@d82b8b32	@f2647c8e
@d82b8b32	@1119664b
@d9497e1d	@dbfee91c
@d9517bfb	@34c35ca1
@d9517bfb	@481b9121
@d9b4200e	@1eb0f1e5
@d9b4200e	@8ae037eb
@d9b4200e	@732b6dab
@d9b4200e	@ee7583e1
@d9b4200e	@3399964c
@d9b4200e	@1a6687f9
@da1e3a5c	@0081820d
@da8d2487	@80627f6c
@da8d2487	@6250e634
@dabae6da	@e218f08f
@dabae6da	@18219318
@dabae6da	@e6f3c05f
@db912d73	@38f8fcb2
@db912d73	@c7db8406
@db912d73	@bfe23444
@dbfee91c	@1fffe8f8
@dbfee91c	@8455f0c8
@dbfee91c	@d864d95a
@dbfee91c	@bc12a692
@dbfee91c	@ffce04f6
@dbfee91c	@0729780b
@dbfee91c	@5ef66836
@dbfee91c	@1119664b
@dbfee91c	@7a26410c
@dbfee91c	@e26c04dc
@dbfee91c	@0b113bbf
@dbfee91c	@b845727f
@dbfee91c	@44119a95
@dbfee91c	@d9497e1d
@dbfee91c	@c654794c
@dbfee91c	@9729e1eb
@dc110d6e	@aa5b59fc
@dc110d6e	@1860b3b6
@dc110d6e	@f75677ff
@dc6fe8c0	@dffa9745
@dc6fe8c0	@212c6e5d
@dce957f4	@1fffe8f8
@dd25bda6	@a45b07a2
@dd25bda6	@2c51cb8b
@dd2c2b91	@c43de19a
@dd2c2b91	@54a7d232
@dd2c2b91	@39d12937
@dd2c2b91	@e8e20d56
@dd321ebc	@9874124f
@dd321ebc	@12d8ef4f
@de0aa1da	@a45b07a2
@de0aa1da	@be131062
@de33564e	@68517cc9
@de33564e	@0822db7c
@de6f4271	@c46f2dac
@de6f4271	@bfe23444
@dee68817	@eabf0d0a
@dee68817	@4244d9f6
@dee68817	@7ab91c70
@def4ddd6	@1a6687f9
@def4ddd6	@31a34342
@def4ddd6	@212c6e5d
@def4ddd6	@726fc333
@def4ddd6	@b87289b5
@def4ddd6	@60a8adbf
@def4ddd6	@969859be
@def4ddd6	@a0de894b
@df147d87	@f3646443
@df147d87	@1e42129a
@df147d87	@2c2af060
@df4e7e29	@9831280b
@df4e7e29	@8ae037eb
@e0d5b1a0	@a199dfc4
@e0d5b1a0	@a3062612
@e0d5b1a0	@3c9b0e4d
@e0d5b1a0	@10fae194
@e0d5b1a0	@4d00fe3a
@e0e48f14	@a8ae3f65
@e0e48f14	@0ddb9f55
@e0e48f14	@21029fe5
@e0eea32d	@5c7e6f21
@e0f8107c	@090a9a4c
@e0f8107c	@9909cfc7
@e13e0aeb	@cf6346c0
@e13e0aeb	@843ad3d8
@e1bfb4e3	@4ac57752
@e1bfb4e3	@a38a108e
@e1bfb4e3	@3216a793
@e1bfb4e3	@e47925b6
@e1bfb4e3	@e00ec5be
@e1e8c632	@75050dff
@e218f08f	@dabae6da
@e218f08f	@e6f3c05f
@e24c2942	@234c510c
@e24c2942	@7a26410c
@e24c2942	@42d4f8d7
@e26c04dc	@dbfee91c
@e26c04dc	@fd6e6d88
@e26c04dc	@0f0c8ec5
@e26c04dc	@f00d2b33
@e26c04dc	@597fc654
@e26c04dc	@e518f2db
@e26c04dc	@72fa30aa
@e26c04dc	@1bf3ba63
@e2f02b38	@a9a84b6b
@e2f02b38	@f6e908b2
@e33397d2	@080db4e0
@e33397d2	@64464ce9
@e33397d2	@9b95e619
@e33397d2	@60e6f382
@e33397d2	@10fae194
@e33397d2	@15cbef52
@e33397d2	@f4ac608e
@e33397d2	@6218e111
@e353713b	@25e3a2ad
@e353713b	@01e8930f
@e3fe36e2	@56c9289f
@e47925b6	@a920453e
@e47925b6	@e00ec5be
@e47925b6	@27a73444
@e47925b6	@68517cc9
@e47925b6	@e1bfb4e3
@e48e5c72	@f591ee1b
@e4b6926c	@e8122f4a
@e518f2db	@e26c04dc
@e5723ce1	@27a73444
@e5723ce1	@bd003310
@e63e4e65	@56a2b9e9
@e63e4e65	@7e70675b
@e659dae5	@2b90151e
@e662071d	@4eeab5da
@e662071d	@56b9b8f3
@e662071d	@d02441c0
@e6b68f36	@ba75b821
@e6b68f36	name:橋そのものと
@e6b68f36	@0113980d
@e6f3c05f	@1a58ba89
@e6f3c05f	@e218f08f
@e6f3c05f	@dabae6da
@e6f3c05f	@57faf04f
@e6fd1097	@b03ee07f
@e6fd1097	@c43de19a
@e7d43747	@7213a36c
@e7d43747	@6bd93718
@e7d43747	@d28a5964
@e7fc6bc2	@56a2b9e9
@e7fc6bc2	@1b04e561
@e7fc6bc2	@61c76046
@e8122f4a	@e4b6926c
@e8122f4a	@4e1a3919
@e8122f4a	@b872fbf5
@e8122f4a	@f382f80c
@e89f2933	@72af013f
@e8cf6419	@bb254a24
@e8cf6419	@14e37fb7
@e8cf6419	@6dd2dfc5
@e8e20d56	@dd2c2b91
@e8e20d56	@8a99489d
@e8e20d56	@4828acab
@e8e20d56	@3c965553
@e8e20d56	@96fb8d65
@e8f9480a	@08fe601e
@e8f9480a	@0d9d75dd
@e944a527	@090a9a4c
@e944a527	@6b636974
@e944a527	@02072748
@ea524ace	@417e6509
@ea524ace	@c26c5170
@ea935bad	@5f31e9af
@eabf0d0a	@dee68817
@eabf0d0a	@c43de19a
@eae66a4a	@1c694aeb
@eae66a4a	@6bac455d
@eaf337db	@f42af557
@ebc3c57f	@40e14241
@eccd5b22	@011c4188
@ecd19b23	@a4a73767
@edc1bd79	@56a2b9e9
@edc1bd79	@8adad9d0
@ee7583e1	@1a6687f9
@ee7583e1	@40a77ecb
@ef663742	name:共用の渡り廊下
@efbf3f81	@79f7e7d4
@f00d2b33	@3358f842
@f00d2b33	@9729e1eb
@f00d2b33	@e26c04dc
@f00d2b33	@0b70bfd5
@f0a76d53	@53f0accb
@f0a76d53	@a545e575
@f145b5a8	@9729e1eb
@f145b5a8	@b65ae13f
@f24f5d66	@89fa79aa
@f25870b6	@5268109d
@f25870b6	@7e70675b
@f25870b6	@56a2b9e9
@f2647c8e	@d82b8b32
@f35b0dd4	@f5b203f3
@f35b0dd4	@481b9121
@f3646443	@3682fdd4
@f3646443	@df147d87
@f3646443	@b9aa7dbe
@f382f80c	@7730914c
@f382f80c	@e8122f4a
@f382f80c	@b872fbf5
@f42af557	@4cafe848
@f42af557	@eaf337db
@f42af557	@ba0add25
@f448db4d	@d270b66d
@f448db4d	@c4386f5e
@f448db4d	@9729e1eb
@f4ac608e	@e33397d2
@f50fafaf	@2022232d
@f50fafaf	@72af013f
@f527ee14	@5ccf53a9
@f527ee14	@ba0add25
@f591ee1b	@b6a5f6b6
@f591ee1b	@e48e5c72
@f591ee1b	@03bb22dc
@f5959b71	@062d0dfe
@f5959b71	@f96f9d5f
@f6101403	@fd31f5b1
@f6101403	@a6880d60
@f6101403	@367bde8d
@f6ab444f	@55ebd540
@f6ab444f	@7a1bbe35
@f6bc8965	@4e1174d5
@f6e908b2	@e2f02b38
@f6e908b2	@1deaacea
@f6e908b2	@2289f2f0
@f6e908b2	@a9a84b6b
@f75677ff	@dc110d6e
@f79727df	@c1edd3e7
@f79727df	@2ad42987
@f7d88f8c	@ba0add25
@f7d88f8c	@5a6914eb
@f87b7550	@01a12f84
@f96f9d5f	@f5959b71
@f96f9d5f	@a777f8c0
@f96f9d5f	@062d0dfe
@fa34ce10	@aa5b59fc
@fb0c2fec	@2e9f5a13
@fb5b1f73	@bc1a4389
@fb5b1f73	@9e7a9b28
@fb5b1f73	@aed120df
@fb5b1f73	@212c6e5d
@fb5b1f73	@b66cb8be
@fb5b1f73	@c0468445
@fbb7b424	@97955f37
@fbdd5f2c	@3ff7746c
@fbf9eeee	@3da60518
@fbf9eeee	@0c51be8e
@fc3a9da7	@01a12f84
@fc40349a	@12d8ef4f
@fc40349a	@7d59a185
@fc83ca01	@9729e1eb
@fcaf2168	@58bca192
@fcaf2168	@25e3a2ad
@fd31f5b1	@f6101403
@fd31f5b1	@08957091
@fd31f5b1	@a6880d60
@fd6e6d88	@ab68d3b4
@fd6e6d88	@e26c04dc
@fde0d752	@1a6687f9
@fde0d752	@c32ed3a9
@fe22d439	@27563806
@fe22d439	@950a0aac
@fe22d439	@96fb8d65
@fe9eeee2	@b6b71b33
@fed96d68	@91afd8af
@fed96d68	@808b3f73
@ff41a161	@75a867b3
@ffce04f6	@c654794c
@ffce04f6	@dbfee91c
@fffc41b8	@2ca349d4
@fffc41b8	@6edf5721
name:うでなが商店	@9729e1eb
name:住宅区	@3f7ee0c8
name:住宅区	@9e7a9b28
name:住宅区	@dc6fe8c0
name:古本・写本の店先	@9729e1eb
name:古本・写本の店先	name:商店街の花売りの店先
name:商店街の花売りの店先	@9729e1eb
name:商店街の花売りの店先	name:古本・写本の店先
name:旧渡しの沈み蔵・舟入れ（@294cbe29。「旧渡しの沈み蔵・舟入れへの道」とも）	@0a50a94a
name:旧渡しの沈み蔵・舟入れ（@294cbe29。「旧渡しの沈み蔵・舟入れへの道」とも）	@b8315aa8
```

## duplicateNames

同名の別場所と、その key の一覧。名前だけで場所を特定しないこと。

```json
{
 "Museの部屋": [
  "@b5a1f28a",
  "@c692cd43",
  "@f87b7550"
 ],
 "うでなが商店": [
  "@0b70bfd5",
  "name:うでなが商店"
 ],
 "うみの部屋": [
  "@078e40ee",
  "@2a8e2ad2"
 ],
 "住宅区": [
  "@212c6e5d",
  "name:住宅区"
 ],
 "商店街の花売りの店先": [
  "@06049c88",
  "name:商店街の花売りの店先"
 ],
 "工房「窯と槌」": [
  "@02cba0f7",
  "@e26c04dc"
 ],
 "空き部屋": [
  "@54c08b97",
  "@a5fd08bd"
 ]
}
```
