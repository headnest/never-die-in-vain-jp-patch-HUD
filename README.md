# Never Die in Vain (NDIV) 日本語化ファイル（本体用 / MOD不要）

戦術機アクションファンゲーム **『Never Die in Vain (NDIV)』**（© 2026 Cigar-Frog Games）の**ゲーム本体向け非公式日本語翻訳ファイル（`ja.po`）** です。  
公式 Modding Kit 同梱の翻訳テンプレート（`mods/MODDING_KIT/ndiv.pot`）に基づいて作成しており、ゲーム本体やスクリプトの改変・MOD導入は不要です。

rakutuki氏のパッチファイルを元に構成されました。
主に戦闘中のHUD周辺の単語を原作に忠実になるように寄せています。

> Unofficial Japanese translation (`ja.po`) for **Never Die in Vain (NDIV)** (`0.7.11-alpha` – `0.8.0-alpha`), built from the official `ndiv.pot` template. No game files or code mods included.

- **対応バージョン**：`Never Die in Vain (NDIV) 0.7.11-alpha` / `0.7.12-alpha (test)` / `0.7.13-alpha (test)` / **`0.8.0-alpha`**
  - `main` ブランチの `user-dropbox/ja.po` は最新の `0.8.0-alpha`（標準統合された Xinba 4.1.7 研究ツリー・機体・兵装も翻訳済み）向けです。
  - 各バージョン別の `ja.po` および展開用 ZIP は **[Releases ページ](https://github.com/rakutuki/never-die-in-vain-jp-patch/releases)** から直接ダウンロードできます。
- **翻訳状況**：`0.8.0-alpha` 全 17,486 エントリ / `0.7.13-alpha` 全 16,310 エントリ / `0.7.12-alpha` 全 16,308 エントリ / `0.7.11-alpha` 全 15,321 エントリ翻訳済み（マブラヴ原作準拠の用語・文体）
- **マルチプレイ対応**：`ja.po` はローカル表示専用のため、相手が未導入でもそのまま Co-op 可能です

> ※ゲーム内表記の通り、これは「**和風**」であって正確な日本語化ではありません。節々に違和感があるかもしれませんが、大和魂で受け流してください。

---

## 本フォークについて（経緯・変更点）

本リポジトリは [rakutuki/never-die-in-vain-jp-patch](https://github.com/rakutuki/never-die-in-vain-jp-patch) の `ja.po`（`0.8.0-alpha` 対応版）をベースに、**戦闘中 HUD の視認性・操作性改善、TSF-OS コンソール（CLI）のコマンド修復、およびマブラヴ原作・航空用語への表記統一**を目的として調整したフォークです。

### 主な加筆・修正箇所（約 340 エントリ）

1. **TSF-OS コンソール（CLI）コマンド・ヘルプの修復**
   - `HELP` / `HELP MACHINE` 本文、コマンド候補一覧、エラーガイド内で日本語化されていた英字コマンド・引数（`PYLON ...`, `HANDS ...`, `LIGHTS ...`, `AIM ASSIST ...`, `EXT CAMERA ...`, `STATUS`, `CLEAR`, `RUN`, `SAVE AS` 等）を原文の英字表記へ復元し、ヘルプを見ながらそのまま入力できるように修正しました。
2. **戦闘 HUD・バナーの表記調整と冗長表現の削減**
   - 計器・方位表記を航空用語および原作 HUD 寄りに統一（`AIRSPEED` → `IAS`、`ALT` → `ALT`、`ALT (AGL)` → `ALT AGL`、コンパス方位 `NNE`〜`NNW` を英字復元、`MAIN` / `SUB` → `選択`、`TIMER` → `経過時間`）。
   - 射撃セレクターを `安全` / `単発` / `3` / `自動` に変更。
   - 飛行・移動モードを航空用語・原作準拠の語に整理（`NOE` → `匍匐飛行`、`HAF` → `高高度飛行`、`JUMP MODE` → `跳躍機動`、`HOVER` → `ホバリング`、`TERRAIN ASSIST / FOLLOW` → `地形追従`、`WALK / RUN / SKIM` → `歩行 / 走行 / 滑走`）。
   - 戦闘中バナーや操作ヒントの冗長なカッコ書き補足を削ぎ落とし、簡潔な表記へ変更（`兵装担架 -制御移譲` / `兵装担架 -連動`、`予備兵装担架 -制御移譲` / `予備兵装担架 -連動`、`ドラッグ: 斬撃` など）。
3. **マブラヴ公式用語（非短縮表記）の統一と誤訳修正**
   - `pintle` / `pylon` の訳語分裂（ピントル・パイロン・機銃架・銃架・銃座）を **兵装担架** に統一（`AC TYPE 87-P` → `87式突撃砲-担架`、`aux` 系 → `予備兵装担架`）。
   - `hand guns` 系を **腕部兵装**、`Type-92 shield` を **92式多目的追加装甲**、`Type-79` を **79式近接戦闘長刀**、`Type-65` を **65式近接戦闘短刀**、`hardsuit` を **強化装備**、`laser ceiling` の表記ブレを **光線高度制限** に統一。
   - 誤訳修正：`SAFETY: ARM WEAPONS` → `安全装置：腕部兵装`、`AC 120mm` → `120mm滑腔砲`、`DESTROYER` → `突撃級（駆逐艦）`、`WEAPONS HOLD / FREE` → `射撃禁止／兵器使用自由（小隊長）` 等。
4. **設定・UI 説明文の文体統一**
   - 設定画面・キーコンフィグ・ホスト設定・MOD 画面・自動構成画面・ウェルカム画面の主要説明文について、敬体／常体の混在や英語のコロン連打・直訳調を解消し、簡潔な常体マニュアル調（`ON / OFF`・`（即時反映）` 表記）へ統一しました。

---

## 導入手順

1. **[Releases ページ](https://github.com/rakutuki/never-die-in-vain-jp-patch/releases)** から、お使いのゲームバージョン（`v0.8.0-alpha` / `v0.7.13-alpha` / `v0.7.12-alpha` / `v0.7.11-alpha`）の `ja.po` または `NDIV_0.x.x-alpha_JA_Patch.zip` をダウンロードします。
2. `ja.po` をダウンロードした場合は `NDIV.exe` と同じ階層にある `user-dropbox` フォルダの中へ配置します（ZIP の場合は `NDIV.exe` と同じフォルダへそのまま展開してください）。
   ```text
   neverdieinvain-windows/
   ├── NDIV.exe
   └── user-dropbox/
       └── ja.po   <-- ここに配置
   ```
3. ゲームを起動し、メインメニューの **`SETTINGS` → `GAMEPLAY` → `LANGUAGE`** から **`ja`（選択すると「和風」と表示されます）** を選択します。
4. **`0.8.0-alpha` で F8 研究ツリー画面が中国語になっている場合**：格納庫で **`F8`** を開き、画面右上の **`Japanese`** ボタンをクリックしてください（研究ツリー側だけ別途切り替えが必要です。一度切り替えれば次回以降も保持されます）。
5. （お好みで）**`SETTINGS` → `AUDIO`** からボイス字幕言語を日本語に設定してください。

---

## 既知の仕様・注意事項

- `0.7.11`–`0.7.13` ではゲーム本体側の書式チェッカー仕様により、英文中に `% f` / `% s` の並びを含む 2 文（`"Try 20% fewer BETA"` および `"100% suits most monitors..."`）のみ英語表示へフォールバックされます（`0.8.0-alpha` では解消済み）。動作への影響はありません。
- 誤訳・訳語の揺れ・UI枠からのはみ出しなどがあれば、Issue や Pull Request でお知らせいただけると助かります。

---

## クレジット・ライセンス・免責事項

- 本プロジェクトは **『Never Die in Vain』**（© 2026 Cigar-Frog Games）の公式 Modding Kit の仕組みを利用した、**非公式・非商用の日本語翻訳ファイル**です。
- 『マブラヴ』および関連する知的財産権は各権利者に帰属します。
- ゲーム本体のプログラム・アセット・および第三者製MODファイルは一切含まれていません。
- 公式の [MODDING_KIT/CREDITS.txt] および [LICENSE.txt] の方針に従い、**本翻訳ファイルの販売・有償配布・寄付の募集等の商用利用は一切禁止**します。
- 権利者またはゲーム開発者様からの要請があった場合は、速やかに公開を停止・削除いたします。
