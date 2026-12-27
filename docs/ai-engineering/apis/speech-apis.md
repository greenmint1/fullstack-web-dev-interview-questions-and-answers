# Speech APIs (Whisper, TTS, Realtime Voice) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers speech-to-text, text-to-speech and real-time voice APIs. The answers target the OpenAI speech models and endpoints as documented in late 2026, with notes on Deepgram, AssemblyAI, Google, ElevenLabs and the Gemini Live API. Model names and deprecation dates change often, so check the provider docs before you rely on a specific model ID.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is speech-to-text?](#1-what-is-speech-to-text)
- [2: What is text-to-speech?](#2-what-is-text-to-speech)
- [3: What is the OpenAI Realtime API?](#3-what-is-the-openai-realtime-api)
- [4: What is Whisper?](#4-what-is-whisper)
- [5: What is the main endpoint for speech-to-text in the OpenAI API?](#5-what-is-the-main-endpoint-for-speech-to-text-in-the-openai-api)
- [6: How do you transcribe a local audio file with the OpenAI Node.js SDK?](#6-how-do-you-transcribe-a-local-audio-file-with-the-openai-nodejs-sdk)
- [7: What audio formats does the OpenAI transcription endpoint accept?](#7-what-audio-formats-does-the-openai-transcription-endpoint-accept)
- [8: What is the file size limit for a single OpenAI transcription request?](#8-what-is-the-file-size-limit-for-a-single-openai-transcription-request)
- [9: What does the response_format parameter do in the transcription endpoint?](#9-what-does-the-response_format-parameter-do-in-the-transcription-endpoint)
- [10: How do the current OpenAI transcription models differ from the legacy whisper-1 model?](#10-how-do-the-current-openai-transcription-models-differ-from-the-legacy-whisper-1-model)
- [11: What is the text-to-speech endpoint in the OpenAI API?](#11-what-is-the-text-to-speech-endpoint-in-the-openai-api)
- [12: Which voices does OpenAI's TTS API offer?](#12-which-voices-does-openais-tts-api-offer)
- [13: How do you generate speech and save it to a file with the OpenAI Node.js SDK?](#13-how-do-you-generate-speech-and-save-it-to-a-file-with-the-openai-nodejs-sdk)
- [14: Which audio formats can the OpenAI TTS endpoint return?](#14-which-audio-formats-can-the-openai-tts-endpoint-return)
- [15: What is a sample rate?](#15-what-is-a-sample-rate)
- [16: What is bit depth in audio?](#16-what-is-bit-depth-in-audio)
- [17: What is mono versus stereo audio, and which one do speech APIs usually want?](#17-what-is-mono-versus-stereo-audio-and-which-one-do-speech-apis-usually-want)
- [18: What is PCM audio?](#18-what-is-pcm-audio)
- [19: What are g711 audio formats in the Realtime API?](#19-what-are-g711-audio-formats-in-the-realtime-api)
- [20: What is streaming in a speech API?](#20-what-is-streaming-in-a-speech-api)
- [21: What is the difference between batch and streaming transcription?](#21-what-is-the-difference-between-batch-and-streaming-transcription)
- [22: What is an interim result in streaming speech-to-text?](#22-what-is-an-interim-result-in-streaming-speech-to-text)
- [23: What is diarization?](#23-what-is-diarization)
- [24: What are timestamps in a transcript?](#24-what-are-timestamps-in-a-transcript)
- [25: What is a WebSocket connection?](#25-what-is-a-websocket-connection)
- [26: What is ElevenLabs?](#26-what-is-elevenlabs)
- [27: What is Deepgram?](#27-what-is-deepgram)
- [28: What is AssemblyAI?](#28-what-is-assemblyai)
- [29: What is Google Cloud Speech-to-Text?](#29-what-is-google-cloud-speech-to-text)
- [30: What is the Gemini Live API?](#30-what-is-the-gemini-live-api)
- [31: What sample rate does the Gemini Live API expect for input audio?](#31-what-sample-rate-does-the-gemini-live-api-expect-for-input-audio)
- [32: How do you tell a speech API what audio format you are sending?](#32-how-do-you-tell-a-speech-api-what-audio-format-you-are-sending)
- [33: What is the Realtime API session?](#33-what-is-the-realtime-api-session)
- [34: Which WebSocket URL do you use for the OpenAI Realtime API?](#34-which-websocket-url-do-you-use-for-the-openai-realtime-api)
- [35: What is WebRTC, and why does the Realtime API support it?](#35-what-is-webrtc-and-why-does-the-realtime-api-support-it)
- [36: What is an ephemeral client secret?](#36-what-is-an-ephemeral-client-secret)
- [37: Why should you never put your OpenAI API key in browser code?](#37-why-should-you-never-put-your-openai-api-key-in-browser-code)
- [38: What is voice activity detection (VAD)?](#38-what-is-voice-activity-detection-vad)
- [39: What is the server_vad turn detection mode?](#39-what-is-the-server_vad-turn-detection-mode)
- [40: What does the silence_duration_ms setting control?](#40-what-does-the-silence_duration_ms-setting-control)
- [41: What does the prefix_padding_ms setting control?](#41-what-does-the-prefix_padding_ms-setting-control)
- [42: What is the input_audio_buffer.append event?](#42-what-is-the-input_audio_bufferappend-event)
- [43: What does response.create do in the Realtime API?](#43-what-does-responsecreate-do-in-the-realtime-api)
- [44: What is session.update used for?](#44-what-is-sessionupdate-used-for)
- [45: What is a server event in the Realtime API?](#45-what-is-a-server-event-in-the-realtime-api)
- [46: How do you play audio from a WebSocket Realtime session in Node.js?](#46-how-do-you-play-audio-from-a-websocket-realtime-session-in-nodejs)
- [47: What is the difference between a speech-to-text session and a speech-to-speech session?](#47-what-is-the-difference-between-a-speech-to-text-session-and-a-speech-to-speech-session)
- [48: How do you convert speech to text in a browser with the Web Speech API?](#48-how-do-you-convert-speech-to-text-in-a-browser-with-the-web-speech-api)
- [49: What is the purpose of the language parameter in a transcription request?](#49-what-is-the-purpose-of-the-language-parameter-in-a-transcription-request)
- [50: What is a transcript?](#50-what-is-a-transcript)

### Moderate Questions (51-100)

- [51: How do you stream a text-to-speech response to a browser with the OpenAI SDK?](#51-how-do-you-stream-a-text-to-speech-response-to-a-browser-with-the-openai-sdk)
- [52: How do you pick the best transcription model for a call center recording?](#52-how-do-you-pick-the-best-transcription-model-for-a-call-center-recording)
- [53: What is word error rate (WER)?](#53-what-is-word-error-rate-wer)
- [54: How do you get word-level timestamps from the legacy whisper-1 model?](#54-how-do-you-get-word-level-timestamps-from-the-legacy-whisper-1-model)
- [55: How do you use the prompt parameter in transcription?](#55-how-do-you-use-the-prompt-parameter-in-transcription)
- [56: How do you get a transcript with speaker labels from OpenAI?](#56-how-do-you-get-a-transcript-with-speaker-labels-from-openai)
- [57: Why does diarization need a chunking strategy for long audio?](#57-why-does-diarization-need-a-chunking-strategy-for-long-audio)
- [58: How do you handle an audio file that is too big for one transcription request?](#58-how-do-you-handle-an-audio-file-that-is-too-big-for-one-transcription-request)
- [59: How do you compress audio before a transcription request?](#59-how-do-you-compress-audio-before-a-transcription-request)
- [60: How do you create a streamed transcription with the OpenAI API?](#60-how-do-you-create-a-streamed-transcription-with-the-openai-api)
- [61: How do you read streaming transcription events in Node.js?](#61-how-do-you-read-streaming-transcription-events-in-nodejs)
- [62: What is the difference between a transcription session and a Realtime conversation session?](#62-what-is-the-difference-between-a-transcription-session-and-a-realtime-conversation-session)
- [63: How do you set up a Realtime transcription session over WebSocket?](#63-how-do-you-set-up-a-realtime-transcription-session-over-websocket)
- [64: How do you choose an audio format for the Realtime API?](#64-how-do-you-choose-an-audio-format-for-the-realtime-api)
- [65: What is the cost of speech-to-text versus TTS in general?](#65-what-is-the-cost-of-speech-to-text-versus-tts-in-general)
- [66: What affects latency in a voice assistant?](#66-what-affects-latency-in-a-voice-assistant)
- [67: How do you measure time to first audio for a TTS response?](#67-how-do-you-measure-time-to-first-audio-for-a-tts-response)
- [68: What does "barge-in" mean in a voice conversation?](#68-what-does-barge-in-mean-in-a-voice-conversation)
- [69: How do you handle a user interruption in the Realtime API?](#69-how-do-you-handle-a-user-interruption-in-the-realtime-api)
- [70: How do you send text into an active Realtime session?](#70-how-do-you-send-text-into-an-active-realtime-session)
- [71: What is a function call in a Realtime session?](#71-what-is-a-function-call-in-a-realtime-session)
- [72: How do you give a voice assistant custom instructions?](#72-how-do-you-give-a-voice-assistant-custom-instructions)
- [73: How do you pick a voice for a Realtime session?](#73-how-do-you-pick-a-voice-for-a-realtime-session)
- [74: What is a speaking speed setting, and where do you set it in OpenAI TTS?](#74-what-is-a-speaking-speed-setting-and-where-do-you-set-it-in-openai-tts)
- [75: How do you use the instructions parameter in OpenAI TTS?](#75-how-do-you-use-the-instructions-parameter-in-openai-tts)
- [76: How do you connect to Deepgram's live transcription WebSocket?](#76-how-do-you-connect-to-deepgrams-live-transcription-websocket)
- [77: How do you send audio to AssemblyAI's streaming API?](#77-how-do-you-send-audio-to-assemblyais-streaming-api)
- [78: What is an end-of-turn event?](#78-what-is-an-end-of-turn-event)
- [79: What is endpointing?](#79-what-is-endpointing)
- [80: How do you add speaker labels to an AssemblyAI streaming session?](#80-how-do-you-add-speaker-labels-to-an-assemblyai-streaming-session)
- [81: How do you compare speech providers for a voice app?](#81-how-do-you-compare-speech-providers-for-a-voice-app)
- [82: What is custom vocabulary or keyword boosting?](#82-what-is-custom-vocabulary-or-keyword-boosting)
- [83: What is the difference between a sync and an async transcription in Google Cloud Speech-to-Text?](#83-what-is-the-difference-between-a-sync-and-an-async-transcription-in-google-cloud-speech-to-text)
- [84: How do you get a transcript from a Deepgram pre-recorded file request?](#84-how-do-you-get-a-transcript-from-a-deepgram-pre-recorded-file-request)
- [85: How do you send ElevenLabs text to speech from Node.js?](#85-how-do-you-send-elevenlabs-text-to-speech-from-nodejs)
- [86: What is the difference between streaming TTS and a complete-file TTS request?](#86-what-is-the-difference-between-streaming-tts-and-a-complete-file-tts-request)
- [87: How do you stream input text to a TTS WebSocket?](#87-how-do-you-stream-input-text-to-a-tts-websocket)
- [88: Why might a TTS stream sound choppy at the start of a sentence?](#88-why-might-a-tts-stream-sound-choppy-at-the-start-of-a-sentence)
- [89: How do you choose an audio output format for a telephone app?](#89-how-do-you-choose-an-audio-output-format-for-a-telephone-app)
- [90: How do you protect the privacy of voice recordings sent to a speech API?](#90-how-do-you-protect-the-privacy-of-voice-recordings-sent-to-a-speech-api)
- [91: What is an audio buffer, and why does it matter in real-time speech?](#91-what-is-an-audio-buffer-and-why-does-it-matter-in-real-time-speech)
- [92: How do you detect the end of speech in your own client code?](#92-how-do-you-detect-the-end-of-speech-in-your-own-client-code)
- [93: How do you record microphone audio in a browser for a speech API?](#93-how-do-you-record-microphone-audio-in-a-browser-for-a-speech-api)
- [94: What is the difference between a speech model and a voice agent platform?](#94-what-is-the-difference-between-a-speech-model-and-a-voice-agent-platform)
- [95: How do you test a TTS voice for quality?](#95-how-do-you-test-a-tts-voice-for-quality)
- [96: How do you handle pronunciation of unusual words in TTS?](#96-how-do-you-handle-pronunciation-of-unusual-words-in-tts)
- [97: What is SSML?](#97-what-is-ssml)
- [98: How do you cache TTS audio for repeated phrases?](#98-how-do-you-cache-tts-audio-for-repeated-phrases)
- [99: What is a speech-to-text confidence score?](#99-what-is-a-speech-to-text-confidence-score)
- [100: How do you debug a Realtime session where the assistant never replies?](#100-how-do-you-debug-a-realtime-session-where-the-assistant-never-replies)

### Advanced Questions (101-150)

- [101: How do you design a voice pipeline with separate STT, LLM and TTS stages?](#101-how-do-you-design-a-voice-pipeline-with-separate-stt-llm-and-tts-stages)
- [102: What are the trade-offs between a cascaded pipeline and a single speech-to-speech model?](#102-what-are-the-trade-offs-between-a-cascaded-pipeline-and-a-single-speech-to-speech-model)
- [103: How do you keep a Realtime session secure in a multi-tenant app?](#103-how-do-you-keep-a-realtime-session-secure-in-a-multi-tenant-app)
- [104: How do you connect a Realtime session to a phone call with SIP?](#104-how-do-you-connect-a-realtime-session-to-a-phone-call-with-sip)
- [105: How does a WebRTC Realtime session start?](#105-how-does-a-webrtc-realtime-session-start)
- [106: Why do Realtime WebRTC sessions use a data channel for events?](#106-why-do-realtime-webrtc-sessions-use-a-data-channel-for-events)
- [107: How do you handle network jitter in a Realtime WebSocket client?](#107-how-do-you-handle-network-jitter-in-a-realtime-websocket-client)
- [108: What is the difference between server-side VAD and semantic VAD?](#108-what-is-the-difference-between-server-side-vad-and-semantic-vad)
- [109: What does the eagerness setting do in semantic VAD?](#109-what-does-the-eagerness-setting-do-in-semantic-vad)
- [110: How do you handle the threshold setting in server VAD?](#110-how-do-you-handle-the-threshold-setting-in-server-vad)
- [111: How do you estimate the cost of a Realtime voice session?](#111-how-do-you-estimate-the-cost-of-a-realtime-voice-session)
- [112: How do you reduce the cost of a speech pipeline?](#112-how-do-you-reduce-the-cost-of-a-speech-pipeline)
- [113: How do you handle audio that arrives out of order in a WebSocket stream?](#113-how-do-you-handle-audio-that-arrives-out-of-order-in-a-websocket-stream)
- [114: How do you deal with a session that drops in the middle of a call?](#114-how-do-you-deal-with-a-session-that-drops-in-the-middle-of-a-call)
- [115: What is the risk of storing raw audio recordings?](#115-what-is-the-risk-of-storing-raw-audio-recordings)
- [116: How do you meet consent rules for recording calls with a speech API?](#116-how-do-you-meet-consent-rules-for-recording-calls-with-a-speech-api)
- [117: What is the difference between zero data retention and normal retention for a speech API?](#117-what-is-the-difference-between-zero-data-retention-and-normal-retention-for-a-speech-api)
- [118: How do you handle personal data in transcripts?](#118-how-do-you-handle-personal-data-in-transcripts)
- [119: How do you evaluate diarization accuracy?](#119-how-do-you-evaluate-diarization-accuracy)
- [120: Why does diarization often fail when speakers talk over each other?](#120-why-does-diarization-often-fail-when-speakers-talk-over-each-other)
- [121: How do you get separate speaker channels for a phone call?](#121-how-do-you-get-separate-speaker-channels-for-a-phone-call)
- [122: How do you align speaker-labeled segments with word timestamps?](#122-how-do-you-align-speaker-labeled-segments-with-word-timestamps)
- [123: What is the effect of sample rate mismatch on speech recognition quality?](#123-what-is-the-effect-of-sample-rate-mismatch-on-speech-recognition-quality)
- [124: How do you resample audio in Node.js?](#124-how-do-you-resample-audio-in-nodejs)
- [125: How do you measure end-to-end latency in a speech pipeline?](#125-how-do-you-measure-end-to-end-latency-in-a-speech-pipeline)
- [126: How do you handle rate limits for a speech API under heavy load?](#126-how-do-you-handle-rate-limits-for-a-speech-api-under-heavy-load)
- [127: How do you retry a failed streaming TTS request safely?](#127-how-do-you-retry-a-failed-streaming-tts-request-safely)
- [128: What is the risk of sending the same audio twice to a speech API?](#128-what-is-the-risk-of-sending-the-same-audio-twice-to-a-speech-api)
- [129: How do you choose between a chunked upload and a live stream for transcription?](#129-how-do-you-choose-between-a-chunked-upload-and-a-live-stream-for-transcription)
- [130: How do you design a backpressure strategy for streamed audio?](#130-how-do-you-design-a-backpressure-strategy-for-streamed-audio)
- [131: How do you handle the WebSocket error event from a Realtime session?](#131-how-do-you-handle-the-websocket-error-event-from-a-realtime-session)
- [132: How do you test a speech integration without calling a live API every time?](#132-how-do-you-test-a-speech-integration-without-calling-a-live-api-every-time)
- [133: How do you mock a Realtime WebSocket server in Node.js tests?](#133-how-do-you-mock-a-realtime-websocket-server-in-nodejs-tests)
- [134: How do you version your speech prompts and voice settings?](#134-how-do-you-version-your-speech-prompts-and-voice-settings)
- [135: What are the main deprecation risks in speech APIs?](#135-what-are-the-main-deprecation-risks-in-speech-apis)
- [136: How do you handle a provider switch from one TTS voice to another in a live product?](#136-how-do-you-handle-a-provider-switch-from-one-tts-voice-to-another-in-a-live-product)
- [137: How do you handle multilingual calls where the speaker switches language?](#137-how-do-you-handle-multilingual-calls-where-the-speaker-switches-language)
- [138: How do you reduce hallucinated text in speech-to-text on silence?](#138-how-do-you-reduce-hallucinated-text-in-speech-to-text-on-silence)
- [139: How do you handle a long recording with a time limit on the API?](#139-how-do-you-handle-a-long-recording-with-a-time-limit-on-the-api)
- [140: How do you add punctuation and formatting to a raw transcript?](#140-how-do-you-add-punctuation-and-formatting-to-a-raw-transcript)
- [141: What is the role of a jitter buffer in a TTS player?](#141-what-is-the-role-of-a-jitter-buffer-in-a-tts-player)
- [142: How do you stop TTS playback when the user interrupts?](#142-how-do-you-stop-tts-playback-when-the-user-interrupts)
- [143: How do you handle the AbortController signal with the OpenAI SDK streaming call?](#143-how-do-you-handle-the-abortcontroller-signal-with-the-openai-sdk-streaming-call)
- [144: How do you choose between WebRTC and WebSocket for a Realtime app?](#144-how-do-you-choose-between-webrtc-and-websocket-for-a-realtime-app)
- [145: How do you run an acoustic echo cancellation check for a voice app?](#145-how-do-you-run-an-acoustic-echo-cancellation-check-for-a-voice-app)
- [146: How do you handle different audio sources, such as Bluetooth headsets, in a speech app?](#146-how-do-you-handle-different-audio-sources-such-as-bluetooth-headsets-in-a-speech-app)
- [147: How do you design an error budget for a voice product?](#147-how-do-you-design-an-error-budget-for-a-voice-product)
- [148: How do you compare cost and quality across providers for a production decision?](#148-how-do-you-compare-cost-and-quality-across-providers-for-a-production-decision)
- [149: How do you build a fallback from a Realtime API session to a simpler pipeline?](#149-how-do-you-build-a-fallback-from-a-realtime-api-session-to-a-simpler-pipeline)
- [150: Scenario: you are asked to build a voice support bot that works in the browser and on the phone. How do you plan it?](#150-scenario-you-are-asked-to-build-a-voice-support-bot-that-works-in-the-browser-and-on-the-phone-how-do-you-plan-it)

---

# Easy Questions (1-50)

## 1: What is speech-to-text?

Speech-to-text, also called automatic speech recognition (ASR), is the process of turning spoken audio into written text. You send an audio file or a stream of audio to a speech model, and the model returns a transcript. Speech APIs such as OpenAI's transcription endpoint, Deepgram, AssemblyAI and Google Cloud Speech-to-Text all offer this feature.

## 2: What is text-to-speech?

Text-to-speech (TTS) is the reverse of speech-to-text. You send text to a model, and it returns audio that sounds like a person reading the text. TTS APIs usually let you pick a voice, an audio format and sometimes a speaking style or speed.

## 3: What is the OpenAI Realtime API?

The Realtime API lets you talk to a model with low latency using audio in and audio out over one open connection. It supports speech input, speech output, function calling and text. You can connect over WebSocket, WebRTC or SIP, depending on where your client runs and how your phone or call system is set up.

## 4: What is Whisper?

Whisper is an open speech recognition model released by OpenAI in 2022. It transcribes speech in many languages and can also translate speech into English. OpenAI also exposes a hosted Whisper model through its API under the ID `whisper-1`. That ID is legacy and is scheduled to shut down on February 26, 2027, so new projects should use `gpt-transcribe` instead.

## 5: What is the main endpoint for speech-to-text in the OpenAI API?

The main endpoint is `POST /v1/audio/transcriptions`. You send the audio file as `multipart/form-data` with a `file` field and a `model` field. The response is a JSON object with a `text` property by default.

## 6: How do you transcribe a local audio file with the OpenAI Node.js SDK?

Install the SDK with `npm install openai`, then pass a readable stream of the file to `client.audio.transcriptions.create`. The code below reads an MP3 file and prints the transcript.

```javascript
import fs from "node:fs";
import OpenAI from "openai";

const client = new OpenAI(); // reads OPENAI_API_KEY from the environment

const transcription = await client.audio.transcriptions.create({
  file: fs.createReadStream("meeting.mp3"),
  model: "gpt-transcribe",
});

console.log(transcription.text);
```

## 7: What audio formats does the OpenAI transcription endpoint accept?

The endpoint accepts flac, mp3, mp4, mpeg, mpga, m4a, ogg, wav and webm files. If your audio is in another format, such as a raw recording from a device, convert it first with a tool like FFmpeg. Check the current list in the provider docs, because formats can change over time.

## 8: What is the file size limit for a single OpenAI transcription request?

Each file can be up to 25 MB. For longer recordings you compress the audio, for example to a mono MP3 at a lower bitrate, or split it into smaller parts. When you split audio, cut between sentences or pauses so words are not broken in half.

## 9: What does the response_format parameter do in the transcription endpoint?

The `response_format` parameter sets the shape of the response. `json` is the default and returns only the text. `text` returns a plain string. `verbose_json` adds details such as the language, duration and timestamps. `diarized_json` is used with the diarization model, where each segment includes a speaker label.

## 10: How do the current OpenAI transcription models differ from the legacy whisper-1 model?

`whisper-1` is the legacy hosted Whisper model. It is the only model that supports word and segment timestamps through `timestamp_granularities`, but it is scheduled to shut down on February 26, 2027. The current models are `gpt-transcribe` for recorded speech and `gpt-live-transcribe` for live audio in Realtime transcription sessions. The older `gpt-4o-transcribe`, `gpt-4o-mini-transcribe` and `gpt-4o-transcribe-diarize` models are also legacy and share the same shutdown date. Check the current deprecation schedule before you pick a model for production.

## 11: What is the text-to-speech endpoint in the OpenAI API?

The endpoint is `POST /v1/audio/speech`. You send JSON with a `model`, an `input` string and a `voice` name. The response body is the audio file itself, in the format you asked for.

## 12: Which voices does OpenAI's TTS API offer?

OpenAI offers named voices such as `alloy`, `ash`, `ballad`, `coral`, `echo`, `fable`, `nova`, `onyx`, `sage`, `shimmer`, `verse`, `marin` and `cedar`. Some older TTS models support only a subset of these names. The newer voices, such as `marin` and `cedar`, are recommended for best quality.

## 13: How do you generate speech and save it to a file with the OpenAI Node.js SDK?

Call `client.audio.speech.create`, then write the response body to a file. The example below uses `gpt-4o-mini-tts`, which is a legacy TTS model scheduled to shut down on January 6, 2027. The docs point to Realtime models such as `gpt-realtime-2.1-mini` as its replacement, so check the current TTS model list before you ship new code.

```javascript
import fs from "node:fs/promises";
import OpenAI from "openai";

const client = new OpenAI();

const response = await client.audio.speech.create({
  model: "gpt-4o-mini-tts",
  voice: "coral",
  input: "Your order has shipped and will arrive on Friday.",
  response_format: "mp3",
});

const buffer = Buffer.from(await response.arrayBuffer());
await fs.writeFile("notice.mp3", buffer);
```

## 14: Which audio formats can the OpenAI TTS endpoint return?

The `response_format` parameter accepts `mp3` (the default), `opus`, `aac`, `flac`, `wav` and `pcm`. The `pcm` format is raw 16-bit signed little-endian samples at 24 kHz with no header. `wav` and `pcm` are the fastest to start playing because they need no encoding step.

## 15: What is a sample rate?

A sample rate is the number of audio samples per second, measured in hertz (Hz). A rate of 16 kHz means 16,000 samples per second. Speech models often expect 8 kHz, 16 kHz or 24 kHz audio, because higher rates add data that speech recognition rarely needs.

## 16: What is bit depth in audio?

Bit depth is the number of bits used to store each audio sample. 16-bit audio stores each sample as a value from -32,768 to 32,767 and is the most common format for speech APIs. Higher bit depth gives more dynamic range, but speech systems usually do not need more than 16 bits.

## 17: What is mono versus stereo audio, and which one do speech APIs usually want?

Mono audio has one channel, and stereo has two. Speech recognition usually works best with mono audio, because a single channel is enough to hear the voice and the file is smaller. If your source is stereo, you can downmix it to mono before you send it.

## 18: What is PCM audio?

PCM stands for pulse-code modulation. It is raw audio with no container or header, just a series of sample values. Real-time APIs often use PCM because the receiver knows the sample rate and bit depth in advance, so no parsing is needed.

## 19: What are g711 audio formats in the Realtime API?

G.711 is a telephony codec that uses 8 kHz audio. The Realtime API supports G.711 `u-law` (`audio/pcmu`) and `A-law` (`audio/pcma`) formats. These are useful when you connect to phone systems, because the telephone network already uses these formats.

## 20: What is streaming in a speech API?

Streaming means you send audio or receive results in small pieces while the work is still going on. For speech-to-text, you get partial text while the person is still talking. For text-to-speech, you can start playing the first audio chunk before the whole file is generated.

## 21: What is the difference between batch and streaming transcription?

Batch transcription takes a complete file and returns the full transcript in one response. Streaming transcription takes audio as it is captured and sends back partial and final results over time. Use batch for recorded meetings or uploaded files, and streaming for live captions or voice assistants.

## 22: What is an interim result in streaming speech-to-text?

An interim result is a guess of the transcript that can still change. The model sends it quickly while the speaker is talking, then replaces it with a final result once it is confident about that part. Your UI should treat interim text as temporary and only save final text.

## 23: What is diarization?

Diarization answers the question "who spoke when?" It splits the audio into segments and labels each segment with a speaker, such as `speaker_0` or `speaker_1`. Diarization is often combined with transcription to create readable meeting notes.

## 24: What are timestamps in a transcript?

Timestamps show when each word or segment starts and ends in the audio, usually in seconds. They are useful for subtitles, search inside recordings and linking text to a playback position. Some APIs return timestamps for every word, while others only return them for sentence or segment boundaries.

## 25: What is a WebSocket connection?

A WebSocket is a long-lived two-way connection between a client and a server, opened with an HTTP upgrade request. Both sides can send messages at any time without a new request for each one. Real-time speech APIs use WebSockets to stream audio up and text or audio down on the same connection.

## 26: What is ElevenLabs?

ElevenLabs is a company that offers text-to-speech, voice cloning, speech-to-text and voice agent APIs. Its TTS models are known for natural, expressive voices in many languages. Developers call it over HTTPS or WebSocket with an API key in the `xi-api-key` header.

## 27: What is Deepgram?

Deepgram is a speech-to-text provider with pre-recorded and live transcription APIs. It offers REST endpoints for files and WebSocket endpoints for streams. It is often chosen for low-latency live transcription and for call center audio.

## 28: What is AssemblyAI?

AssemblyAI is a speech AI provider that offers transcription for files and live streams. Its APIs can also return speaker labels, sentiment, summaries and other audio intelligence features. It has a streaming API that uses a WebSocket to send audio and receive turns of text.

## 29: What is Google Cloud Speech-to-Text?

Google Cloud Speech-to-Text is a speech recognition service in Google Cloud. It supports synchronous recognition for short clips, asynchronous recognition for long files and streaming recognition over gRPC. It is separate from the Gemini API, although Gemini models can also process audio.

## 30: What is the Gemini Live API?

The Gemini Live API is a real-time, bidirectional API for Gemini models. You open a session over WebSocket, send audio or video chunks, and receive audio and text back as the model responds. It supports interruptions, which means the user can start talking while the model is still speaking.

## 31: What sample rate does the Gemini Live API expect for input audio?

The Gemini Live API expects raw 16-bit little-endian PCM input at 16 kHz, mono. It sends output audio as raw 16-bit PCM at 24 kHz. If your audio is at another rate, you can declare it in the MIME type, for example `audio/pcm;rate=48000`, and the service resamples it.

## 32: How do you tell a speech API what audio format you are sending?

Most APIs need the format in the request or session setup. For the OpenAI Realtime API, you set the input and output formats in the session configuration. For Gemini Live, you set the MIME type on each audio blob. Mismatched formats cause garbled audio or no transcript.

## 33: What is the Realtime API session?

A session is the state for one live conversation. It holds the model, the voice, the instructions, the tools and the turn detection settings. You create a session when the connection opens, and you change its settings with a `session.update` event.

## 34: Which WebSocket URL do you use for the OpenAI Realtime API?

The URL is `wss://api.openai.com/v1/realtime` with the model passed as a query parameter, for example `?model=gpt-realtime-2.1`. Server-side code sends the `Authorization: Bearer` header with your API key. Browsers cannot set that header on a WebSocket, so they use an ephemeral key or WebRTC instead.

## 35: What is WebRTC, and why does the Realtime API support it?

WebRTC is a browser standard for real-time audio and video. It handles echo cancellation, jitter buffers and network changes for you. The Realtime API supports WebRTC so browsers and mobile apps can send microphone audio and play model audio without you writing your own audio transport.

## 36: What is an ephemeral client secret?

An ephemeral client secret is a short-lived key that your server creates for one client, such as a browser tab. Your server calls `POST /v1/realtime/client_secrets` with your real API key and returns the secret to the browser. The browser uses it to connect, and the secret expires after a short time, so your real API key never reaches the client.

## 37: Why should you never put your OpenAI API key in browser code?

Anything in browser JavaScript is public. Anyone can open the developer tools, read the key and use your account. Use an ephemeral client secret or a server proxy instead, and keep the long-lived key only on your server.

## 38: What is voice activity detection (VAD)?

Voice activity detection decides when the user has started and stopped speaking. The model uses it to know when a turn is over, so it can answer without you pressing a button. Realtime APIs usually support server-side VAD, where the server makes that decision for you.

## 39: What is the server_vad turn detection mode?

`server_vad` is a turn detection mode where the server listens for silence in the audio. When it detects the end of speech, it commits the input buffer and starts a response. You can tune its threshold, padding and silence duration in the session settings.

## 40: What does the silence_duration_ms setting control?

It sets how long the server must hear silence before it decides the user has finished speaking. A short value makes the assistant reply quickly but can cut people off when they pause. A longer value feels slower but gives people time to think between sentences.

## 41: What does the prefix_padding_ms setting control?

It sets how much audio from before the detected speech start is kept in the buffer. This stops the first syllable from being cut off when VAD reacts a moment late. The value is in milliseconds.

## 42: What is the input_audio_buffer.append event?

It is a client event that adds a chunk of base64-encoded audio to the input buffer. You send one event for each chunk of microphone audio, in the format set for the session. The audio is not processed until the buffer is committed or VAD commits it.

## 43: What does response.create do in the Realtime API?

`response.create` is a client event that asks the model to generate a response now. You use it when you turn off automatic turn detection and want to decide when the model should answer. You can also add options to the event, such as output modalities or instructions for that one response.

## 44: What is session.update used for?

`session.update` changes the settings of an open session. You use it to change the instructions, voice, tools or turn detection without opening a new connection. The server replies with a `session.updated` event to confirm the change.

## 45: What is a server event in the Realtime API?

A server event is a message that the server sends to your client. Examples include `session.created`, `response.output_audio.delta` for chunks of model audio, and `error`. Your client listens for these events and updates the UI or plays the audio.

## 46: How do you play audio from a WebSocket Realtime session in Node.js?

Each `response.output_audio.delta` event carries a base64 string of PCM audio. You decode it to a buffer and write it to an audio output device or a file. Install the `ws` package with `npm install ws`. The example below saves the model audio to a raw file, which you can later play with a tool like `ffplay`.

```javascript
import WebSocket from "ws";
import fs from "node:fs";

const ws = new WebSocket(
  "wss://api.openai.com/v1/realtime?model=gpt-realtime-2.1",
  {
    headers: { Authorization: `Bearer ${process.env.OPENAI_API_KEY}` },
  },
);

const out = fs.createWriteStream("reply.pcm");

ws.on("message", (raw) => {
  const event = JSON.parse(raw.toString());
  if (event.type === "response.output_audio.delta") {
    out.write(Buffer.from(event.delta, "base64"));
  }
});
```

## 47: What is the difference between a speech-to-text session and a speech-to-speech session?

A speech-to-text session only returns transcripts of what the user said. A speech-to-speech session takes audio in and returns audio from a model that answers. Speech-to-speech also includes the model's reasoning, tool calls and response, so it is a full voice conversation.

## 48: How do you convert speech to text in a browser with the Web Speech API?

The browser's `SpeechRecognition` interface (exposed as `webkitSpeechRecognition` in some browsers) gives you basic speech-to-text with no server. It sends audio to the browser vendor's service, so it has limited control over privacy and quality. It is useful for quick demos, but use a provider API when you need consistent results.

## 49: What is the purpose of the language parameter in a transcription request?

The `language` parameter is an ISO-639-1 code such as `en` or `de`. It tells the model which language the audio is in, which can improve accuracy and speed. If you leave it out, the model detects the language itself.

## 50: What is a transcript?

A transcript is the written text of spoken audio. It can be plain text or structured data with timestamps, speaker labels and confidence scores. Speech APIs return transcripts in a format that depends on the response options you pick.

# Moderate Questions (51-100)

## 51: How do you stream a text-to-speech response to a browser with the OpenAI SDK?

Call `client.audio.speech.create` on your server, then pipe the response body to the HTTP response. The browser can start playing the audio before the full file arrives. Use `wav` or `pcm` for the lowest delay, and set the matching `Content-Type` header.

## 52: How do you pick the best transcription model for a call center recording?

Start with a short test set of your own recordings, because public benchmarks rarely match phone audio. Measure word error rate, speed and cost for each candidate model. Also test with the languages, accents and background noise your callers actually use.

## 53: What is word error rate (WER)?

WER is the share of words a speech system gets wrong. It is the number of substitutions, deletions and insertions divided by the number of words in the reference transcript. A lower WER means better accuracy, but WER can hide errors in names and numbers, so check those separately.

## 54: How do you get word-level timestamps from the legacy whisper-1 model?

Set `response_format` to `verbose_json` and add one or more `timestamp_granularities[]` values, such as `word` or `segment`. The response then contains a `words` array or a `segments` array with start and end times in seconds. Models other than `whisper-1` do not accept these granularity options.

## 55: How do you use the prompt parameter in transcription?

The `prompt` parameter is a short text that gives the model context, such as names, product terms or the style of the audio. It can improve spelling of rare words. Keep it short, and do not use it as a list of instructions, because the model reads it as text that came before the audio.

## 56: How do you get a transcript with speaker labels from OpenAI?

Use the legacy `gpt-4o-transcribe-diarize` model with `response_format` set to `diarized_json`. This model is legacy, is scheduled to shut down on February 26, 2027, and the docs do not recommend it for ordinary transcription. Check the current model list before you build on it. Each segment in the response includes a speaker label, a start time and an end time. For audio longer than 30 seconds, the request also needs a `chunking_strategy`, such as `"auto"`.

## 57: Why does diarization need a chunking strategy for long audio?

The diarization model processes audio in chunks, and it needs a chunking strategy to split long recordings at sensible points. Without it, the request fails for audio longer than 30 seconds. The `auto` option lets the service choose the split points using voice activity detection.

## 58: How do you handle an audio file that is too big for one transcription request?

Split it into smaller files, then send each one with a request. Keep an offset for each part so you can add the start time back to the timestamps in each result. Split at silences, and overlap the parts slightly if words might be cut at the edges.

## 59: How do you compress audio before a transcription request?

Convert the audio to mono and a lower bitrate with FFmpeg. Speech needs far less bitrate than music, so a mono MP3 or Opus file at 16 kHz is usually enough. The smaller file uploads faster and costs less bandwidth.

## 60: How do you create a streamed transcription with the OpenAI API?

Add `stream: true` to the transcription request. The server then sends events such as `transcript.text.delta` with partial text and `transcript.text.done` with the final text. This works for `gpt-transcribe` and the legacy GPT-4o transcription models, but not for `whisper-1`.

## 61: How do you read streaming transcription events in Node.js?

Use the SDK's streaming option, then loop over the events and check the `type` field. Print delta text as it arrives and keep the final text from the done event. The example below shows the pattern.

```javascript
import fs from "node:fs";
import OpenAI from "openai";

const client = new OpenAI();

const stream = await client.audio.transcriptions.create({
  file: fs.createReadStream("call.wav"),
  model: "gpt-transcribe",
  stream: true,
});

for await (const event of stream) {
  if (event.type === "transcript.text.delta") {
    process.stdout.write(event.delta);
  }
  if (event.type === "transcript.text.done") {
    console.log("\nFinal:", event.text);
  }
}
```

## 62: What is the difference between a transcription session and a Realtime conversation session?

A transcription session only turns speech into text and does not generate a spoken reply. A Realtime conversation session takes speech in and also returns model audio and tool calls. Transcription sessions suit captions and dictation, while conversation sessions suit voice assistants.

## 63: How do you set up a Realtime transcription session over WebSocket?

Create the session with a transcription-only configuration, then send `input_audio_buffer.append` events with audio chunks. The server sends transcript events as the user speaks. You do not ask for a model response in this mode.

## 64: How do you choose an audio format for the Realtime API?

Pick the format that matches your source. Browsers and servers that have raw PCM at 24 kHz can use `audio/pcm` directly. Phone systems that use G.711 can use `audio/pcmu` or `audio/pcma`, which avoids a resampling step on your side.

## 65: What is the cost of speech-to-text versus TTS in general?

Speech-to-text is usually priced per minute of audio, and TTS is usually priced per character or per token of input text, plus some output audio cost. Realtime sessions add cost for input and output audio and for the model's text tokens. Check the current price sheet, because prices and units change often.

## 66: What affects latency in a voice assistant?

Latency is the time from the user finishing a sentence to the first sound of the reply. It depends on network distance, the speech model, turn detection delay, the language model's time to first token and the TTS time to first audio. Each stage adds time, so you measure each one separately.

## 67: How do you measure time to first audio for a TTS response?

Start a timer when you send the request and stop it when the first audio bytes arrive. Use a streaming response so you can read chunks as they come. Measure on the same network and region you use in production, because local tests hide delays.

## 68: What does "barge-in" mean in a voice conversation?

Barge-in is when the user starts talking while the assistant is still speaking. The client should stop audio playback, and the server should cancel the current response. Realtime APIs handle this with interruption events, so the model does not keep talking over the user.

## 69: How do you handle a user interruption in the Realtime API?

When VAD detects speech during a response, the server sends an event that the response was cut off. Your client should stop playing queued audio and drop any remaining chunks. You can also send `response.cancel` to stop generation on the server, so you do not pay for audio the user never hears.

## 70: How do you send text into an active Realtime session?

Send a `conversation.item.create` event with a `message` item that contains an `input_text` part. Then send `response.create` if you want the model to reply right away. This is useful for greeting messages or for giving the model context from your app.

## 71: What is a function call in a Realtime session?

A function call is when the model asks your app to run a function, such as looking up an order. The server sends a `response.output_item.done` event with the function name and arguments. Your app runs the function, sends the result back as a `function_call_output` item, then asks the model to continue.

## 72: How do you give a voice assistant custom instructions?

Set the `instructions` field in the session with `session.update` or in the session creation request. Keep instructions short and clear, such as the persona, the language, and rules for answers. Spoken answers should be brief, so tell the model to keep replies to a few sentences.

## 73: How do you pick a voice for a Realtime session?

Set the `voice` field in the session settings to one of the voices the model supports. Voices can differ by model, so check the list for your model before you ship. Plan the voice at session start, because the voice cannot be changed once the session has produced audio.

## 74: What is a speaking speed setting, and where do you set it in OpenAI TTS?

The speech endpoint accepts a `speed` parameter that changes how fast the voice talks. Values near 1.0 sound normal, while lower values sound slower and higher values sound faster. Very extreme values can make speech hard to understand, so test the range you need.

## 75: How do you use the instructions parameter in OpenAI TTS?

The `instructions` parameter tells the model how to speak, such as the tone, accent, pace or emotion. It works with newer TTS models, not the original `tts-1` model. Write it as a direction, for example "Speak calmly and slowly, like a nurse giving instructions," and keep it short.

## 76: How do you connect to Deepgram's live transcription WebSocket?

Open a WebSocket to `wss://api.deepgram.com/v1/listen` with query parameters for the model and options, and send audio as binary frames. Authenticate with an API key or a temporary token in the `Authorization` header. Deepgram sends JSON messages with transcript results, and a final result has `is_final` set to true.

## 77: How do you send audio to AssemblyAI's streaming API?

Connect to `wss://streaming.assemblyai.com/v3/ws` with your API key and the sample rate in the query string. Send raw audio chunks as binary messages, and read the JSON turn events that come back. Regional endpoints exist for data residency, so pick the one that matches your data policy.

## 78: What is an end-of-turn event?

An end-of-turn event tells your app that the speaker has finished a phrase or sentence. Providers send it after their endpointing logic decides the turn is over. Your app should wait for it before it sends the text to a language model.

## 79: What is endpointing?

Endpointing is the logic that decides where one utterance ends and the next begins. It uses silence length, punctuation and sometimes model signals. Good endpointing gives fast replies without cutting people off, and it is often the main source of tuning work in voice apps.

## 80: How do you add speaker labels to an AssemblyAI streaming session?

Set `speaker_labels` to `true` in the connection settings, then read the speaker value on each turn event. Diarization can add cost, so check the current pricing before you turn it on for every session. Turn it on only where you need to know who said what.

## 81: How do you compare speech providers for a voice app?

Measure end-to-end latency, word error rate on your own audio, cost per minute and the features you need, such as diarization, language coverage or custom vocabulary. Run each provider with the same test clips and record the results in a table. Pick the one that meets your targets with the least engineering work.

## 82: What is custom vocabulary or keyword boosting?

Custom vocabulary is a list of words that the speech model should expect, such as product names, medical terms or people's names. The provider uses the list to bias recognition toward those words. It is useful when rare terms are often misheard.

## 83: What is the difference between a sync and an async transcription in Google Cloud Speech-to-Text?

Synchronous recognition takes audio up to about one minute and returns the result in the same call. Asynchronous recognition takes longer audio, starts a long-running operation and returns the result when it is done. You poll the operation or wait for a callback to get the transcript.

## 84: How do you get a transcript from a Deepgram pre-recorded file request?

Send a `POST` request to `https://api.deepgram.com/v1/listen` with the audio as the body and the options in the query string. The JSON response contains the transcript in `results.channels`. Set the `Content-Type` header to match the file, such as `audio/wav`.

## 85: How do you send ElevenLabs text to speech from Node.js?

Call the text-to-speech endpoint `POST https://api.elevenlabs.io/v1/text-to-speech/{voice_id}` with the `xi-api-key` header and a JSON body that has `text` and `model_id`. The response body is audio in the format set by the `output_format` query parameter. Save the buffer to a file or send it to a player.

## 86: What is the difference between streaming TTS and a complete-file TTS request?

A complete-file request waits until all the audio is generated, then returns one file. A streaming request returns audio chunks as they are made, so playback can start sooner. Streaming adds some complexity, because your code must handle partial chunks and cancel cleanly.

## 87: How do you stream input text to a TTS WebSocket?

Open the TTS WebSocket, send an initial message with settings and a voice, then send text chunks as they become available. Send an empty string or a flush message at the end so the server finishes the last sentence. Read the audio messages as they come and play them in order.

## 88: Why might a TTS stream sound choppy at the start of a sentence?

The model may wait for enough text to decide the prosody, such as pitch and rhythm. If you send text one word at a time, the model cannot plan the sentence well. Send whole phrases or sentences, and keep a small buffer of text before you flush it.

## 89: How do you choose an audio output format for a telephone app?

Use a format that the telephone network accepts, such as G.711 u-law at 8 kHz. Many phone platforms require this format for playback. For web apps, PCM or Opus at higher rates sounds better and uses more bandwidth.

## 90: How do you protect the privacy of voice recordings sent to a speech API?

Send only the audio you need, and remove personal data from the recording when you can. Check the provider's data retention and training policies, and use zero-retention or enterprise terms when they apply. Store the transcripts with the same access controls as other customer data.

## 91: What is an audio buffer, and why does it matter in real-time speech?

An audio buffer holds audio samples before they are processed or played. A small buffer reduces the risk of gaps but adds delay. A large buffer smooths out network jitter but makes the conversation feel slow.

## 92: How do you detect the end of speech in your own client code?

You can use a simple energy threshold on the microphone audio, or a library that runs a voice activity model in the browser. Wait for a short period of silence before you call the end of speech. Server-side VAD in the speech API is usually more accurate, so use your own detector only when you need to control turn-taking locally.

## 93: How do you record microphone audio in a browser for a speech API?

Use `navigator.mediaDevices.getUserMedia({ audio: true })` to get the stream, then use an `AudioContext` or `MediaRecorder` to capture the samples. Convert the audio to the format the API expects, such as 16-bit PCM at the right sample rate. `MediaRecorder` output is usually compressed, so it may need decoding before you send it to a PCM-based API.

## 94: What is the difference between a speech model and a voice agent platform?

A speech model only converts audio to text or text to audio. A voice agent platform adds telephony, turn-taking, tools, transfers and monitoring on top of those models. The Voice Agents topic in this repo covers those platform features, while this file focuses on the APIs themselves.

## 95: How do you test a TTS voice for quality?

Write a set of test sentences with numbers, names, dates, abbreviations and questions. Listen for mispronunciations, odd pauses and wrong emphasis. Get feedback from native speakers of the target language, because automatic checks cannot judge naturalness well.

## 96: How do you handle pronunciation of unusual words in TTS?

Spell the word phonetically, or use the provider's pronunciation dictionary or SSML tags when it is supported. You can also rewrite the text, such as writing "A P I" for "API." Test the change with the same sentence each time, so you can compare the results.

## 97: What is SSML?

SSML stands for Speech Synthesis Markup Language. It is an XML format that lets you control pauses, emphasis, pronunciation and speaking rate in TTS output. Some providers support SSML fully, while others support only part of it or use their own markup.

## 98: How do you cache TTS audio for repeated phrases?

Build a cache key from the text, voice, model, speed and output format. Store the audio file in object storage or on disk and return it for the same key. Caching saves money for fixed prompts, such as menu messages or error notices.

## 99: What is a speech-to-text confidence score?

A confidence score is a number that tells how sure the model is about a word or segment. Some APIs return it per word, and others return it per utterance. You can use low-confidence words to ask the user to repeat or to flag the transcript for review.

## 100: How do you debug a Realtime session where the assistant never replies?

Check that the server sent `session.created` and that your audio events are valid base64 in the right format. Confirm that VAD or your manual `input_audio_buffer.commit` is committing the buffer, and that you asked for a response. Read the `error` events, because they usually explain the failure.

# Advanced Questions (101-150)

## 101: How do you design a voice pipeline with separate STT, LLM and TTS stages?

Stream audio into the STT provider, send final transcripts to the LLM as they arrive, then stream LLM tokens into the TTS. Each stage should pass partial results to the next, so the first audio can play before the reply is finished. Add cancellation at every stage, so a barge-in stops the LLM and the TTS at once.

## 102: What are the trade-offs between a cascaded pipeline and a single speech-to-speech model?

A cascaded pipeline lets you pick the best STT, LLM and TTS for each job, and you can log text at each step. A speech-to-speech model has lower latency and keeps tone and emotion, but you have less control over each part and more lock-in. Pick the design that matches your need for control, cost and audio quality.

## 103: How do you keep a Realtime session secure in a multi-tenant app?

Create one ephemeral client secret per user session, with a short expiry, and never send your server key to the client. Attach a hashed user identifier with the safety identifier header when your provider supports it. Log session IDs with the user ID, and set rate limits per user.

## 104: How do you connect a Realtime session to a phone call with SIP?

The Realtime API supports SIP so a phone system can send a call to a model. Your SIP trunk or PBX sends the call to the API endpoint, and your server gets an incoming-call event. You accept the call with the call ID, then send session settings, such as instructions and voice, before audio starts.

## 105: How does a WebRTC Realtime session start?

The browser creates a peer connection, adds the microphone track and creates an SDP offer. It sends the offer to the Realtime calls endpoint, `POST /v1/realtime/calls`, with an ephemeral key, then sets the SDP answer it gets back. Audio then flows over the peer connection, and a data channel carries the JSON events.

## 106: Why do Realtime WebRTC sessions use a data channel for events?

The data channel is a WebRTC channel for text messages, and the Realtime API uses it for the same JSON events as the WebSocket API. Audio travels in media tracks with WebRTC's own timing and loss handling. Splitting the two keeps audio smooth, even when event messages are busy.

## 107: How do you handle network jitter in a Realtime WebSocket client?

Buffer incoming audio chunks for a short time before you play them, and keep the playback clock separate from the network clock. If a packet arrives late, the buffer keeps the sound smooth at the cost of some delay. Track the buffer size and adjust it when the network changes.

## 108: What is the difference between server-side VAD and semantic VAD?

Server-side VAD (`server_vad`) decides a turn is over based on silence and audio energy. Semantic VAD (`semantic_vad`) also uses the meaning of the words, so it can wait when the user is still in the middle of a thought. Semantic VAD can reduce cut-off replies, but it can add delay in some cases, so test both.

## 109: What does the eagerness setting do in semantic VAD?

Eagerness controls how quickly the model decides that the user is finished. A higher setting makes the assistant reply sooner, while a lower setting waits longer. Choose the value after you test with real speakers, because the right setting depends on the app.

## 110: How do you handle the threshold setting in server VAD?

The threshold controls how loud audio must be before it counts as speech. A high threshold ignores background noise, but it can miss quiet speakers. A low threshold catches quiet speech, but it can trigger on noise, so tune it with recordings from the real environment.

## 111: How do you estimate the cost of a Realtime voice session?

Multiply the audio minutes for input and output by the audio price for your model, then add the text tokens for the instructions, tools and any text output. Remember that a session with silence still costs the input audio that you send. Measure a few real calls to check the estimate, because the model's reply length changes the output cost.

## 112: How do you reduce the cost of a speech pipeline?

Send only speech to the API by using VAD on the client, so silence is not billed. Compress audio to the lowest quality that gives good recognition. Cache repeated TTS prompts, and cut the reply length in the instructions so the model speaks less.

## 113: How do you handle audio that arrives out of order in a WebSocket stream?

WebSocket messages arrive in order on one connection, so the risk is from your own code. If you use multiple workers or parallel sends, add sequence numbers and reorder the chunks before you play them. Realtime APIs include item IDs and content indexes that help you match audio deltas to the right response.

## 114: How do you deal with a session that drops in the middle of a call?

Detect the close event and the error event, then reconnect with a new session. Replay the conversation history you saved as text, so the model knows what was said. Tell the user that the call was resumed, and avoid repeating actions, such as payments, that already ran.

## 115: What is the risk of storing raw audio recordings?

Raw audio contains voice biometrics and personal details, so it is sensitive data. If the recordings are leaked, the people in them can be identified. Limit how long you keep recordings, encrypt them at rest and restrict access by role.

## 116: How do you meet consent rules for recording calls with a speech API?

Tell the caller at the start of the call that it is recorded or transcribed, and give them a way to refuse. Follow the rules of each place the calls happen, such as two-party consent states and the GDPR. Keep the consent record next to the transcript.

## 117: What is the difference between zero data retention and normal retention for a speech API?

Zero data retention means the provider does not store your inputs or outputs after the request is done, except as needed to deliver the result or meet a legal duty. Normal retention keeps data for a period for abuse monitoring or debugging. Check the provider's terms, and confirm your account has the setting you need before you send sensitive audio.

## 118: How do you handle personal data in transcripts?

Use a PII redaction step on the transcript before you store it, or use a provider feature that masks sensitive data. Keep the raw transcript only if you need it, and restrict who can read it. Test the redaction on your own sample calls, because names and numbers are often missed.

## 119: How do you evaluate diarization accuracy?

Compare the speaker labels with a reference that has the right speaker for each segment. Measure diarization error rate (DER), which counts missed speech, false alarms and speaker confusion. Check the labels on overlapping speech, because that is where most errors happen.

## 120: Why does diarization often fail when speakers talk over each other?

Overlapping speech mixes two voices into one signal, so the model has to guess which speaker said which words. Many systems assign the overlap to one speaker or create a new label for it. Use multi-channel audio when you can, because each speaker on a separate channel is much easier to separate.

## 121: How do you get separate speaker channels for a phone call?

Record each side of the call on its own channel, such as the agent on the left and the caller on the right. Transcribe each channel separately, then merge the results by time. This removes the need for diarization and improves accuracy on overlapping speech.

## 122: How do you align speaker-labeled segments with word timestamps?

Use the start and end times on each segment and on each word. Assign each word to the speaker whose segment covers its start time. Handle words at segment boundaries carefully, because a short overlap can put a word in the wrong speaker's text.

## 123: What is the effect of sample rate mismatch on speech recognition quality?

If the model expects 16 kHz and you send 8 kHz, the audio can sound muffled and accuracy drops. If you send 48 kHz, the model may resample it for you, but that adds CPU work and sometimes latency. Declare the rate correctly in the format or MIME type, and resample once with a good tool such as FFmpeg or `sox`.

## 124: How do you resample audio in Node.js?

You can call FFmpeg from Node.js with `child_process`, which is reliable for files. For streams, use a resampling library that works on PCM buffers. The example below converts a file to 16 kHz mono WAV by calling FFmpeg.

```javascript
import { execFile } from "node:child_process";
import { promisify } from "node:util";

const run = promisify(execFile);

export async function toSpeechWav(input, output) {
  await run("ffmpeg", [
    "-y",
    "-i",
    input,
    "-ac",
    "1",
    "-ar",
    "16000",
    "-c:a",
    "pcm_s16le",
    output,
  ]);
}
```

## 125: How do you measure end-to-end latency in a speech pipeline?

Record timestamps at each stage: when the user stops speaking, when the final transcript arrives, when the first token comes from the LLM, and when the first audio plays. The difference between the first and last timestamps is the perceived delay. Report the median and the 95th percentile, because the tail is what users notice.

## 126: How do you handle rate limits for a speech API under heavy load?

Watch for HTTP 429 responses and read the rate limit headers the provider sends. Use exponential backoff with jitter for batch jobs, and queue requests in your own code so you control the concurrency. For live calls, reject or defer new sessions instead of retrying them in a loop.

## 127: How do you retry a failed streaming TTS request safely?

Retry only before the first audio byte reaches the user, because a restart after playback has begun sounds broken. Keep the request ID, so you can match the retry to the same turn. Stop the retry after a short deadline and fall back to a pre-recorded message if needed.

## 128: What is the risk of sending the same audio twice to a speech API?

You pay twice, and the app may show duplicate transcripts or play the same reply twice. Use idempotency keys where the provider supports them, or store a hash of the audio and the request ID to skip duplicates. Check the response before you retry, because the first call may have succeeded.

## 129: How do you choose between a chunked upload and a live stream for transcription?

A chunked upload sends a file in parts after the recording is done, which is simple and cheap. A live stream sends audio while the speaker is talking, which gives results sooner but needs a stable connection. Pick the stream when a human is waiting for live text, and the chunked upload for background jobs.

## 130: How do you design a backpressure strategy for streamed audio?

Watch the send buffer size on the socket, and pause reading from the microphone or source when the buffer grows too large. Drop old frames only when the use case allows it, such as live captions. For call recording, keep all frames and accept the delay.

## 131: How do you handle the WebSocket error event from a Realtime session?

Log the error code, the message and the event ID, then decide if the error is fatal. Some errors, such as an invalid event, mean your client sent bad data, so fix the code. Others, such as a server overload, call for a retry with backoff. Do not keep sending audio after a fatal error.

## 132: How do you test a speech integration without calling a live API every time?

Record a set of sample audio and expected transcripts, then build a test harness that replays them through a mock server. For WebSocket code, use a local mock that sends the same events in the same order. Run a small live test set in CI on a schedule, so you catch provider changes.

## 133: How do you mock a Realtime WebSocket server in Node.js tests?

Use the `ws` package to start a local `WebSocketServer` on a random port. Send the events your client expects, such as `session.created` and `response.output_audio.delta`, then check what the client sent back. This tests your event handling without spending money on API calls.

```javascript
import { WebSocketServer } from "ws";

const server = new WebSocketServer({ port: 0 });
server.on("connection", (socket) => {
  socket.send(JSON.stringify({ type: "session.created", session: {} }));
});

const { port } = server.address();
console.log(`mock realtime server on ws://localhost:${port}`);
```

## 134: How do you version your speech prompts and voice settings?

Store the model ID, voice, instructions and audio format in a config file under version control, and tag each change. Log the config version with each call, so you can compare results after a change. Roll out new settings to a small share of calls first.

## 135: What are the main deprecation risks in speech APIs?

Providers retire models and sometimes change event names, parameter names or response formats. A model that works today can be shut down months later, and the replacement may need a different API. Track the provider's changelog, subscribe to deprecation notices and keep the model ID in config, so you can switch it in one place.

## 136: How do you handle a provider switch from one TTS voice to another in a live product?

Map the old voice to a new one with a short listening test, then roll out the change with a feature flag. Users may notice a different tone, so tell them if the change is big. Keep the old voice available for a while, so you can roll back quickly.

## 137: How do you handle multilingual calls where the speaker switches language?

Use a model that detects language per segment, or enable code-switching if the provider supports it. Avoid forcing one `language` value for the whole call, because the wrong setting hurts accuracy in the other language. Log the detected language, so you can check the results later.

## 138: How do you reduce hallucinated text in speech-to-text on silence?

Some models produce made-up text, such as repeated phrases, when the audio has long silence or noise. Trim silence with VAD before you send the audio, and skip chunks with no speech. Check transcripts for repeated lines, and keep a list of known hallucination phrases to filter.

## 139: How do you handle a long recording with a time limit on the API?

Split the file at silences into chunks under the size limit, transcribe the chunks in parallel with a limit on concurrency, then merge the results. Shift each chunk's timestamps by its offset, and remove duplicated words at the chunk edges. Store the chunk results, so a failed chunk can be retried alone.

## 140: How do you add punctuation and formatting to a raw transcript?

Use a provider option for punctuation and capitalization if it is available, or run a text model as a post-processing step. Keep the raw transcript too, so you can compare the formatted version with the source. Be careful with the post-processing step, because it may change meaning or names.

## 141: What is the role of a jitter buffer in a TTS player?

A jitter buffer stores incoming audio chunks and plays them at a steady rate. It hides small delays in the network or the TTS stream. The buffer size is a trade-off between smooth playback and extra latency.

## 142: How do you stop TTS playback when the user interrupts?

Stop the audio node or the media element at once, clear the queue of pending chunks and abort the HTTP or WebSocket request for the TTS. Tell the LLM and the TTS to cancel, so you do not pay for audio that will never play. Start a new turn with the user's words.

## 143: How do you handle the AbortController signal with the OpenAI SDK streaming call?

Pass a `signal` option in the request, then call `controller.abort()` when the user interrupts. The SDK stops reading the response and throws an abort error that you catch. This frees the connection quickly, so the server stops generating more audio. The example uses the legacy `gpt-4o-mini-tts` model (see question 13).

```javascript
import OpenAI from "openai";

const client = new OpenAI();
const controller = new AbortController();

const response = await client.audio.speech.create(
  {
    model: "gpt-4o-mini-tts",
    voice: "marin",
    input: "Let me check your account balance for you.",
  },
  { signal: controller.signal },
);

// Call controller.abort() when the user starts talking again.
```

## 144: How do you choose between WebRTC and WebSocket for a Realtime app?

Use WebRTC in browsers and mobile apps, because the browser handles audio capture, echo cancellation and network changes. Use WebSocket on a server or in a tool that can send raw PCM, such as a telephony bridge or a server-side agent. WebSocket gives you full control over the audio bytes, but you must handle the audio timing yourself.

## 145: How do you run an acoustic echo cancellation check for a voice app?

Play a known tone through the speaker while the microphone records, then check whether the model hears its own voice. Echo cancellation in the browser helps, but it fails on some devices and speakers. If the model responds to itself, mute the mic while audio plays or use headphones.

## 146: How do you handle different audio sources, such as Bluetooth headsets, in a speech app?

Bluetooth headsets often use low-bandwidth voice profiles that cut the sample rate and add noise. The audio can sound worse than the same microphone on a laptop. Test with the devices your users have, and set minimum quality checks or prompts to move to a wired mic.

## 147: How do you design an error budget for a voice product?

Set targets for latency, transcript accuracy and call success, such as the share of calls with a reply under one second. Track the share of calls that miss each target, and treat missed targets as a budget you spend. When the budget runs out, stop new features and fix the speech path first.

## 148: How do you compare cost and quality across providers for a production decision?

Run the same test set through each provider, and record word error rate, latency, cost per minute and failure rate. Include the cost of the engineering work, such as custom integration, monitoring and fallbacks. Pick the option with the best total cost for your target quality, and keep a second provider ready for failover.

## 149: How do you build a fallback from a Realtime API session to a simpler pipeline?

Detect repeated session failures or high latency, then switch new calls to a cascaded pipeline made from separate STT, LLM and TTS calls. Keep the conversation history in your own store, so the fallback can continue the same conversation. Tell the user about the switch only if the voice changes in a way they will notice.

## 150: Scenario: you are asked to build a voice support bot that works in the browser and on the phone. How do you plan it?

Use WebRTC with ephemeral client secrets for the browser, and SIP for the phone line, both using the same server-side session settings. Store the conversation in your own database, and use function calls for account lookups and actions. Record consent, redact personal data from transcripts and set cost and latency budgets. Test the two channels with the same scripted calls, and add a fallback pipeline in case the Realtime session fails.
