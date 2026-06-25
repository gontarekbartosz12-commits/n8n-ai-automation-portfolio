# n8n AI Automation — Portfolio

Trzy gotowe, działające automatyzacje AI zbudowane w **n8n**, pokazujące trzy różne archetypy pracy „AI Automation / Agent Engineer": **czat**, **głos** i **autonomiczny pipeline**.

> **EN (TL;DR for recruiters):** Three production-ready n8n automations demonstrating distinct AI-automation patterns — a conversational booking agent (chat), a voice-agent backend (ElevenLabs → calendar), and a fully autonomous lead-qualification pipeline (LLM scoring → CRM + email). Built with n8n, OpenAI (GPT-5), LangChain nodes (AI Agent + structured output parser), Google Calendar, Gmail and n8n Data Tables. Workflow JSONs are importable; credentials are referenced, never included.

**Autor:** Bartosz Gontarek — AI Automation & Agent Engineer · [STRONEVO](https://stronevo.pl)

---

## 📦 Co jest w repo

```
workflows/
  01-chatbot-salon-fryzjerski.json      # Czat: agent-recepcjonistka + Google Calendar
  02-sekretarka-glosowa-elevenlabs.json # Głos: webhook dla ElevenLabs → Google Calendar
  03-ai-lead-engine.json                # Pipeline: lead → AI scoring → CRM + 2× e-mail
widget/
  salon-chat-widget.html                # Osadzalny widget czatu (@n8n/chat) + demo
docs/
  lead-engine-architecture.svg          # Diagram architektury #3
```

---

## 1) 💬 Chatbot rezerwacji — Salon fryzjerski

Konwersacyjny **AI Agent** (recepcjonistka) osadzalny na stronie jako widget.

- **Chat Trigger** (publiczny, streaming) → **AI Agent** (OpenAI GPT-5-mini) + **pamięć rozmowy**
- Wgrana wiedza: usługi, ceny, czasy trwania, godziny otwarcia (Europe/Warsaw)
- 2 narzędzia **Google Calendar**: sprawdzanie wolnych terminów + tworzenie wizyty
- Bot dopytuje tylko o brakujące dane i **sam zapisuje wizytę** w kalendarzu

**Osadzenie na stronie** — wklej przed `</body>` (pełny przykład w `widget/salon-chat-widget.html`):

```html
<link href="https://cdn.jsdelivr.net/npm/@n8n/chat/dist/style.css" rel="stylesheet" />
<script type="module">
  import { createChat } from 'https://cdn.jsdelivr.net/npm/@n8n/chat/dist/chat.bundle.es.js';
  createChat({
    webhookUrl: 'https://<TWOJA-INSTANCJA-n8n>/webhook/<WEBHOOK-ID>/chat',
    mode: 'window'
  });
</script>
```

**Co pokazuje:** agent konwersacyjny z narzędziami (function calling), pamięć kontekstu, deterministyczna logika rezerwacji.

---

## 2) ☎️ Sekretarka głosowa (ElevenLabs)

Backend w n8n dla **głosowego agenta ElevenLabs** — agent dzwoni/rozmawia, a webhook rezerwuje wizytę.

- **Webhook** odbiera `{ name, service, start, phone }`
- **Code node** liczy koniec wizyty z czasu trwania usługi i buduje opis
- **Google Calendar**: sprawdzenie dostępności → **IF** (wolne?) → utworzenie wizyty
- **Respond to Webhook** odsyła agentowi komunikat „zarezerwowano / zajęte"

**Co pokazuje:** integracja głos↔backend, walidacja i transformacja danych, rozgałęzienie warunkowe, kontrakt odpowiedzi dla zewnętrznego agenta.

---

## 3) 🎯 AI Lead Engine — autonomiczna kwalifikacja leadów

Zgłoszenie z formularza → w ~5 s system **ocenia, zapisuje, powiadamia i odpowiada**. Zero człowieka w pętli.

![Architektura AI Lead Engine](docs/lead-engine-architecture.svg)

- **Webhook** (formularz) → **Set** (normalizacja payloadu)
- **AI Agent** (GPT-5-mini) + **Structured Output Parser** → czysty JSON:
  `score 0-100`, `kategoria` (gorący/ciepły/zimny), `intencja`, `usluga`, `podsumowanie`, gotowa `odpowiedź do klienta`, `uzasadnienie`
- **Fan-out** (równolegle): zapis do **CRM** (natywna Data Table n8n) + **e-mail alert** do właściciela + **spersonalizowana odpowiedź e-mail** do klienta + **odpowiedź na formularz**
- `onError: continue` na e-mailach — jeden błąd nie wywala reszty

**Test (live):** gorący lead → score **85/100**, wiersz w CRM, oba maile wysłane, w 22 s.

**Co pokazuje:** structured output (walidowany JSON), decyzyjny routing, persystencja danych, multi-channel fan-out, generowanie treści — czyli pełny „set-and-forget" pipeline agentowy.

---

## 🛠️ Stack

`n8n` · `OpenAI GPT-5 (gpt-5-mini)` · LangChain nodes (`AI Agent`, `OpenAI Chat Model`, `Structured Output Parser`, `Memory`) · `Google Calendar` · `Gmail` · `n8n Data Tables` · `@n8n/chat` (widget) · `ElevenLabs Conversational AI` (głos).

## ▶️ Import i uruchomienie

1. W n8n: **Workflows → Import from File** → wybierz plik z `workflows/`.
2. Podłącz własne **credentials** (OpenAI, Google Calendar, Gmail) — w plikach są tylko referencje, **bez sekretów**.
3. W #3 ustaw własną **Data Table** (pole `dataTableId` ma placeholder `REPLACE_WITH_YOUR_DATATABLE_ID`) i swój adres e-mail w węźle „Alert do wlasciciela".
4. **Publish** workflow, by webhooki działały produkcyjnie.

## 🔒 Bezpieczeństwo

Pliki JSON zawierają wyłącznie strukturę workflowów i referencje do poświadczeń — **żadnych kluczy API, tokenów ani sekretów**. Dane osobowe (adresy e-mail) zastąpiono placeholderami.
