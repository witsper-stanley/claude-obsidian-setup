# claude-obsidian 一鍵安裝包

> 一份**自成一檔**的安裝指示。把這份 README 丟給你電腦上的 **Claude Code**，說「**讀這份，照步驟把整套裝好，過程中該問我的再問**」，就會在你的機器裝好一套乾淨的 [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) 知識庫系統。
>
> **特點**：空白 vault（你自己往裡長知識）、移除會產生 API 費用的選用功能、修好 Windows/Git Bash 跨平台問題、預設好結構與外掛。**無任何個人內容**。

---

## 0. 給執行的 Claude Code 的總則

- 目標 = 建一套乾淨、**空白**的 claude-obsidian「Compound Vault」系統。
- 每個會失敗的步驟都設失敗路徑、跑完做驗證；動檔案前先說明你要做什麼。
- 平台自適應：Windows 用 Git Bash 跑 bash；Mac 用 zsh/bash。

## 1. 先決條件

```bash
bash --version        # 需 4+（Windows 用 Git Bash）
git --version
python --version || python3 --version   # 需 3.10+
node --version
claude --version      # Claude Code CLI
```
- **Obsidian** 先裝好（GUI）：https://obsidian.md/download
- **Windows**：設一次 UTF-8（避免 Python 在 cp1252 印非 ASCII 崩潰）：`setx PYTHONUTF8 1`（設完開新終端機）。Mac 不用。

## 2. 建立 vault（clone claude-obsidian 當 vault）

選一個位置（例 `~/knowledge-vault`，**別放雲端同步資料夾**），設為 `VAULT`：

```bash
VAULT="$HOME/knowledge-vault"          # 可改
git clone https://github.com/AgriciDaniel/claude-obsidian "$VAULT"
cd "$VAULT"
rm -rf .git && git init -b main        # 改成你自己的 git repo（與上游脫鉤）
bash bin/setup-vault.sh                # 建資料夾、寫 Obsidian 設定、下載 Excalidraw
```

## 3. 安裝 Claude Code plugin

```bash
cd "$(dirname "$VAULT")"
claude plugin marketplace add AgriciDaniel/claude-obsidian   # $schema 警告可忽略
claude plugin install claude-obsidian@agricidaniel-claude-obsidian
claude plugin list      # 確認 enabled
```

## 4.（選用）移除會產生 API 費用的功能

hybrid/contextual retrieval 會呼叫 Anthropic API（需你的 API key、按用量計費）。若不想用，從 **vault** 與 **plugin cache** 兩處移除整條 pipeline（DragonScale 的 boundary/tiling 免費、保留）：

```bash
CACHE=$(ls -d "$HOME/.claude/plugins/cache/agricidaniel-claude-obsidian/claude-obsidian/"*/ | head -1)
for ROOT in "$VAULT" "$CACHE"; do
  rm -rf "$ROOT/skills/wiki-retrieve" "$ROOT/bin/setup-retrieve.sh" \
         "$ROOT/scripts/contextual-prefix.py" "$ROOT/scripts/bm25-index.py" \
         "$ROOT/scripts/rerank.py" "$ROOT/scripts/retrieve.py" \
         "$ROOT/scripts/benchmark-runner.py" "$ROOT/scripts/baseline-v16.py" \
         "$ROOT/tests/test_bm25_index.py" "$ROOT/tests/test_retrieve.py" \
         "$ROOT/tests/test_contextual_prefix.py" "$ROOT/scripts/__pycache__" 2>/dev/null
done
```

## 5. 跨平台修補（Windows/Git Bash 必要；Mac 不影響）

claude-obsidian 原生給 Mac/Linux；Windows 會壞兩處。請 Claude Code **讀實際檔案後套用**（描述意圖、按當前版本正確改）：

1. **`flock` 在 Git Bash 不存在** → `scripts/wiki-lock.sh` 的 `with_meta_lock` 與 `scripts/allocate-address.sh` 的鎖：偵測 `command -v flock`，**沒有就退化為原子 `mkdir` 自旋鎖 + 逾時視為崩潰殘留接手**（持有次秒級，單寫者桌機安全）。
2. **`fcntl` 是 Unix 專屬** → `scripts/tiling-check.py` 的 `import fcntl` 包成 `try/except ModuleNotFoundError` 提供 no-op shim（`LOCK_EX/LOCK_UN/LOCK_NB=0`、`flock()` no-op）。
3. plugin cache（`$CACHE/scripts/`）同樣兩檔也改，或用 vault 改好的覆蓋。

驗證：
```bash
cd "$VAULT" && bash scripts/wiki-lock.sh acquire wiki/_t.md && bash scripts/wiki-lock.sh release wiki/_t.md && echo "✓ lock OK"
python scripts/wiki-mode.py route concept "Test" && echo "✓ mode OK"
```

## 6. 方法論模式 + 關掉自動 commit

```bash
cd "$VAULT"
bash bin/setup-mode.sh --mode generic --no-seed   # 預設 generic；日後想 LYT/PARA/Zettel 再換
printf 'disabled — 手動 commit\n' > .vault-meta/auto-commit.disabled
bash scripts/detect-transport.sh
```

## 7. 社群外掛（Dataview / Templater / Obsidian Git）

```bash
cd "$VAULT/.obsidian/plugins"
inst(){ mkdir -p "$1"; b="https://github.com/$2/releases/latest/download";
  curl -sSLf "$b/manifest.json" -o "$1/manifest.json" && curl -sSLf "$b/main.js" -o "$1/main.js";
  curl -sSLf "$b/styles.css" -o "$1/styles.css" 2>/dev/null; echo "✓ $1"; }
inst dataview blacksmithgu/obsidian-dataview
inst templater-obsidian SilentVoid13/Templater
inst obsidian-git Vinzent03/obsidian-git
```
再把 `dataview`、`templater-obsidian`、`obsidian-git` 加進 `.obsidian/community-plugins.json` 陣列（保留原有 excalidraw/banners/calendar/thino）。

## 8.（建議）兩條好習慣

- **distill 輸出**：用 `distill-chat` 蒸餾時——短 title 當檔名、長宣告句放 H1、同對話用同一 `source`、frontmatter 補 `type/related`——ingest 零善後。
- **AI 產出入庫閘**：AI 自動研究/草稿**不直接寫進 `wiki/`**，先進 `_review/` 待人審；`wiki/` 只放本人 distill→ingest 或本人已審的內容（把 `_review/` 加進 `.gitignore`）。

## 9. 首次提交 + 驗證

```bash
cd "$VAULT" && git add -A && git commit -m "chore: claude-obsidian 系統初始化（空 vault）"
# 要私有備份：自己在 GitHub 建 private repo → git remote add origin <url> && git push -u origin main
```

## 10. 開始用

1. Obsidian → Open folder as vault → 選 `knowledge-vault`；啟用社群外掛按確認。
2. Claude Code 打 `/wiki` 起手；蒸餾的 `.md` 丟 `inbox/`，說「ingest」。
3. 問問題用 query；每 10–15 則「lint the wiki」健檢。
4. 開工 `git pull`、收工 `git push`（auto-commit 已關，手動）。

---

致謝：底層為 AgriciDaniel 的 [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian)（MIT），本 repo 只是一份偏好設定好的安裝指示。
