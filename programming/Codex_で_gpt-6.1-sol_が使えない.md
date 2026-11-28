---
tags: [プログラミング, Codex]
aliases: [gpt-6.1-sol, GPT-6.1 Sol, model_not_in_accessible_catalog, Codex の model_not_found]
related:
  - "[[Zed から Codex を使う]]"
  - "[[CodexのGitコミット承認を減らす]]"
確認日: 2026-11-27
---
# Codex で gpt-6.1-sol が使えない

## 起きたこと（2026-11-27、この Mac）

Codex CLI 0.157.1 で、モデルを `gpt-6.1-sol` にして話しかけると、次のエラーが返った。

```text
{"type":"error","status":400,"error":{"type":"invalid_request_error",
 "message":"The 'gpt-6.1-sol' model is not supported when using Codex with a ChatGPT account.",
 "code":"model_not_found","subreason":"model_not_in_accessible_catalog"}}
```

- ChatGPT のアカウントでサインインして使っている。
- `/model` で `gpt-6-sol`（medium）に切り替えると、ふつうに応答した。
- いまの `~/.codex/config.toml` は `model = "gpt-6-sol"`、`model_reasoning_effort = "medium"` になっている。
- 起動画面には、新しい版（0.172.0）が出ているという案内があった。

## エラーの意味

`model_not_in_accessible_catalog` は、「このアカウントで使えるモデルの一覧に、そのモデルが入っていない」という意味である。モデル名の打ち間違いではなく、サーバー側がこのアカウントと CLI の組み合わせに対して `gpt-6.1-sol` を出していない。

## 原因の候補（未確定）

OpenAI の公式な説明は見つからなかった。同じエラーの報告は GitHub に多く、原因として次の 2 つが挙がっている。どちらが当てはまるかは、まだ確かめていない。

1. **CLI の版が関係する。**
   - CLI を新しい版に替えると、モデルの一覧に出てきたという報告がある。[openai/codex #49464](https://github.com/openai/codex/issues/49464)
   - CLI が名乗る版を変えただけで使えるようになった、という報告もある。[decolua/9router #4471](https://github.com/decolua/9router/issues/4471)
   - 一方で、0.163.0 から 0.167.2 のどの版でも、Pro のアカウントで拒否されたという報告もある。版を上げれば必ず直る、とは言えない。[openai/codex #60970](https://github.com/openai/codex/issues/60970)
2. **アカウントの種類で使えるモデルが決まる。**
   - 利用者による原因の調査では、サーバー側でアカウントの種類ごとに制限している、と結論している。[luoluoluo22/chatgpt-codex-gpt-6.1-troubleshooting](https://github.com/luoluoluo22/chatgpt-codex-gpt-6.1-troubleshooting)
   - エラーがアカウントの資格を説明していない、という報告も出ている。[openai/codex #49396](https://github.com/openai/codex/issues/49396)
   - Plus のアカウントでも、モデルの一覧に入らず同じ 400 が返ったという報告がある。[openai/codex #55028](https://github.com/openai/codex/issues/55028)

## 試す順番（提案）

1. `brew upgrade --cask codex` で 0.172.0 に上げて、`codex --version` で版を確かめる。
2. Codex を起動し直し、`/model` の一覧に `gpt-6.1-sol` が出るかを見る。出たら選んで試す。
3. 一覧に出ないか、同じエラーになるなら、このアカウントでは使えない状態と考える。ChatGPT の契約の種類を確かめる。
4. それまでは、動いている `gpt-6-sol` のまま使う。設定はすでにそうなっている。

今回はエラーの記録だけで、CLI の更新や設定の変更はしていない。

## 出典

- [openai/codex #49396：gpt-6.1-sol が ChatGPT のサインインで未対応と出るが、資格の説明がない](https://github.com/openai/codex/issues/49396)
- [openai/codex #49464：VS Code の拡張機能で GPT-6.1 Sol が一覧にない](https://github.com/openai/codex/issues/49464)
- [openai/codex #55028：Windows・Plus・CLI で GPT-6.1 Sol が一覧になく HTTP 400](https://github.com/openai/codex/issues/55028)
- [openai/codex #60970：CLI 0.163.0〜0.167.2 で Pro のアカウントでも拒否](https://github.com/openai/codex/issues/60970)
- [decolua/9router #4471：古い CLI の版を名乗ると拒否される](https://github.com/decolua/9router/issues/4471)
- [luoluoluo22/chatgpt-codex-gpt-6.1-troubleshooting：利用者による原因の調査](https://github.com/luoluoluo22/chatgpt-codex-gpt-6.1-troubleshooting)
- この Mac の `codex --version`（0.157.1）、`brew info --cask codex`（0.172.0 が出ている）、`~/.codex/config.toml`：2026-11-27 に確認。
- いずれの GitHub の報告も利用者によるもので、OpenAI の公式見解ではない（2026-11-27 確認）。
