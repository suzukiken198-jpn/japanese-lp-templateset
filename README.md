# Japanese LP Template Set

写真と編集できるHTML文字を分離した、日本語の業種別LPテンプレート集です。制作者が新作を順次追加します。利用者の方は、好きなテンプレートを選んでお使いください。

**無料で使えます。使うには、LINE公式とメルマガの両方への登録が必要です。**

### [→ 登録して無料で使う](https://ai-video-lab-sample.vercel.app/kit/)

登録した方のみ、自分のサイトにも、お客様のサイトにも使え、改変・再配布・転売も可能です（未登録での利用・転売は認めません）。転売や再配布で受け取った方も含め、利用する方は全員ご自身の登録が必要です。また、鈴木健一（本人・AIアバター）の画像・動画・音声・氏名を含めた転売・再配布・二次利用は禁止です。安全性（セキュリティ）や動作の保証はなく、利用による損害の責任は負いません。くわしくは [LICENSE](LICENSE) を読んでください。

テンプレートの制作・追加・更新は、制作者 suzukiken198-jpn のみが行います。

## 収録テンプレート

現在 **10サイト** を収録。制作者が新作を順次追加します。

| テンプレート | 用途 | プレビュー | 編集・起動 |
| --- | --- | --- | --- |
| relie DAIKANYAMA | ライフスタイル・カフェ | [デモ](https://daikanyama.vercel.app/) | [ガイド](templates/daikanyama/TEMPLATE-GUIDE.md) |
| 月の湯 RYOKAN | 旅館・宿泊施設 | [デモ](https://ryokan-template.vercel.app/) | [ガイド](templates/ryokan-template/TEMPLATE-GUIDE.md) |
| そら内科クリニック | クリニック・医療 | [デモ](https://clinic-template-hazel.vercel.app/) | [ガイド](templates/clinic-template/TEMPLATE-GUIDE.md) |
| あすの訪問介護 | 訪問介護・福祉 | [デモ](https://home-care-template-psi.vercel.app/) | [ガイド](templates/home-care-template/TEMPLATE-GUIDE.md) |
| やすらぎデイサービス | 通所介護・福祉 | [デモ](https://day-service-template.vercel.app/) | [ガイド](templates/day-service-template/TEMPLATE-GUIDE.md) |
| やすらぎ整体院 | 整体・ボディケア | [デモ](https://yasuragi-seitai-template.vercel.app/) | [ガイド](templates/seitai-template/TEMPLATE-GUIDE.md) |
| Pâtisserie Lumière | ケーキ屋・洋菓子店 | [デモ](https://cake-shop-template-two.vercel.app/) | [ガイド](templates/cake-shop-template/TEMPLATE-GUIDE.md) |
| SAWAYAKA LP | 相談サービス・コーチング | [デモ](https://sawayaka-lp.vercel.app/) | [ガイド](templates/sawayaka-lp/TEMPLATE-GUIDE.md) |
| MOVE FIT GYM | ジム・フィットネス | [デモ](https://move-fit-gym-pi.vercel.app/) | [ガイド](templates/move-fit-gym/TEMPLATE-GUIDE.md) |
| IKEOJI LIVE | ライブ・イベント | [デモ](https://ikeozi-live.vercel.app/) | [ガイド](templates/ikeoji-live/TEMPLATE-GUIDE.md) |

機械処理用の一覧と取り込み元は [templates.json](templates.json) に記録しています。未完成のサイトを収録済みとして数えません。

## 1サイトだけ使う

Node.js 22.12以上の22系を使用してください。リポジトリを取得し、使いたいサイトのフォルダへ移動します。

```sh
cd templates/ikeoji-live
npm ci
npm run dev
```

代官山LPは `templates/daikanyama`、GYMは `templates/move-fit-gym`、SAWAYAKAは `templates/sawayaka-lp` を選びます。いずれも `npm run build` で公開用ファイルを作れます。各サイトは独立しており、必要なフォルダだけコピーして利用できます。

## すべてのサイトを確認・配布する

ルートフォルダで実行します。

```sh
npm run validate
npm run setup
npm run build:all
npm run package:all
```

`releases/` に、収録サイトのソース・公開用ファイル・素材・ガイド・ライセンスをまとめたZIPとSHA-256チェックサムを作成します。ZIP作成には `zip` コマンドが必要です。


## 利用条件

- 料金：無料
- 条件：利用・転売・再配布する側も受け取る側も、全員がLINE公式とメルマガの両方に登録（[登録の案内ページ](https://ai-video-lab-sample.vercel.app/kit/)）
- できること：登録者による商用サイトの制作、お客様への納品、改変、再配布、転売（未登録での転売・利用は不可）
- 禁止事項：鈴木健一（本人・AIアバター）の画像・動画・音声・氏名を含めた転売・再配布・二次利用
- 転売・再配布するとき：ライセンス全文を一緒に渡し、受け取る方にも登録が必要なことを事前に伝える
- 保証：なし。セキュリティの確認は、使う方の責任で行ってください

MITライセンスではありません。くわしくは [LICENSE](LICENSE) と [登録の案内](docs/REGISTER.md) を参照してください。依存ライブラリや外部フォントには、それぞれのライセンスが適用されます。

本文・店舗情報はサンプルです。フォーム・予約・決済はテンプレートごとに接続状態が異なります。各利用ガイドを確認してください。

[ライセンス](LICENSE) · [素材の条件](ASSETS.md) · [追加予定](ROADMAP.md)
