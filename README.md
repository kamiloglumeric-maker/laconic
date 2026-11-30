# Laconic / Lakonik

A Claude Code output style: **headlines and a short result first, details only on request.**

*Lakonik: Claude Code için çıktı stili. Önce ana başlıklar ve kısa sonuç, ayrıntı yalnızca istenince.*

**Q:** *"Do you re-read all your earlier replies on every turn as the conversation grows?"*

**Laconic answer (~110 words, was ~250):**

> **Yes.** Every new message sends the whole conversation back to me: your questions, my replies, files I read, tool output.
>
> **1. Why?** I keep no memory between messages; re-reading is how I remember.
>
> **2. Cost to you:** more cost, faster limits, slower replies. Very long conversations get auto-summarized and details can be lost.
>
> **3. Fix:** don't write unneeded text, use a new session per task, run `/compact` when it gets long.
>
> Want details? Say "open 2".

<details>
<summary>Default answer (~250 words)</summary>

> Yes, that's right.
> **How it works:** I don't remember earlier messages. With each new message the whole conversation is sent to me from the start: your questions, my answers, files I read and tool output. I re-process all of it before replying. So every long answer I write becomes part of the load re-read on every later message.
> **What softens it:** The system uses caching. The unchanged older part is processed cheaper and faster on later messages. Still, it is not free, and the space it takes does not shrink.
> **When the conversation gets long:** Context has a limit. Near it, older parts are summarized automatically. Summaries can lose details; an old measurement or decision may be forgotten. The bigger load is usually large tool output rather than my long answers: DWG/Excel reads, screenshots, long lists.
> **What you can do in practice:** 1. Ask for short answers; I can save that as a permanent rule. 2. New task, new session. 3. Have important decisions saved to memory so they survive summarization.
> Shall I save the short-answer rule to memory?

</details>

[English](#english) · [Türkçe](#türkçe)

---

## English

### Why

Claude re-processes the whole conversation on every turn: your messages, its replies, and all tool output. Prompt caching makes the repeated part cheaper, but not free. Long replies cost more, use up limits faster, slow responses, and bring auto-summarization sooner, which can lose details.

Formatting tricks don't help. Bold or small text is visual only, and every character is still re-read. The only fix is not writing unneeded text in the first place.

### What it does

- Numbered main headings, each with a one- or two-sentence result.
- Details are written only when you ask ("open 2").
- Warnings, critical numbers, decision questions and important caveats are **never** cut.
- Heavy reads go to subagents, and long script output goes to files, so only summaries enter the conversation.

### Install

1. Copy `output-styles/laconic.md` to `~/.claude/output-styles/` (all projects) or `.claude/output-styles/` (one project).
2. In Claude Code, run `/output-style` and pick **Laconic**, or add `"outputStyle": "Laconic"` to your settings.

### Tips

- Start a new session for each new task.
- Run `/compact` when a conversation gets long. You can say what to keep: `/compact keep measurements and decisions`.

---

## Türkçe

### Neden

Claude her mesajda konuşmanın tamamını baştan işler: sizin mesajlarınızı, kendi yanıtlarını ve bütün araç çıktılarını. Önbellek tekrarlanan kısmı ucuzlatır ama bedava yapmaz. Uzun yanıtlar maliyeti artırır, limiti çabuk doldurur, yanıtları yavaşlatır ve otomatik özetlemeyi öne çeker. Özetlemede ayrıntılar kaybolabilir.

Biçimlendirme işe yaramaz. Kalın ya da küçük yazı yalnızca görünüştür, her karakter yine de yeniden okunur. Tek çare gereksiz metni hiç yazmamaktır.

### Ne yapar

- Numaralı ana başlıklar ve her birinin altında bir iki cümlelik sonuç yazar.
- Ayrıntıyı yalnızca siz isteyince yazar ("2'yi aç").
- Uyarılar, kritik sayılar, karar soruları ve önemli çekinceler **asla** kısaltılmaz.
- Ağır okumaları alt ajana verir. Uzun betik çıktılarını dosyaya yazdırır, konuşmaya yalnızca özet girer.

Aynı soruyla yapılan karşılaştırmada yanıt yaklaşık 250 kelimeden 110 kelimeye indi.

### Kurulum

1. `output-styles/laconic.md` dosyasını `~/.claude/output-styles/` (tüm projeler) ya da `.claude/output-styles/` (tek proje) klasörüne kopyalayın.
2. Claude Code'da `/output-style` yazıp **Laconic** stilini seçin ya da ayarlara `"outputStyle": "Laconic"` ekleyin.

### İpuçları

- Her yeni iş için yeni oturum açın.
- Konuşma uzayınca `/compact` yazın. Neyin korunacağını da belirtebilirsiniz: `/compact ölçüleri ve kararları koru`.

---

License: MIT
