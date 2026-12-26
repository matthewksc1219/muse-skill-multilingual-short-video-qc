# 多語言短片驗收 Multilingual Short Video QC

多語言短片逐句驗證旁白語言、讀音口音語速、字幕、影音同步、畫面穩定同平台安全區。

## 用途
俾 AI 助手用嘅 Skill（`SKILL.md`）：助手出多語言短片前逐句驗旁白、字幕、同步同畫面，唔信標示信人耳。

## 適用場景
- 同一條片出廣東話／普通話／英文版。
- 兒童版慢速女聲、成人版正常語速分版製作。

## 點裝
1. 將 `SKILL.md`（同 `skill.yaml`）複製到你助手嘅 custom-skills 目錄下新資料夾，例如 `custom-skills/multilingual_short_video_qc/`。
2. 重新載入助手，確認技能清單搵到。
3. 唔需要額外 API Key；涉及第三方服務會先問你。

> 唔同平台技能目錄位置可能唔同，請跟平台文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「逐句聽呢條片係咪真廣東話，邊句讀音錯列出嚟。」
- "QC these language versions sentence by sentence for voice, subtitles and sync."

## 限制同安全邊界
- 未人耳終驗標未驗；公開上載按批准範圍，唔估讀音唔估數據。

## 授權
MIT，見 [LICENSE](LICENSE)。本地原創通用版，內容自行撰寫。

---

# 多語言短片驗收 Multilingual Short Video QC (English)

Sentence-by-sentence QC for multilingual short videos: narration language, pronunciation, pace, subtitles, sync and safe areas.

## What it is
An agent skill (`SKILL.md`) that guides an AI assistant through this workflow with explicit guardrails: follow the user's language, get approval before publishing, contacting others, paying, or irreversible actions, and mark unavailable data as not obtained instead of guessing.

## Install
Copy `SKILL.md` (and `skill.yaml`) into a new folder under your assistant's custom-skills directory, e.g. `custom-skills/multilingual_short_video_qc/`, then reload and confirm the skill is listed. No extra API key is required; third-party services are only used with your approval. Skill directory locations vary by platform; follow your platform docs.

## Example prompts
- 「逐句聽呢條片係咪真廣東話，邊句讀音錯列出嚟。」
- "QC these language versions sentence by sentence for voice, subtitles and sync."

## Limits
- Publishing, outreach, payments and irreversible actions need per-case approval.
- Unverified items are labelled as such; missing data is never invented.

## Licence
MIT, see [LICENSE](LICENSE). Original generic edition, written from scratch.
