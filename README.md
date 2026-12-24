# policies

App Store / Google Play に提出するプライバシーポリシーの公開先です。
アプリのソースは含みません。

| アプリ | URL |
|---|---|
| ペースロッカー | https://nakamurrbiz-afk.github.io/policies/pacelock/ |
| ParkWash | https://nakamurrbiz-afk.github.io/policies/parkwash/ （プライバシー `privacy/`・サポート `support/`・利用規約 `terms/`） |
| ちいさな歩み | https://nakamurrbiz-afk.github.io/policies/ayumi/ （サポート `index.html`・プライバシー `privacy.html`） |
| うちの社長 / Our CEO | https://nakamurrbiz-afk.github.io/policies/uchi-shacho/ （プライバシー `privacy/`・サポート `support/`・英語は各 `en/`） |
| あいことば / Aikotoba | https://nakamurrbiz-afk.github.io/policies/aikotoba/ （プライバシー `privacy/`・サポート `support/`・英語は各 `en/`） |

## 更新のしかた

本文は各アプリのリポジトリで管理しています。ここを直接編集しないでください。

ペースロッカーの場合:

```
# otokeshi リポジトリで
node scripts/gen-privacy-doc.js     # lib/privacy-text.ts から site/pacelock/index.html を生成
```

生成された `site/` の中身をこのリポジトリにコピーして push します。
本文の唯一の出典は `lib/privacy-text.ts` で、アプリ内の表示もそこから描かれます。

うちの社長の場合: 本文の唯一の出典は uchi-shacho の `legal/site/uchi-shacho/`。そのフォルダごとこのリポジトリのルートに写して push します（手順は uchi-shacho の `legal/README.md`）。

あいことばの場合: 本文の唯一の出典は aikotoba の `legal/site/aikotoba/`。そのフォルダごとこのリポジトリのルートに写して push します（手順は aikotoba の `legal/README.md`）。

ParkWash の場合:

```
# parkwash リポジトリで
node scripts/gen-site.mjs                    # legal/*.md から site/ を生成
node scripts/sync-policies.mjs ../policies   # site/ をこのリポジトリの parkwash/ に写す
```

本文の唯一の出典は parkwash の `legal/*.md` です。弁護士レビューが済むまでは各ページに「下書き」の帯が出ます。

ちいさな歩みの場合:

```
# ayumi リポジトリで
node scripts/sync-policies.mjs ../policies   # site/ をこのリポジトリの ayumi/ に写す
```

本文の唯一の出典は ayumi の `site/` です。

絵はがきのページ(`ayumi/card/`。共有のリンクの先)は、ayumi リポジトリの `scripts/card-pages.mjs` で作ります。手で直さないでください(作り直し方は ayumi の `docs/postcard.md` 16章)。
