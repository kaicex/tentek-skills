# Tentek Skills

Nine skills for **Claude Code and Codex**. Research what people search for in Yandex, draft articles for Russian publishing platforms and make visuals for your campaign.

[Wordstat Bridge](#wordstat-bridge) · [Tentek Poster](#tentek-poster) · [Tentek Image](#tentek-image) · [По-русски](#по-русски)

## Install

[Install skills and MCP together / Установить навыки вместе с MCP](https://github.com/kaicex/tentek-plugins) · Claude Code & Codex. Choose this plugin or the standalone skills below to avoid duplicate setup.

Run in your project folder. Choose the skills and agents when prompted.

```sh
npx skills add kaicex/tentek-skills
```

Install just the keyword research skill for both clients:

```sh
npx skills add kaicex/tentek-skills --skill wordstat-keywords -a claude-code codex
```

For manual setup, copy one folder from [skills](skills) to `.claude/skills/` or `.agents/skills/` in your project. Start a new session. If you already installed the same skill from its product repository, keep one copy.

Try `/wordstat-keywords` in Claude Code or `$wordstat-keywords` in Codex, followed by a request. Each folder contains instructions and launcher metadata. Install the matching MCP separately for live actions.

## Wordstat Bridge

[![Wordstat Bridge](assets/wordstat-marquee-1400x560.jpg)](https://tentek.pro/wordstat?utm_source=github&utm_medium=skills&utm_campaign=tentek-skills)

[Setup and demo](https://tentek.pro/wordstat?utm_source=github&utm_medium=skills&utm_campaign=tentek-skills) · [MCP guide](https://github.com/kaicex/wordstat-bridge)

For live search data, connect the extension and local MCP server, then sign in to Yandex Wordstat in your browser. Keep the region and dates with every result.

### [Yandex Wordstat demand analysis](skills/wordstat-demand/SKILL.md)

Compare broad and exact search volumes, check seasonal peaks and choose a demand test. [Example guide in Russian](https://tentek.pro/articles/product-demand-wordstat?utm_source=github&utm_medium=skills&utm_campaign=wordstat-demand)

> Compare flower delivery queries in Kazan across full months. Show seasonal spikes separately.

### [SEO keyword research and clustering](skills/wordstat-keywords/SKILL.md)

Group Yandex Wordstat keywords by search intent and map them to landing pages. [Example guide in Russian](https://tentek.pro/articles/semantic-core-wordstat?utm_source=github&utm_medium=skills&utm_campaign=wordstat-keywords)

> Group queries for a florist in Kazan that closes at 8 pm. Separate unsupported delivery hours.

### [Market niche comparison](skills/wordstat-niches/SKILL.md)

Compare product categories using regional Yandex search data and flag misleading phrases. [Example guide in Russian](https://tentek.pro/articles/niche-comparison-wordstat?utm_source=github&utm_medium=skills&utm_campaign=wordstat-niches)

> Compare bridal bouquets and boxed flowers in Kazan. Suggest one experiment.

## Tentek Poster

[![Tentek Poster](assets/tentek-marquee.jpg)](https://tentekposter.ru?utm_source=github&utm_medium=skills&utm_campaign=tentek-skills)

[Setup and demo](https://tentekposter.ru?utm_source=github&utm_medium=skills&utm_campaign=tentek-skills) · [MCP guide](https://github.com/kaicex/tentek-poster-releases)

Draft in chat without an account. Saving a draft on a platform needs the extension, MCP server and a signed-in account. Saving may upload attachments. These skills do not publish posts.

### [Article drafting for vc.ru and Dzen](skills/poster-article/SKILL.md)

Turn notes into a single sourced article and flag claims that still need evidence. [Example guide in Russian](https://tentekposter.ru/blog/dzen-draft-automation?utm_source=github&utm_medium=skills&utm_campaign=poster-article)

> Turn my notes into a vc.ru draft. List missing evidence outside the article.

### [AI cross-posting for vc.ru and Dzen](skills/poster-crosspost/SKILL.md)

Adapt one article for multiple audiences while keeping facts and links consistent. [Example guide in Russian](https://tentekposter.ru/blog/vc-dzen-adaptation?utm_source=github&utm_medium=skills&utm_campaign=poster-crosspost)

> Show a business case for vc.ru and a consumer guide for Dzen side by side. Keep both in chat.

### [Content repurposing for TenChat and Setka](skills/poster-repurpose/SKILL.md)

Condense a long article into a short social post that fits platform limits. [Example guide in Russian](https://tentekposter.ru/blog/article-to-setka?utm_source=github&utm_medium=skills&utm_campaign=poster-repurpose)

> Adapt my case study for Setka. Keep one example and a link to the original.

## Tentek Image

[![Tentek Image](assets/tentek-marquee.png)](https://tentek.pro/claude-image?utm_source=github&utm_medium=skills&utm_campaign=tentek-skills)

[Setup and demo](https://tentek.pro/claude-image?utm_source=github&utm_medium=skills&utm_campaign=tentek-skills) · [MCP guide](https://github.com/kaicex/tentek-image-releases)

Prompts work in chat. Rendering uses the local MCP server and your connected ChatGPT or Gemini account. Only share references you can send to that provider. Automatic splitting and background removal require Pro.

### [AI icon sets for Figma and the web](skills/image-icon-set/SKILL.md)

Design consistent interface icons on one sheet and check individual PNG exports. [Example guide in Russian](https://tentek.pro/articles/icons-with-ai?utm_source=github&utm_medium=skills&utm_campaign=image-icon-set)

> Create four matching icons for a bouquet, courier, calendar and gift. Leave space between objects.

### [Editorial cover images](skills/image-cover/SKILL.md)

Compose a hero image with room for a headline and check mobile cropping. [Example guide in Russian](https://tentek.pro/articles/ai-article-cover?utm_source=github&utm_medium=skills&utm_campaign=image-cover)

> Create a wide cover with tulips on the right and a quiet dark area for the headline.

### [AI advertising creative variants](skills/image-ad-variants/SKILL.md)

Prepare a controlled A/B comparison of two ad visuals and flag unintended differences. [Example guide in Russian](https://tentek.pro/articles/ai-banner-ab?utm_source=github&utm_medium=skills&utm_campaign=image-ad-variants)

> Create two flower shop banners. Change only the background and report any other differences.

## По-русски

Запустите `npx skills add kaicex/tentek-skills` в папке проекта. Выберите нужные навыки и клиент. После установки откройте новую сессию. Для получения данных, сохранения на площадке или генерации картинки подключите соответствующий MCP по ссылке выше.

| Навык | Пример запроса |
| --- | --- |
| [Оценка спроса в Яндексе](skills/wordstat-demand/SKILL.md) | Проверь спрос на доставку цветов в Казани и отдели сезонные пики от обычных месяцев. |
| [Семантическое ядро](skills/wordstat-keywords/SKILL.md) | Собери ядро для доставки цветов в Казани. Магазин работает до 20 часов. |
| [Сравнение ниш](skills/wordstat-niches/SKILL.md) | Сравни в Казани букеты невесты и цветы в коробке. Какую категорию проверить первой? |
| [Черновик статьи](skills/poster-article/SKILL.md) | Собери из заметок статью для vc.ru и выдели вопросы, которые нужно уточнить до сохранения. |
| [Кросспостинг статей](skills/poster-crosspost/SKILL.md) | Подготовь версии моего кейса для vc.ru и Дзена, покажи обе в чате. |
| [Адаптация лонгрида](skills/poster-repurpose/SKILL.md) | Сделай из статьи короткий пост для Сетки. Оставь один пример и ссылку на оригинал. |
| [Набор иконок](skills/image-icon-set/SKILL.md) | Нарисуй четыре иконки для доставки цветов — букет, курьер, календарь и подарок. |
| [Обложка статьи](skills/image-cover/SKILL.md) | Нарисуй обложку статьи о спросе на цветы. Букет справа, слева место под заголовок. |
| [Рекламные креативы](skills/image-ad-variants/SKILL.md) | Подготовь два варианта баннера для цветочного магазина. Поменяй только фон. |

## License

The [MIT License](LICENSE) covers only the skill instructions and launcher metadata in `skills/`. Images, branding, product code, browser extensions and MCP servers are excluded.

Лицензия MIT распространяется только на инструкции и метаданные навыков в `skills/`. Изображения, бренды, код продуктов, расширения и MCP-серверы в неё не входят.
