# Website chatbots: real free limits, and which ones are closing

Two tables for anyone choosing or replacing a chatbot on a website:

1. [What the free plans really include](#free-plans)
2. [Which chat tools are closing, and when](#closing-dates)

Also here: [adding a chatbot to a site built with ChatGPT Sites](#adding-a-chatbot-to-a-site-built-with-chatgpt-sites) and [to Google Sites](#adding-a-chatbot-to-google-sites)

Read from each company's own page on 27 and 28 December 2026. Plans change often, so check before you build on one.

**Who keeps this list:** I make [Saavos](https://saavos.com), one of the tools below, so I gain if you pick it. Some of the free plans here are bigger than mine.

## Free plans

| Tool | Free AI answers | Free chatbots | Cheapest paid plan, monthly |
| --- | --- | --- | --- |
| [BotPenguin](https://botpenguin.com/pricing) | 1,000 messages a month | 1 | ₹2,000 (price shown in India), for 3,000 messages |
| [Conferbot](https://www.conferbot.com/pricing) | Within 600 chats a month | 2 | $19 for 2,000 chats |
| [Chatling](https://chatling.ai/pricing) | 200 AI credits a month | 1 | $25 for 1,750 credits |
| [Saavos](https://saavos.com/pricing) (mine) | 100 messages a month, up to 5 a day | 1 | $9 for 1,000 messages, or $49 once [on AppSumo](https://appsumo.com/products/saavos/) |
| [Denser](https://denser.ai/pricing/) | 50 questions a month | 1 | $39 for 1,500 questions |
| [Tidio](https://www.tidio.com/pricing/) | 50 conversations in total, not per month | Live chat included | $39 for 50 conversations |
| [Crisp](https://crisp.chat/en/pricing/) | None | Live chat included | $45, with $5 of AI credits |
| [tawk.to](https://www.tawk.to/why-free/) | A free AI plan for low chat volume, with no number given | Live chat included | $29 for more AI chats |
| [Chatbase](https://www.chatbase.com/pricing) | No free plan, a 7-day trial | None | $40 for 700 credits |

These limits don't count the same thing. A message is one reply, a conversation can hold many, and a credit depends on the AI model.

**Which to pick**

- Most free AI answers: BotPenguin.
- Your team answers the chats: tawk.to, Crisp or Tidio.
- WhatsApp or Instagram too: BotPenguin or Conferbot.
- A bot that learns from your website, with a low first paid price: Saavos.

Longer version: [free AI chatbots compared](https://saavos.com/blog/free-ai-chatbot-for-website)

## Closing dates

| What | When | What happens on your website | Moving guide |
| --- | --- | --- | --- |
| [OpenAI Assistants API](https://developers.openai.com/api/docs/assistants/migration) | 26 August 2026 | Chat plugins and custom bots built on it stop answering | [OpenAI](https://developers.openai.com/api/docs/assistants/migration) |
| [Microsoft Teams live chat](https://mc.merill.net/message/MC1449174) | 5 October 2026 | The chat button is hidden | |
| [Chatbase free plan](https://www.chatbase.com/pricing) | October 2026 | A deleted bot leaves no chat button | |
| [OpenAI Agent Builder](https://developers.openai.com/api/docs/guides/chatkit) | 30 November 2026 | ChatKit chats that use an Agent Builder workflow need a new backend | [OpenAI](https://developers.openai.com/api/docs/guides/chatkit) |
| [OpenAI custom GPTs](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq) | 11 December 2026 | Links to your GPT show "Not Found" | [Saavos](https://saavos.com/blog/custom-gpt-vs-embedded-chatbot-2026) |
| [Botsonic](https://writesonic.com/ai-instructions) | 31 December 2026, [as reported](https://sitegpt.ai/resources/botsonic-shutting-down). Writesonic confirms the closure but gives no date | The chatbot stops | [Export guide](https://github.com/aikinley/botsonic-export), [Saavos](https://saavos.com/vs/botsonic) |
| [Drift](https://help.salesloft.com/s/article/Drift-Sunset-FAQ) | 31 January 2027, or earlier if your contract ends first | The chat widget stops | [Saavos](https://saavos.com/compare/drift) |
| [Zapier Chatbots](https://help.zapier.com/hc/en-us/articles/50639840256013) | 15 March 2027 | Embeds and chat links stop | [Saavos](https://saavos.com/compare/zapier-chatbots), [export format](https://github.com/aikinley/zapier-chatbots-export) |
| [Zendesk Chat](https://support.zendesk.com/hc/en-us/articles/10934638765466) | 31 January 2028 | Suite accounts move to Zendesk messaging. Chat-only plans can't move yet | [Zendesk](https://support.zendesk.com/hc/en-us/articles/10837219795226), [Saavos](https://saavos.com/compare/zendesk-chat) |

Not sure which chat tool your website uses? This [free checker](https://saavos.com/tools/website-chatbot-checker) reads the page and names it, with no sign-up.

## Adding a chatbot to a site built with ChatGPT Sites

OpenAI's site builder has no chatbot setting, but you can ask ChatGPT to add one line of code to every page. On 28 December 2026 I checked 16 public ChatGPT Sites, most of them small businesses:

- None blocked a chatbot's code.
- 15 had text that a chatbot can read. The other loads its text in a way a page reader can't see.
- I found no chatbot on any of them. 12 linked to WhatsApp.

The message to paste, and what to check afterwards: [chatbot on a ChatGPT Site](https://saavos.com/integrations/chatgpt-sites). It's my guide and uses Saavos, but the message works for any chatbot that installs with one script tag.

## Adding a chatbot to Google Sites

Most chatbots give you a line of code for a floating button. In Google Sites that code runs inside a small frame, so the button stays trapped there. I tested this with my own chatbot on 28 December 2026.

What works is a chat page with its own web address:

1. In the editor, choose **Insert**, then **Embed**, then **By URL**.
2. Paste the address of your chatbot's full-page or embed view. It has to allow being shown inside another site.
3. Make the box tall enough for a conversation, then publish.

The chat then sits in the page, so visitors see it only on the pages where you add it. I checked that the chat loads this way, not a full conversation. My longer guide uses Saavos: [chatbot on Google Sites](https://saavos.com/integrations/google-sites).

## Corrections

Prices or dates out of date, or a tool missing? Open an issue or a pull request with a link to the company's own page. Makers are welcome to add their own tool if they say so.
