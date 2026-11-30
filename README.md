# Laconic / Lakonik

A Claude Code output style: **headlines and a short result first, details only on request.**

*Lakonik: Claude Code için çıktı stili. Önce ana başlıklar ve kısa sonuç, ayrıntı yalnızca istenince.*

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

In a side-by-side test on the same question, the reply went from about 250 words to about 110.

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
