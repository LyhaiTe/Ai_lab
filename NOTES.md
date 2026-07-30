# Lab notes

*Fill this in as you go — it's part of your submission (Lab 0).*

## Statelessness
When I used only the latest message, the model treated it like a fresh prompt and did not have access to earlier context. When I included the full conversation history, it could reference what had already been said and respond more naturally. In the code-review example, the answer was still basically the same because there was no code to review either way.

## Temperature
With `--temp 0.2`, the response was more focused and predictable. With `--temp 1.3`, the wording was still similar but a bit more varied and expressive. The difference was noticeable but not dramatic on the same prompt.

## Tokens
Longer prompts used more tokens. In one example, the short prompt used 45 prompt tokens and 47 completion tokens for 92 total, while a longer prompt used 66 prompt tokens and 142 completion tokens for 208 total. That showed that longer prompts and longer responses increase token usage quickly.

## Anything that surprised you or broke
The first run failed because the environment was missing the `python-dotenv` dependency, so I had to install the packages from `requirements.txt` before the chatbot would run. After that, the app worked normally.
