# Changelog

## 1.5.0

- Supports realtime transcription for standard Azure OpenAI Whisper and GPT-4o deployments through the existing transcription selector. WebSocket setup uses the active Azure API key or Entra token. The OpenAI dependency floor carries the current reasoning and large Responses event behavior. Reviewed npm @ai-sdk/azure 4.0.130 to 4.0.133. Offline validation passed with 56 owning packages, 3839 reported owning tests, 1761 compatibility tests and 55 tooling tests. The source audit records matching-release changes and retained coverage gaps. Paid provider calls were skipped.
  Compatibility: The Azure provider and audio selectors remain compatible. The OpenAI dependency floor must include the Swift release for this pass. The package continues to use its Azure model/deployment routing and separate MAI and Speech APIs.
