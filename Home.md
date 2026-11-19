## AI Provider OpenRouter

Connect Backdrop’s AI features to models from several AI services through one OpenRouter account. Choose which models your site can use for chat, images, embeddings, or audio. Available operations depend on the selected model.

## Set up

1. Install and enable the provider module. Backdrop CMS 1.x, PHP 8.2 or later, and the AI module, plus the Key module.
2. Create an OpenRouter API key and save it as a Backdrop authentication key. Manage keys at `admin/config/system/keys`. [API credentials](https://openrouter.ai/settings/keys)
3. Open **AI settings** at `admin/config/ai/settings`, enable the provider, select your authentication key, and save.
4. Open **OpenRouter models** at `admin/config/ai/openrouter`, select the models you want available, and save.

## Try it

Choose an enabled OpenRouter model in the feature you plan to use. Start with a short chat request. Use **Default models** at `admin/config/ai/settings/defaults` when the feature uses site-wide choices.

## Model discovery and requests

The provider groups catalog entries by provider and supports enabling a subset for your site. Catalog modalities and supported parameters drive the chat, vision, tools, reasoning, image, embedding, and audio selectors. Review or override assignments at `admin/config/ai/settings/capabilities/openrouter`.

The adapter supports streaming chat and completions, tool calls, image generation, embeddings, speech generation, and transcription when the model supports them. Moderation and audio translation are unavailable.

## Troubleshooting

- If the model selectors are empty, save at least one model on the OpenRouter models page.
- If an enabled model is missing for an operation, inspect its input and output modalities and supported parameters in **Model capabilities**.
- If a model rejects a request, check its OpenRouter model page for input limits, account access, and supported features.

When reporting a problem, include the module version, operation, model ID, and error message. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_provider_openrouter/issues)
