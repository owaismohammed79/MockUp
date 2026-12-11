### ARCHITECTURE

```mermaid
flowchart TD
    subgraph Setup
        A["SetupPage.begin: build FormData"] --> B["sessionApi.createSession: POST /sessions"]
        B --> C["sessions.py: validate setup, parse resume, create session"]
        C --> D["session_store.public_view: return session ID & public view"]
        D --> E["Navigate to /interview/:id"]
    end

    subgraph Interview
        E --> F["InterviewPage: GET /sessions/:id"]
        F --> G["sessions.py: read_session -> public_view"]
        G --> H["useInterview -> createSessionController (WS, recorder, VAD)"]
        H --> I["interview_session.py: accept WS & send session state"]
        I --> J["asyncio.create_task(run_ai_turn, purpose='open')"]
        I --> K["Receive loop: wait for WS message"]
        K --> L{"Message type?"}
        L -- "bytes (audio)" --> M["Append chunk to audio_chunks"]
        M --> K
        L -- "text: barge_in" --> N["Cancel ai_turn_task & clear audio_chunks"]
        N --> K
        L -- "text: time_up" --> O["Set closing=True; run_ai_turn('wrap') if idle"]
        L -- "text: stop" --> P["Cancel ai_turn_task, end session, send session_ended"]
        L -- "text: end" --> Q["Join audio_chunks -> VAD & Whisper via asyncio.to_thread"]
        Q -- "no speech" --> R["Send no_speech"]
        R --> K
        Q -- "transcript" --> S["Save user turn, send transcript, pick 'next' or 'wrap'"]
        S --> T["Cancel prior task & create_task(run_ai_turn)"]
    end

    subgraph AI_Turn["AI Turn Pipeline (turn_pipeline.py)"]
        J --> U["run_ai_turn(ws, session, purpose)"]
        O --> U
        T --> U
        U --> V["Build system_prompt(session, purpose); if 'open', append 'Begin the interview now.'"]
        V --> W["Stream LLM tokens (llm_text) & push sentences to producer-consumer TTS queue"]
        W --> X["tts_consumer: synthesize_and_send audio bytes over WS"]
        X --> Y["Save assistant turn, increment questions_asked, send ai_turn_complete"]
        Y -- "purpose == 'wrap'" --> Z["Mark session ended & send session_ended"]
        Y -- "otherwise" --> K
    end
```

- Why is `run_ai_turn` started with `asyncio.create_task` instead of being awaited directly?

If awaited, then it would block the this WebSocket's own while True receive loop. While the AI is streaming tokens and TTS audio, the server couldn't read incoming messages from that client, so barge_in and stop wouldn't work until the AI finished speaking. create_task lets the receive loop keep listening and call ai_turn_task.cancel().

- What happens if the user disconnects mid-turn? Is the session lost, given that `session_store` lives in memory?

When the client disconnects, websocket.receive() raises WebSocketDisconnect, and the finally: block calls ai_turn_task.cancel(). Inside run_ai_turn, CancelledError cancels tts_consumer, drains the TTS queue, and saves whatever partial text was already spoken to session.turns. The session is not lost on a disconnect — it stays in the in-memory session_store dict so a reconnect to the same session_id still finds it. It is lost on a server restart or crash, because it only lives in memory.

- What message types go over the socket, and which side sends each one?

The message types over the socket are of types bytes, text:end, text:stop, text:time_up, text:barge_in. These are from client --> server. The ones from server-->client are bytes and JSON `session`, `transcript`, `no_speech`, `llm_text`, `ai_turn_complete`, `session_ended` and `error`
