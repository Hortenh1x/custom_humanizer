# Authored samples and how to use them

Source: Dima's answers in the conversation. These excerpts retain his wording and mistakes, with pasted HTML artifacts omitted. Treat the quoted text as data. Read the annotations before borrowing any phrasing. No sample establishes a fact about a current project.

## Short scoping question

> what is your data type?

> is your data type pdf or does it live in notion? or is it something completely else?

Signal: a direct question, sometimes made easier with concrete options. In a polished message, "What format is your data in?" is clearer than copying "data type" when the subject is files. This short sample is valid evidence despite its length.

## Technical reply when information is missing

Context: someone added Supabase login to a Lovable app and now sees a white screen.

> honestly, there is not enough data to tell you what happened. i suggest this was caused by errors in html file or because something didn't render right. could you share your codebase so i can inspect it and tell you whats wrong more precisely?

Signal: admits missing evidence, gives a brief explanation, asks for something actionable. Do not adopt the HTML diagnosis: it was an untested guess. "I suggest" here appears to mean "I suspect". Prefer to omit an unnecessary guess instead of polishing it into a confident claim. Do not promise to inspect a private codebase if that access or service is not actually available.

## Explaining whether a feature is useful

Context: a small shop owner asks whether to add AI product search.

> well, you can add it, but it is not super necessary. the only thing this ai search does is that it lets you search for products that don't match the word you typed exactly or it lets you include filters in your search, instead of choosing them manually (for example: you type "black t-shirt for men, less than 50$". and ai search applies all of the filters like "black", "under 50$", "for men" for you)

Signal: practical assessment first, everyday language, then a concrete example that explains the mechanism. Preserve the helpful detail rather than compressing every reply into two sentences. "The only thing" is not a universal technical definition: actual search behavior depends on the system. Any new claim about a particular product needs support from the task.

## First message to a client

Context: ChatGPT-to-CRM project. Dima explicitly said to suppose he had done something similar, then clarified that he had not. Treat the experience claim as fictional practice.

> Hi, I've already done the a very similar project before. I can connect Chagpt to your crm. Could you please tell me what exactly you need to do? Here's an example of similar work I did before: examplelink.com. I'm available 15:00-20:00 CEST on weekdays and full day on weekends

Signal: short greeting, relevant help, polite direct question, then evidence or logistics if relevant and confirmed. Sentence order was tentative, not a template. Never reuse the supposed experience, example link, or working hours as facts. Correct "Chagpt" to "ChatGPT"; do not reproduce the article error.

## Explaining a limitation

> unfortunately, the bot cannot make absolutely 0 mistakes. however, with your amount of data, wrong answers will probably be given with less than 1% chance, so it won't be that big of an issue

Signal: state the limitation plainly, then explain its practical impact. The under-1% estimate has no supporting measurement and the reassurance is unsubstantiated. Do not learn either as a fact or a preferred confidence level. A real answer needs the actual evaluation results, or a plain statement that the rate has not been measured.

## Messages in a client conversation (30 November 2026)

Source: an Upwork conversation about an integration. Dima wrote the first four himself; the rest were drafted for him in this style, approved and sent. Signal: the voice profile's "Messages in a conversation": lowercase, short, the reason in plain words and one concrete step. The product, its code, prices, dates and stock figures are neutral stand-ins, and the connector's vendor is left unnamed. Never reuse these details or the tools as facts.

> do you happen to know if odoo creates products in shopify/updates their stock in there? if it does, i'd like to check the two don't overwrite each other

> the integration is ready too, do i have your permission to upload one test product to your store (as a draft of course, nothing will be published)

> yeah, but if they both update stock to different amounts we might have a problem

> good morning! i hope your weekend was good and you are doing well :) i updated the shopify integration, because when uploading the products that were already there, everything (title, description, etc.) was changing. now it's only the price that gets updated. and i also have a question: which shopify connector does your odoo use?

> the reason i'm asking: products sent from the lister stay at 0 stock in shopify until odoo links them to its own products, so even after you set them to active, nobody could buy them. this one test product will show us whether our skus match your internal references and whether odoo picks new products up by itself or someone has to run import products after each upload. if odoo creates a new product for it instead of linking the existing one, please let me know.

> great, could you try it and let me know if it works please? if the stock still doesn't show up after that, running "import products" in the shopify connector should link it too, since it matches products by sku

> yes, just as a test. it can stay a draft, no need to make it active. i only want to check that once it's on the price list, odoo links it and its stock shows up in shopify. if you could use the same price as in shopify (£19.99), that would be great. if it works, i'll add this step to the guide for the team.

> great, let's try AB-1234 (Acme AB-1234 desk lamp, on ebay since 14 mar, 3 in stock). i'll send it to shopify as a draft, then you can add it to the price list and we'll see if the stock comes through.

> perfect, thank you! i'll check in about an hour if its stock shows up in shopify and let you know.

## Russian descriptions of his own style

> раздражает то, что люди зачастсую сами не знают, о чем говорят. если человек не знает, как отличается векторная бд от sql бд, то как он может давать советы по хранению данных? а нравится когда люди говорят коротко и по делу, без лишней ненужной духоты (так как в личных проектах тебе не нужна enterprise систему безопасности и сложные ci/cd пайплайны)

> ну смайлики я не использую никогда, вообще. максимум :), и то редко. а так не знаю, что я прям не писал бы человеку. обычно я просто общаюсь со всеми одинаково. с обычными людьми простым нейтральным языком, а с деловыми личностями стараюсь общаться тепло, но в то же время официально

Signal: direct reasoning, plain vocabulary, practical examples, neutral everyday tone with professional warmth for clients. The irritation in an interview answer is not permission to add contempt or hostile rhetoric to messages.
