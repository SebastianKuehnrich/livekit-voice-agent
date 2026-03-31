# Full-Duplex Voice Agent — LiveKit + Python

Sprach-Agent der zuhoert UND spricht — gleichzeitig. Kein Whisper -> Claude -> TTS Pipeline.
LiveKit Inference buendelt STT + LLM + TTS hinter EINEM API Key.

**Live Demo:** Im Terminal mit `uv run python src/agent.py console`

## Warum Full-Duplex?

```
HALF-DUPLEX (Pipeline):
  Mikrofon -> [Whisper STT] -> Text -> [Claude] -> Text -> [TTS] -> Lautsprecher
  TAUB waehrend der Agent spricht. 1-3 Sekunden Latenz.

FULL-DUPLEX (LiveKit):
  Mikrofon ──> ┐
               ├-> [LiveKit Agent] <-> hoert UND spricht GLEICHZEITIG
  Lautsprecher <- ┘
  ~300ms Latenz. Unterbrechungen werden erkannt.
```

## Vergleich: Drei Architekturen

| | Pipeline (localTTS) | GPT-4o Realtime | Moshi (Kyutai) |
|-|---------------------|-----------------|----------------|
| Architektur | 3 separate Modelle | 1 multimodales Modell | 1 Modell, Dual-Stream |
| Echtes Duplex | Nein | Nein (Unterbrechung) | Ja |
| Latenz | 1-3 Sek | ~300ms | ~200ms |
| Prosodie | Verloren | Erhalten | Erhalten |
| Open Source | Ja | Nein | Ja (Apache 2.0) |
| Reasoning | Bestes (beliebiges LLM) | Sehr gut | Begrenzt (7B) |

## Setup

### Voraussetzungen
- Python 3.11+
- Mikrofon + Lautsprecher
- Internet-Verbindung (LiveKit Cloud)

### Schritt fuer Schritt

```bash
# 1. LiveKit CLI installieren (Windows PowerShell als Admin)
winget install LiveKit.LiveKitCLI

# 2. Account erstellen (kostenlos, keine Kreditkarte, 1000 Min/Monat)
lk cloud auth

# 3. Projekt scaffolden
lk agent init voice-agent --template agent-starter-python
cd voice-agent

# 4. Dependencies installieren
uv sync

# 5. VAD-Modell herunterladen (Voice Activity Detection)
uv run python src/agent.py download-files

# 6. Agent starten und REDEN
uv run python src/agent.py console
```

Falls `uv` nicht installiert: `pip install uv`

## Was passiert technisch?

```
1. Mikrofon nimmt Audio auf
2. VAD (Voice Activity Detection) erkennt: "jemand spricht"
3. Audio wird an LiveKit Inference geschickt
4. STT transkribiert in Echtzeit
5. LLM generiert Antwort (Streaming)
6. TTS synthetisiert die Antwort
7. Audio kommt an Lautsprecher
8. WAEHREND der Agent spricht: VAD lauscht weiter
9. Wenn User unterbricht: Agent stoppt und hoert zu
```

Schritte 3-7 passieren PARALLEL und GESTREAMT — nicht sequentiell.

## Experimente

### Experiment 1: System Prompt (Karriereberater)
Der Agent ist als deutscher AI-Karriereberater konfiguriert.
Fragt ihn: "Ich habe einen Voice Agent mit Whisper, Claude und TTS gebaut.
Wie positioniere ich das auf meinem CV?"

### Experiment 2: Stimme aendern
In `src/agent.py` die TTS-Konfiguration anpassen.

### Experiment 3: Tool hinzufuegen
`get_current_time()` Tool ist integriert — fragt "Wie spaet ist es?"

## Tech Stack
- LiveKit Agents SDK (Python)
- LiveKit Cloud (STT + LLM + TTS)
- Voice Activity Detection (Silero VAD)
- Python 3.11+

## Verwandtes Projekt
- [localTTS](https://github.com/SebastianKuehnrich/localTTS) — Pipeline Voice Agent (Whisper -> Claude -> TTS), deployed auf Railway

## Ressourcen

| Thema | Link |
|-------|------|
| LiveKit Agents Docs | https://docs.livekit.io/agents/ |
| LiveKit Voice AI Quickstart | https://docs.livekit.io/agents/start/voice-ai-quickstart/ |
| Moshi (True Full-Duplex) | https://github.com/kyutai-labs/moshi |
| GPT-4o Realtime API | https://platform.openai.com/docs/guides/realtime |
