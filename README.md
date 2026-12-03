# Pi vision fallback

Keep using a text-only model in Pi and delegate image analysis to a vision model you choose. For example, paste a screenshot and ask “Which test failed?” The vision model gets the screenshot and your question. Your primary model gets the findings and continues the task.

## Use it

From this checkout, run `pi -e ./index.ts` to try the extension for one session. To enable it across sessions, run `pi install .` from this directory, then start Pi or run `/reload` in an open session. Pi 1.7 loads the TypeScript directly.

Run **`/vision-model`** in Pi to choose an image-capable chat model from your configured providers. For a reasoning model, the picker then offers its supported thinking levels. Choose `default` for the provider default. The level applies only to image analysis.

| Command | Action |
| --- | --- |
| `/vision-model provider/model-id high` | Set the fallback and its thinking level directly |
| `/vision-model provider/model-id` | Set the fallback with the provider default |
| `/vision-model provider/model-id off` | Keep image delegation enabled with thinking off, where supported |
| `/vision-model status` | Show the saved model and thinking level |
| `/vision-model off` | Disable delegation and clear the saved default |

The selection takes effect immediately in the current session. New sessions load it from `pi-vision-fallback.json` in your Pi agent directory, normally `~/.pi/agent`. Delegation starts once you select a model.

## Working with images

- Paste a screenshot in the TUI, attach one on the CLI with `pi @screenshot.png "Which test failed?"`, or ask Pi to read an image file. Image blocks returned by other tools also work.
- The fallback provider receives the images in each message together, in order, with the text of the user request that introduced them. For a tool result, it receives the most recent preceding user request. Pi uses the provider credentials you already configured.
- The primary model receives the analysis as text. Pi keeps the original images in the session, so switching to an image-capable primary gives it native image input.
- Successful analyses are saved in the Pi session and reused across tool steps and resumes. The cache matches the fallback model, thinking level, request text, and images. When switching to a text-only primary or changing the fallback model or level, earlier images still in context can be analyzed. To ask about a new detail, reattach the image or ask Pi to read the file again with your new question.
- If the fallback fails, the primary receives a notice that the analysis is unavailable. The next user turn can retry. Canceling the turn also cancels the pending vision call.

## Development

```sh
pnpm install
pnpm typecheck
pnpm test
```

The integration test runs the Pi CLI against a loopback model provider in a temporary agent directory.
