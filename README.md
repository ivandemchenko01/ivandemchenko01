<img src="./wave.svg" width="100%" alt="Ivan Demchenko — Full-stack engineer" />

I’m the [solo founder of MeetWave](https://meetwave.io/about). It records calls on your computer without a bot joining the meeting. Ask **“What did we promise the client?”** and you can [jump from each answer to the moment someone said it](https://meetwave.io/features/chat-with-meeting-notes).

I’ve been building MeetWave since 2025, from the Windows app and Chrome extension to the speech API. I also answer the support emails.

**Stack** &nbsp; TypeScript · Node.js · React · .NET · AWS

[Try MeetWave](https://meetwave.io/?ref=github) · [API docs](https://developers.meetwave.io/docs/transcriptions) · [LinkedIn](https://www.linkedin.com/in/ivan-demchenko-3299711b3/) · [Email me](mailto:ivan.demchenko.dev@gmail.com)

### Live transcription on unreliable Wi-Fi

People keep talking when the connection drops. I built the [JavaScript and Python SDKs](https://developers.meetwave.io/docs/streaming-sdk) to buffer up to **two minutes of audio** and resend it when the connection returns.

<details>
<summary>What happens if the connection drops mid-sentence?</summary>

Imagine a laptop switching from office Wi-Fi to a hotspot during a call. The microphone keeps feeding the SDK while it reconnects. The client holds on to audio the server hasn’t confirmed storing yet.

For recoverable disconnects, the SDK makes up to six attempts, spacing them 0.5 to 8 seconds apart. When the session resumes, the client resends the buffered audio. An app listening for `final` events won’t receive the same completed phrase twice.

</details>

### Syncing meeting notes with Obsidian

If you check off a task in Obsidian, the next sync should **keep it checked**. My [open-source TypeScript plugin](https://github.com/meet-wave/meetwave-obsidian) also finds a note after you move or rename it.

<details>
<summary>How the plugin handles edits, moves and renames</summary>

The plugin finds the note by its `meetwave_id` and only replaces the text between two markers. Remove either marker and the plugin leaves the whole note alone.

Inside that block, the plugin matches tasks by text and carries over their completion dates. That’s why renaming a file works, but changing the wording of a task can break the match.

[Read the merge logic](https://github.com/meet-wave/meetwave-obsidian/blob/d477c62dcf81395290cf6bd13ba51a051bcfe79d/src/sync/managed.ts#L24-L55) · [See the sync tests](https://github.com/meet-wave/meetwave-obsidian/blob/d477c62dcf81395290cf6bd13ba51a051bcfe79d/src/sync/engine.test.ts#L99-L145) · [View a synced note](https://github.com/meet-wave/meetwave-obsidian/blob/main/docs/screenshots/01-note.png)

</details>
