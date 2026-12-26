# @trysac/chat-transcript-format

[![CI](https://github.com/Trysac/u107-chat-transcript-format/actions/workflows/ci.yml/badge.svg)](https://github.com/Trysac/u107-chat-transcript-format/actions/workflows/ci.yml)

Moving a conversation between providers means rewriting roles, system prompts and content parts by hand, and silent mistakes such as dropped images or merged turns change model behaviour. This library provides a neutral, dependency-free, and strict converter between OpenAI, Anthropic, and Gemini chat transcript formats.

## Installation

Not published to npm yet. Build it from a clone, then install it from the local path:

```sh
git clone https://github.com/Trysac/u107-chat-transcript-format.git
cd u107-chat-transcript-format && npm ci && npm run build
cd ../your-project && npm install ../u107-chat-transcript-format
```

Imports keep the package name: `import { ... } from "@trysac/chat-transcript-format"`.

## Usage

```typescript
import { convert } from "@trysac/chat-transcript-format";

const input = [{ role: "user", content: "Hi" }];
try {
  const gemini = convert(input, "openai", "gemini");
  console.log(gemini);
} catch (err) {
  console.error("Conversion failed:", err);
}
```

## Command line

Run it from a clone of this repository:

```sh
npm ci && npm run build
node dist/bin.js --from openai --to gemini transcript.json
```

## Public API

- `parse(format, input, opts?)`: Parses provider-specific input into a normalized `Transcript` object.
- `render(format, transcript)`: Renders a `Transcript` into a provider-specific format.
- `convert(input, from, to, opts?)`: Directly converts input from one format to another.
- `TranscriptError`: Thrown for `INVALID_INPUT`, `UNSUPPORTED_ROLE`, `UNSUPPORTED_PART`, `TOO_MANY_MESSAGES`, or `TOO_LARGE`.
- `Limits`: Options `{ maxMessages: number, maxChars: number }` to enforce bounds.

## Why not provider SDKs?

Provider-specific SDKs are tied to their own ecosystems. This utility is provider-agnostic, zero-dependency, and strictly validates input at every step to prevent silent data loss or format mismatches.

See [docs/SECURITY.md](docs/SECURITY.md) for safety details.