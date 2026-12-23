# CV — AIの作業案内

`README.md` が業務経歴書の本文。このリポジトリは公開されている。

- 月次更新は Skill `cv-monthly-update`（`.claude/skills/cv-monthly-update/SKILL.md`）の手順で行う。記録は `docs/cv-update-log.md`。端末ごとのパスは `.claude/settings.local.json`（gitignore済み）の `env` で渡し、リポジトリに絶対パスを書かない。
- 月次更新の根拠は、端末にある案件のリポジトリの履歴。`scripts/fetch-evidence-repos.sh` がリモートの最新を取り込み（fetch だけ。作業ツリーとローカルのブランチを変えない）、`scripts/evidence-log.sh` が本人のコミットだけを読む。別の名前・メールでコミットする案件は、`CV_EVIDENCE_AUTHORS`（端末ごとの設定）に足し、リポジトリには書かない。
- 届いた受託案件の選別と、選んだ案件に合わせた書き方の案（下書きの PR）は `case-screening/`（使い方は `case-screening/README.md`、ループ仕様は `docs/loops/case-screening.md`）。案件の本文・単価・会社名・紹介元は、issue・PR・コミットに書かない。
- 提出用の Word と PDF は `node scripts/build-docx.ts` で README.md から作る（出力は `.local/cv/`。PDF は LibreOffice がある場合だけ）。README.md を正本とし、Word を直接編集しない。
- スキルシートの Word と PDF は `node scripts/build-skill-sheet-docx.ts` で `CV_SKILL_SHEET` から作る。`--exclude` で `docs/cv-excluded-projects.md` の案件を外す。経験件数は各案件から数え直し、【要記入】の行は外す（スキルシート自体は変えない）。
- スクリプトは TypeScript（Node 24 で直接実行）と bash で書き、依存パッケージを増やさない。変更したら `node --test scripts/*.test.ts` と `shellcheck scripts/*.sh` を通す。PR と main への push で GitHub Actions（`.github/workflows/test.yml`）が同じ検査を行う。
- クライアント名・サービス名・人名・URL・未公開の事業情報を、本文・PR・コミットに書かない。業種＋用途で表す。
- 公開する README.md と Word に載せる個人情報は、氏名・作成日・GitHub・Wantedly だけ。年齢・居住地・最寄駅・最終学歴は載せない（スキルシートには残す）。経歴の書き出しは、業務委託で実務を始めた事実だけにする。公開済みの履歴は書き換えない。
- 提出物（Word・PDF）になるため、作業メモのような文言（【要記入】、「〜時点」「レビュー中」「確認できない」など）を書かない。Word を作るスクリプトが警告する。
- 根拠のない経験・役割・成果を書かない。不明な点は `.local/`（gitignore済み）にメモして本人に確認する。
- 未記入・不明な事実は、欄を消さず、推測でも埋めない。本人に1問ずつ聞く。リポジトリで調べられる事実は先に調べ、選択肢として示す。本人が「わからない」と答えたものだけ、本人の判断で消す。本人が覚えていない事実を前提にした表現（「記録した」「説明した」など）は書かない。質問は、選択肢の画面よりチャットで1問ずつ聞く。

## 打ち出し方（2026-10-22 本人が決定）

- 像は「AI で作る速さを、ビジネス側の判断の速さに変えられるエンジニア」。次の3本の柱で裏付ける。
  1. 動くもので要件を育てる（早く形にして見せ、比較材料を出して判断を進める）
  2. 非エンジニアと技術判断をつなぐ（技術の判断をビジネスの言葉で説明して合意する）
  3. AI に任せても事故が起きない状態を作る（ガードレール・品質ゲートの成果は、この柱として言い換える）
- 各案件は「相手と課題 → 自分の働きかけ → 結果 → 技術」の順に書く。相手は役割（非エンジニアの PM、営業など）で書く。
- 誇張しない。単独で主導していない折衝は「同席」と書く。
- 経歴の約半分を占める動画配信の案件は要約しない。ページの上限を超えても、削る候補に入れない。残す数値と削った項目の判断は `docs/cv-update-log.md` の記録に合わせる。
