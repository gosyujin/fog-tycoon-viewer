# iOS ネイティブアプリ化: 得られる効果と書き直す方針

2026-12-05 時点の検討結果。まだ何も作っていない。実機での確認もしていない(下の「確かめていないこと」)。

> **2026-12-05: 見送り。** 理由は、デベロッパーモードで入れられる3本の枠のうち1本を、これに使うのはもったいないから。
> 困りごとは「◎ を押したときに1日1〜2回、位置情報の許可を聞かれる」だけで、起動直後のダイアログは PWA 側で止めてある。
> 下は、進めると決めたときのための検討結果として残す。段階 1 に入るときは、位置情報に加えて「枠の中で Service Worker が動くか」も最初に確かめる
> (アプリ内の Web 表示では、ドメインをアプリに登録しないと使えないはず。動かないと、圏外・弱電波への対応が枠の中で効かない)。

## 2026-12-18: 再検討(実機ではまだ確かめていない)

きっかけ: 位置情報(あいだが空いたとき)とコンパスの許可を聞かれるのが、ストレスになってきた。進めるかどうかは未決。

前回から変わったこと:

- **位置情報の許可を枠の側で返す公開の仕組みが、iOS 27 で入った**(前回「中身を読めていない」とした項目)。コンパスにも同じ仕組みがある(iOS 15 から)。
- これで、下の「段階 1」の `navigator.geolocation` の置き換え(JS の差し込みと Swift からの位置の受け渡し)は要らなくなった。枠は公開ページを読み込み、聞かれたら「許可」と返すだけになる。`app.js` は変えない。
- 手元の Xcode 27.2 の SDK に両方ある。実機は iPhone 18 Pro(iOS 27 以降)なので使える。

```swift
// 枠の要点 (WKUIDelegate)。シミュレータで動かしたもの
func webView(_ w: WKWebView, requestGeolocationPermissionFor origin: WKSecurityOrigin,
             initiatedByFrame frame: WKFrameInfo,
             decisionHandler: @escaping @MainActor @Sendable (WKPermissionDecision) -> Void) {
    decisionHandler(.grant)   // iOS 27 以降。Web 側のダイアログを出さない
}
func webView(_ w: WKWebView, requestDeviceOrientationAndMotionPermissionFor origin: WKSecurityOrigin,
             initiatedByFrame frame: WKFrameInfo,
             decisionHandler: @escaping @MainActor @Sendable (WKPermissionDecision) -> Void) {
    decisionHandler(.grant)   // iOS 15 以降。「モーションと方向」を出さない
}
```

シミュレータ(iPhone 18 Pro・iOS 27.2)で、公開ページを読み込む検証用の枠を動かした結果:

| 見たこと | 上の2つを入れた枠 | 入れない枠(比較) |
|---|---|---|
| 位置情報 | ダイアログなしで 0.1 秒で取得 | 「"gosyujin.com" would like to use your current location」が出て止まる |
| コンパスの許可 | ダイアログなしで `granted` | `denied` |
| Service Worker | 動く(`sw.js` が有効、`fog-shell-v1` / `fog-tiles-v1` ができる) | 同じ |
| 許可状態の問い合わせ | 起動のたびに `prompt`、1回取得すると `granted` | 使えない(エラー) |
| `navigator.vibrate` | 無い | 無い |

- Service Worker を動かす設定: `Info.plist` の `WKAppBoundDomains` に `gosyujin.com` を入れ、Web 表示部品の設定で `limitsNavigationsToAppBoundDomains = true` にする。
- 枠は起動のたびに「許可」と返すので、Web 表示部品の「2回・24時間」の記憶には頼らない。アプリとしての許可(「アプリの使用中は許可」)は iOS が1回だけ聞く。

実機で確かめること(シミュレータでは分からない):

- 完全終了 → 翌日以降の起動で、◎ とコンパスのどちらもダイアログが出ないこと。
- 枠の中で Dropbox の認可が通るか。枠の保存領域は PWA と別なので、認可は1回やり直しになる。上の設定だと登録したドメインにしか移動できないので、`dropbox.com` も登録する。通らなければ「認可コードを貼る方式」にする。
- Google Maps へのリンク(経路・🏠)が外のアプリで開くこと(枠の側で外へ渡す処理が要る)。
- 起動時の現在地合わせを戻すなら: 許可状態は起動のたびに `prompt` なので、枠の中では状態を見ずに取得する分岐を `app.js` に足す(枠の中なら聞かれない)。
- 長押しの振動が要るなら、橋渡しを1つ足す。

変わらないもの: 枠を1本使う、7日の期限と毎日の入れ直し(keyboard-tycoon の仕組みに足す)、反映は今までどおり push(同梱しないので)。

### 2026-12-19: 枠を作った(インストールは未完)

- ユーザーが進めると決め、別リポジトリ `../fog-tycoon-ios` に枠を作った。中身と未検証の一覧は、そちらの `docs/features.md` / `docs/technical-notes.md`。
- **iPhone には入らなかった。** 無料の署名で入れられる3本が、healthcare-tycoon・documents-tycoon・keyboard-tycoon で埋まっていた(この文書の「keyboard-tycoon で1本使用中」は 12-05 時点の話)。「App ID は10個まで」とは別の上限で、数えるのは iPhone に入っているアプリの本数。
- **同じ日に、HealthTycoon の「地図」のタブとして同居させ、iPhone に入れた**(ユーザーの判断。歩数や距離と、移動した地図は系統が近い)。枠のコードは `../healthcare-tycoon/App/Fog/`。Dropbox の認可は Web ページの中で持つので、同居先のアプリとは混ざらない。ヘルスケアのデータは、ページへ渡していない。単体版の `../fog-tycoon-ios` は、同居が実機で使えると分かるまで残す。
- 作る途中で分かったこと: 枠の中では、画面を点けたままにする要求(Wake Lock)が拒否される。追跡(●)で使うので、枠の側で代わりをしている。上の「実機で確かめること」のうち、Dropbox の認可の画面が枠の中で開くことと、外へのリンクが Safari へ渡ることは、シミュレータで確かめた。起動時の現在地合わせは、枠の側で許可の状態を `granted` と答えるようにした(`app.js` の分岐は不要。答えが返るところまで確認。実際に現在地へ寄るかは、認可済みの実機で見る)。

## 結論(進める場合)

- デベロッパーモードで入れられる枠(1台に3本。keyboard-tycoon で1本使用中)の2本目を、fog-tycoon-viewer に使う。
- 目的は「位置情報の許可を毎回聞かれる」を消すこと。これは PWA 側では直せない。
- 一度に全部は書き直さない。**端末の機能に触る部分から順に Swift へ移し**、段階ごとに実機で確かめてから次へ進む。地図と霧の描画(`app.js` の大半)は最後まで今のコードを使う。
- PWA(GitHub Pages)は消さずに残す。署名が切れたときの戻り先にする。

## 用語

| 語 | 意味 |
|---|---|
| 枠 | アプリの外側。Swift で書く。Web 表示部品を1枚置き、その中で今の `index.html` / `app.js` を動かす |
| Web 表示部品 | アプリの中に Web ページを表示する iOS の部品(WKWebView) |
| 橋渡し | `app.js` が呼ぶブラウザの機能を、枠の Swift に取り次ぐ仕組み |
| 同梱 | `index.html` / `app.js` / Leaflet をアプリの中に入れ、通信なしで読み込むこと |

## 得られる効果

| 効果 | 今(PWA) | ネイティブ化後 | 段階 |
|---|---|---|---|
| 位置情報の許可が残る | 短い間に2回許可すると約24時間は聞かれないが、あいだが空くとまた聞かれる。許可状態の問い合わせはその間も `prompt` のまま(2026-12-03 の実機での確認と WebKit のソース。問い合わせの結果は `fog_geolog` に記録している) | 「アプリの使用中は許可」を一度選べば残る。起動時の現在地合わせも戻せる | 1 |
| コンパスの許可 | ◎ の長押しのたびに「モーションと方向」を聞かれうる | 枠の側で許可を返せる見込み | 1 |
| 長押しの振動 | `navigator.vibrate` は iOS では動かない | 動く | 1 |
| 追跡(●)中の画面 | 画面を点けたままにする(Wake Lock)。背景に回ると測位が止まる | 画面を消しても枠が測位を続け、戻ったときにまとめて線と霧に反映できる | 2 |
| 圏外での起動 | `sw.js` の保存に頼る。保存が消えると開けない | アプリに同梱するので必ず開く | 2 |
| 古い版のまま動く問題 | 起動時に `build-info.js` を取り直して読み直す処理が要る | 入れた版がそのまま動くので、処理ごと要らなくなる | 2 |
| トークンの置き場所 | `localStorage`。`gosyujin.com` の他のアプリと同じ保存領域(Mac のブラウザと Safari のタブで) | アプリ専用の保管場所(Keychain)。他のアプリからは読めない | 2 |
| 外から取るコード | Leaflet を unpkg から読む | 同梱する。実行するコードはビルド時に固定される | 2 |
| 地図の動き・キーボードが出たときの挙動 | Leaflet と `visualViewport` の調整 | **段階 1・2 では変わらない**(中身は同じ Web 表示)。変えるには段階 3 が要る | 3 |

得られないもの:

- プッシュ通知と iCloud(無料の署名では使えない)。
- 位置の記録そのもの。記録は今までどおり Dawarich が行い、このアプリは見るだけ。

## 引き換えになるもの

- **7日の期限**: 署名は7日で切れる。keyboard-tycoon と同じく、毎日入れ直す launchd ジョブを足す。Mac に7日届かないと起動しなくなるので、長い旅行では PWA に戻る。
- **反映の手順**: 今は push すれば反映される。同梱後は Mac から入れ直す。Mac のブラウザ(幅430px)での確認は今のまま。
- **削除すると消えるもの**: 設定(`fog_settings`)、自宅の位置(`fog_home_dest`)、同期先の URL、Dropbox の認可。チェックインは Dropbox にあるので消えない。
- **枠の残り**: 3本中2本を使い、残りは1本になる。
- **ビルド環境**: Xcode を置いた外付け SSD が要る。

## 書き直す方針

### 段階 1: 枠を作り、位置情報だけ Swift に移す

目的は「毎回聞かれる」が消えることの確認。ここで消えなければ先へ進まない。

> 2026-12-18: 下の `navigator.geolocation` の置き換えは要らなくなった(上の「再検討」)。iOS 27 より前の端末で動かすときだけ要る。

- 枠は公開ページ(`https://gosyujin.com/fog-tycoon-viewer/`)をそのまま読み込む。`app.js` は変えない。
- 枠が起動時に JS を差し込み、`navigator.geolocation` を置き換える。`app.js` と Leaflet(`map.locate`)は、置き換えたものをそのまま呼ぶ。
- **Web 表示部品に載せるだけでは直らない。** Web 表示部品の既定の判定は、PWA で見えているのと同じ決まり(ホスト名ごとに保存し、2回許可したら24時間だけ聞かない)で動く。載せただけのアプリで「許可を24時間しか覚えない」という報告もある。ブラウザの位置情報を通さず、Swift から直接渡すのが要点。
- 確認に使う `fog_geolog` は `app.js` 側(`geoAsk` / `geoResult`)で記録しているので、置き換えたあとも残る。
- 許可状態の問い合わせ(`navigator.permissions.query`)も `granted` を返すように置き換える。そうしないと起動時の現在地合わせが動かない。
- コンパスの許可と振動も、同じ橋渡しで足す。

```js
// 枠が差し込む JS (下書き。動かしていない)
const watchers = new Map(); let seq = 0;
window.__fogPos = (lat, lng, acc) => {   // Swift が位置を得るたびに呼ぶ
  for (const ok of watchers.values())
    ok({ coords: { latitude: lat, longitude: lng, accuracy: acc }, timestamp: Date.now() });
};
Object.defineProperty(navigator, 'geolocation', { value: {
  watchPosition(ok) { const id = ++seq; watchers.set(id, ok); webkit.messageHandlers.geo.postMessage('start'); return id; },
  clearWatch(id)    { watchers.delete(id); if (!watchers.size) webkit.messageHandlers.geo.postMessage('stop'); },
  getCurrentPosition(ok) { const id = this.watchPosition((p) => { this.clearWatch(id); ok(p); }); },
}});
```

```swift
// 枠の Swift 側: OS から位置が届いたら JS へ渡す
func locationManager(_ m: CLLocationManager, didUpdateLocations locs: [CLLocation]) {
    guard let l = locs.last else { return }
    webView.evaluateJavaScript(
        "__fogPos(\(l.coordinate.latitude),\(l.coordinate.longitude),\(l.horizontalAccuracy))")
}
```

確かめること: 完全終了 → 翌日以降の起動で、位置情報のダイアログが出ないこと。`fog_geolog` の記録で見る。

### 段階 2: Web 配信に頼っている部分を Swift に移す

`index.html` / `app.js` / `style.css` / Leaflet を同梱する。同梱したページは `https://` ではなくなるので、ブラウザが「安全な配信元」にだけ許す機能(Service Worker・Cache Storage・`crypto.subtle`)が使えなくなる見込み。その分を Swift に移す。

| 箇所 | 今 | 移した後 |
|---|---|---|
| Leaflet | unpkg から読む(`index.html`) | 同梱したファイルを読む |
| Dropbox の認可 | 戻り先がページの URL(`REDIR`)。PKCE に `crypto.subtle` を使う | 戻り先を付けない方式にする(Dropbox の画面に出た認可コードを貼る。公式に用意された方式)。トークンは Keychain |
| 軌跡の控え | Cache Storage(`DATA_CACHE`) | 枠がファイルに保存する |
| 地図タイルの保存 | `sw.js`(最大3,000枚、14日) | 枠がタイルの取得を引き受け、ファイルに保存する。**一番重い作業** |
| 路線図 | 相対パス(`LINES_BASE`)+ `sw.js` の保存 | 絶対 URL で取り、枠が保存する |
| 同期(🔄) | Mac 側が呼び出し元を許可リストで確かめる(本体の `sync-server.mjs`) | アプリの呼び出し元を許可リストに足す |
| 更新確認 | `build-info.js` を取り直して読み直す | 止める |
| 追跡(●) | 画面を点けたままにする | 枠が背景でも測位を続け、戻ったときに渡す |

`app.js` は PWA と共用する。枠の中かどうかを1つの変数(例: `window.FOG_NATIVE`)で見分け、上の箇所だけ分岐する。地図・霧・ヒートマップ・チェックイン・滞在候補・路線図の描画には触れない。

### 段階 3: 画面を Swift で書き直す(今は行わない)

地図と霧を Apple の地図部品で作り直す。`app.js` の約1,900行と、これまでの調整(霧の描き直しの条件、追従と縮尺、線の分割など。`.claude/rules/app.md`)をすべてやり直すことになる。

進む条件: 段階 2 まで使ったうえで、地図の動きかキーボードまわりに、Web 表示のままでは直せない不満が残ったとき。

### 置き場所

- Xcode のプロジェクトは別のリポジトリにする(名前は未定)。このリポジトリは Pages が丸ごと公開するので、混ぜない。
- 同梱するファイルは、ビルドのときにこのリポジトリから写す。`app.js` を2か所で直すことはしない。
- 入れ直しと launchd は keyboard-tycoon の `scripts/reinstall.sh` / `install-launchd.sh` を写して使う。

## 確かめていないこと

- 位置情報とコンパスのダイアログが、実機で翌日以降も出ないか(段階 1 の目的そのもの。シミュレータでは消えた。上の「再検討」)。
- 枠の中の画面で Dropbox のログインが通るか(段階 1)。通らなければ、段階 2 の「認可コードを貼る方式」を先に入れる。
- 同梱したページで Cache Storage と `crypto.subtle` が本当に使えないか。使えるなら段階 2 の作業が減る。
- 無料の署名で、背景での測位が使えるか。

確かめ終えたこと(2026-12-18。シミュレータ): コンパスの許可を枠の側で返せる。位置情報の許可を枠の側で返す公開の仕組みがある。公開ページを読み込む枠の中で Service Worker が動く。

## 調べた根拠

- 無料アカウントの上限(1台に3本、App ID は7日で10個、署名は7日): [Apple: メンバーシップの比較](https://developer.apple.com/support/compare-memberships/)
- Web 表示部品に載せただけでは許可を24時間しか覚えないという報告(Apple からの回答なし): [Apple Developer Forums 775716](https://developer.apple.com/forums/thread/775716)
- 許可を聞かない条件(2回・24時間)と保存先(アプリ内の `Library/WebKit/GeolocationSitesV2.plist`): [WebKit のソース WKWebGeolocationPolicyDeciderIOS.mm](https://github.com/WebKit/WebKit/blob/main/Source/WebKit/UIProcess/ios/WKWebGeolocationPolicyDeciderIOS.mm)
- 位置情報のダイアログが二重に出る件と、`navigator.geolocation` を置き換える回避策: [Apple Developer Forums 129742](https://developer.apple.com/forums/thread/129742)
- Dropbox の、戻り先を付けない認可: [Dropbox OAuth Guide](https://developers.dropbox.com/oauth-guide)
- 位置情報の許可を枠の側で返す仕組み(iOS 27 から): [Apple: requestGeolocationPermissionFor](https://developer.apple.com/documentation/webkit/wkuidelegate/webview(_:requestgeolocationpermissionfor:initiatedbyframe:decisionhandler:))
- コンパスの許可を枠の側で返す仕組み(iOS 15 から): [Apple: requestDeviceOrientationAndMotionPermissionFor](https://developer.apple.com/documentation/webkit/wkuidelegate/webview(_:requestdeviceorientationandmotionpermissionfor:initiatedbyframe:decisionhandler:))
- 登録したドメインでだけ Service Worker と JS の差し込みを使える設定: [WebKit: App-Bound Domains](https://webkit.org/blog/10882/app-bound-domains/)
- 独自の配信元では Service Worker が使えない件: [WebKit Bug 206741](https://bugs.webkit.org/show_bug.cgi?id=206741)
