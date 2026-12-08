# Changelog

## 0.5.12

- `comchatx.builds` no longer lists `@comchatx/cx-listing-watch`, `cx-amazon-seller`: nothing in the package uses them.

## 0.5.11

- The tarball test reads `npm pack --json` as an array or as an object keyed by the package's name.
- The pi development dependencies and `overrides` follow 1.7.0, the version cx's computer runs. The override for `@earendil-works/chord` goes: pi 1.7.0 does not install it.
- In `research/angles/returns.md`, FBA Customer Returns report (overview) (G200453320) and FBA customer returns policy (G200379860) are labelled as read through the help hub's content call, not a public GET. A plain GET on 2026-12-02 gave only the page frame and no marked copy was found, so the statements that stand on these two pages alone are marked unverified. No skill line changes.
- Not built: a lock on `report.sh`'s request folder against the same request run twice at once. No such run is recorded, and the loss would be one report written twice.

## 0.5.10

- Twenty-five skill lines that restated FBA stock or FBA fee facts keep the clause the skill acts on and point, where installed, to @comchatx/cx-amazon-stock-playbook or @comchatx/cx-amazon-finance-playbook, which hold those facts; without them the clause stands on its own.
- Reserved units in transfer between fulfilment centres are no longer said to be unsellable: Amazon's texts disagree, and the stock playbook holds both.
- Peak dates are Amazon's published arrival dates, read where the stock playbook says, not the season's playbook.
- In `research/`, each moved position names its home; the promotion performance report's roles are Brand Analytics or Selling Partner Insights, from Amazon's role mappings page read 2026-12-02; the 15% Minimum Inventory Level claim points to the stock playbook's source.

## 0.5.9

- Twelve sentences that restated a Brand Analytics report's own facts now point to the amazon-sp-api skill's references/door.md, which holds them from cx-amazon-sp-api 0.1.21; one is removed where a pointer already stood. What the skills do with the figures is unchanged.
- The effect review's Search Query Performance condition is the connection's access to the report, not the Seller Central Brand Representative role.

## 0.5.8

- `comchatx.builds[].why` names why the package needs Amazon SP-API, in both languages: "Reads your listings and reports, and sends the changes." / 「用于读取你的 listing 和报告，并提交修改。」.
- The Chinese README's "用到的数据" names the store: 「**你的亚马逊店铺**：cx 在这里读取你的 listing、报价和报告，也在这里修改 listing。」.

## 0.5.7

- The tile's mark on the Plugins page is the signed drawing.

## 0.5.6

- Each template's body is its own Try it sentence, word for word, then the words typed after the command: `/listing-create` and `/listing-review` send the model the sentence the Plugins page shows for them.
- The `listing-create` evals' prompts read as the template now expands.

## 0.5.5

- The README no longer names another plugin; what the playbook builds on is its `comchatx.builds`, each with its reason, as signed on 2026-11-18. The sentence "To have cx keep watching a listing for you, also install [Amazon Listing Watch](…)." and its Chinese are gone; `@comchatx/cx-listing-watch` is an optional entry with the reason 「用于让 cx 定期替你盯着一条 listing。」 / "Has cx keep watching a listing for you."
- "What it uses" names the account, not the plugin: 「**你的亚马逊卖家账户**：cx 在这里读取你的 listing、报价和报告，也在这里修改 listing。」 / "**Your Amazon seller account:** cx reads your listings, offers and reports there, and changes your listings there." Its Keepa line is gone; the `cx-keepa` entry carries the reason 「用于对比价格和排名的历史，以及竞品的 listing。」 / "Adds price and rank history, and rivals' listings."
- `cx-amazon-seller` is a new optional entry, with the reason 「用于让 cx 从第一条消息起就知道你在亚马逊开店。」 / "Tells cx from the start that you sell on Amazon."
- The Chinese README and the `listing-create` skill's Chinese line say 「指定站点」 where they said 「你指定的站点」, as signed on 2026-11-15.
- The two templates read as the seller's own message, as signed on 2026-11-17: `listing-create` is 「在【站点】创建 listing，按这些描述和产品资料：【描述，以及产品资料在哪】」 / "Create a listing in [marketplaces] from these words and my product's data: [description, and where the product data is]"; `listing-review` is 「检查【ASIN】这条 listing：表现如何、有什么变化、该改什么。」 / "Review [ASIN]: how it is doing, what changed, and what to change."

## 0.5.4

- The card's name is the one signed on 2026-11-17: "Amazon Listing Playbook" on the English page (`comchatx.name`) and 「亚马逊 listing 分析手册」 on the Chinese page (`comchatx.nameZh`).
- The README, in English and Chinese, calls each plugin of ours it names by the card's name signed on 2026-11-17.
- The README names each other plugin it speaks of by the card's name in its own language, a link to that plugin's page on npm, never by the npm name.

## 0.5.3

- The plugin's name is the one signed on 2026-11-11, "Amazon Listing Playbook", in `comchatx.name`.
- The Chinese line of the `listing-create` template is the signed words, 「在指定站点，按你的描述和产品资料创建 listing。」, with no slash command and no `/tenant/` path. It said 「用你自己的话和产品资料，在你指定的站点创建亚马逊 listing，例如 /listing-create US,DE 新品上架，数据在 /tenant/products/new-router/，FBA 发货。」.
- The README's sentence "Each is its own plugin, and its page gives its price." and its Chinese, 「两者各是一个插件，价格见各自的页面。」, are gone.

## 0.5.2

- The card line leads with the job: "Finds why a listing won't sell, then judges if each fix worked." in English, as npm's `description`, and 「找出 listing 卖不动的原因，改后判断是否见效。」 in Chinese, as `comchatx.about`. They said "Lets cx create and review listings, and judge changes." and 「让 cx 创建和检查 listing、分析 Buy Box，记录并评估每次修改。」.
- The README, in English and Chinese, opens on finding why a listing isn't selling and judging the change afterwards, then gives three questions to ask. Its own 「试一试」 / "Try it", whose prompts the Plugins page already shows, and "Where cx keeps things", which spoke to a developer, are gone; the research stays in the package, under `research/`.

## 0.5.1

- The package's `description`, which the Plugins page draws as the English card line, speaks to a seller: "Lets cx create and review listings, and judge changes." It said "A pi package for the work on an Amazon listing: how it performs and why, a log of each change, and how to judge one."

## 0.5.0

- cx judges when to ask you before it writes to your store, as ComChatX's decision D233 rules: no sentence of the playbook makes a step wait for your yes any more. A seller who tells cx to ask before any change has that followed.
- Each such sentence now says the fact it rested on. A preview persists nothing. A write without the preview is a real submission: Amazon checks and processes it and may refuse it, and only a later read-back shows whether buyers can find and buy the listing. A put on a SKU that exists replaces its content. A family change can delete listings and unlink every child, and names its reversal path. A new report schedule silently replaces the one before it. A description test changes the ASIN's description while it runs, and a search-terms test changes hidden data and where the ASIN can appear in search, with indexing not guaranteed.
- The change log keeps your words on a change where you gave any.
- Two open research questions on variation families no longer name a seller-approved SKU or parent as where their preview runs: a sandbox or a live one serves, since a preview persists nothing. One research question on prices no longer waits for anyone's word before its preview, for the same reason.
- Amazon's `similarItems` are candidates for the competitor set, and cx confirms what each is before tracking it, where the set used to hold only the candidates the seller had confirmed.
- The README no longer promises a yes before each write, in English or Chinese.

## 0.4.1

- The Plugins page's field names what the playbook builds on: `cx-amazon-sp-api`, required, since creating a listing reads your account there; `cx-keepa`, optional, for the Featured Offer's history and the deals and coupons an effect review weighs.

## 0.4.0

- The plugin's page now explains, in English and Chinese, what the playbook does for you and which data it uses. The notes for developers moved to `DEVELOPING.md`.
- The Try it lines read in your page's language: each template has one English sentence, and its Chinese is in `package.json`.
- Before you create a listing for a product that is not on sale yet, cx knows what Amazon has said about the three release dates (Product Site Launch Date, Offering Release Date, Merchant Release Date), and what it has not said. It reads what each date means in your store from that store's own rules, so it can ask you whether to sell now or build the listing first.
- Three habits cx can set aside when you ask: a chart is followed by a short table of its key dates and one insight; A+ is written for buyers who are deciding, and what Amazon has said about A+ text in search carries its date; a listing's text is written in each store's own language unless you ask for another, such as two languages.
- New research: `research/method/playbook-defaults.md` and positions P-listing-create-25 and 26.

## 0.3.0

- `skills/featured-offer` and its `references/` (`reads.md`, `causes.md`, `support.md`): how Amazon picks the Featured Offer, how to read whether the seller's offer holds it and why not, which causes a Listings Items write reaches and which it does not, and what the Support API reads.
- `research/method/featured-offer.md`: the facts the four angle files lacked, positions P-featured-offer-1 to 11.
- `prompts/listing-watch.md` is removed: `/listing-watch` is now the template of its own package, `@comchatx/cx-listing-watch`. `skills/listing-review/references/watch.md` stays, as the review's own.
- `package.json` gains the `comchatx` field the Plugins page reads: the card's Chinese line, its mark, section and place, and each skill's words.
- The package test loads the tarball npm would publish, and fails a copy whose `featured-offer` description is emptied.

## 0.2.0

- `skills/listing-create` and its `references/` (`request.md`, `family.md`, `answers.md`): creating a listing from the seller's data in the marketplaces the seller names, from the stores to the read-back.
- `prompts/listing-create.md`: `/listing-create <marketplaces> <your words, and where the product's data is>`.
- `research/method/listing-create.md`: the research behind it, positions P-listing-create-1 to 24; `research/README.md` gains positions R1–R10, its file row and its figures for human readers.
- A preview (`mode=VALIDATION_PREVIEW`) is sent as any read is, since it persists nothing; the open question in `research/angles/listing-content-and-health.md` and `research/README.md` is marked ruled.

## 0.1.0

- `skills/listing-review`, `skills/listing-change-log`, `skills/effect-review`, `scripts/report.sh`, `prompts/listing-review.md`, `prompts/listing-watch.md` and the research base.
