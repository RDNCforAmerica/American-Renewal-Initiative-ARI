![American Renewal Agenda](IMG_1801.png)

# The American Renewal Agenda

*Authored by the Reform Democrats of the New Commonwealth · Published for public adoption by the American Renewal Initiative*

**A complete governing plan for the United States: 115 proposals, 16 draft bills, a thirty-year build sequence and a fiscal model you can rerun. Every cited source checked against its sentence. Every citation in the bills checked against the official U.S. Code. Free for anyone to use.**

*Fix the Foundations · Same Rules for Everyone · Build What Lasts*

115 proposals · 16 draft bills + 6 standalone measures · 1,336 sources cited · 356 pages

> The playbook behind Project 2025 came from a think tank that spent $142 million in 2024 and drew on hundreds of contributors. This plan was built by one private citizen with consumer AI, no staff and no funding, and it ships with the tools to check it.

## What you get

- **115 proposals in 14 policy areas.** Each scored proposal carries two scores, kept apart: case strength (will it work, can it be done, will it hold up in court) and agenda fit (how many people it reaches, and who gains). The reason and sources for every score are in the scoring sheet.
- **16 draft bills and 6 standalone measures.** The bills are in legislative form, each with notes for counsel and a constitutional profile. Five of the standalone measures are drafted; the sixth, on AI safety, is reserved for human authors.
- **Model executive texts** for the 23 proposals a president can start by executive action, plus two companion texts.
- **A thirty-year build sequence** with a Day-1 cabinet briefing and dependency gates, led by a Core Agenda of twelve priorities, each with support across party lines or a bipartisan record.
- **An implementation guide:** for each proposal, the offices that would act, under what law, what States and tribal governments do, when it starts, and how anyone could tell that it worked. Whatever the agenda itself does not say is marked.
- **A fiscal ledger and the model behind it:** about $0.5 trillion over ten years for the scored first two phases, Social Security aside (the model's likely range $0.4–0.9 trillion), 20,000 simulated outcomes, stress tests, and the model itself attached inside the PDF.
- **1,336 cited sources,** each checked against the sentence that cites it.

**No permission, fee, or membership required.** Run on all of it, the Core, one pillar, or a single proposal. Attribution is appreciated but not required. The work is dedicated to the public domain under [CC0 1.0](LICENSE).

## Built to be checked, not trusted

Policy documents usually ask for trust. This one ships the machinery to check it: the practices software teams use to keep large codebases honest, applied to a governing plan.

- **Every citation in the bills, traced to the official Code.** A program reads the official U.S. Code as the House's Office of the Law Revision Counsel publishes it, all 59,787 sections, after confirming the file against an independent checksum record. Every reference to federal law in the bills must point to a section that exists, is in force and contains the subsection named. The agenda cites 253 distinct sections of the Code; every one is found. Public laws are matched to the Code's source credits (one of December 2026, newer than the file, was read as enrolled), and regulations to the current Code of Federal Regulations. The check confirms where each citation points, not what the law there says or whether a bill achieves its aim; that is for legislative counsel.
- **One set of facts, enforced on every page.** The plan's facts (its counts, bill titles and years, phase dates, fiscal results and page count) live in one table generated from the documents that own them. Before release, a checker runs twenty kinds of tests across the agenda, its companion documents and every card: numbers that drift, wording retired by a decision, references to sections that don't exist, procedures used outside their legal scope, prose that no longer matches the model that produced it, and scores that do not follow their formulas.
- **A checker that is itself tested.** Twelve known errors are planted in copies of the files, and the checker has to catch all twelve. Its acceptance test is the 37 problems that GPT's reviews found in the first release, and it catches every one. Tested against changes it was not written for, placed at random in a copy of the release, it caught 41 of 55 on its first run; after the gaps that run found were closed, a fresh run caught 55 of 59, with no error on the clean files and none of the 10 harmless edits flagged. A fact changed consistently in every file and in its data is caught only by the release's checksums and the model's rebuild.
- **Every cited claim traced to its source.** Of the 1,336 cited sources, 1,229 were verified as cited and 107 corrected. Where a source did not carry its sentence, the sentence was changed. A claim table maps 501 lines to what they rest on: 499 to checked sources, 2 marked as the plan's own analysis. The source guide refuses to build if the table and the text disagree. Most sources are the court decision, statute, official record or neutral study itself, and the register rates every one, the remaining law-firm, news and advocacy pages among them.
- **Every change on the record.** Nothing in the agenda is edited by hand. Each correction is a numbered script, kept in the Build Kit as a record, and the source guide lists all 2,538 changes to the text since the first December release, each with the reason, and nearly all with what the text said before and after.
- **Numbers that rebuild themselves.** The fiscal section is generated by the model, not typed; one command, `verify.py`, rebuilds every figure and compares it with the published one. Stress tests push revenue 20 percent short, costs 20 percent high, interest 1.5 points higher, and everything wrong at once, and even the harshest case stays below the cost of the 2025 tax law.
- **Every bill tested against the Constitution and Congress's rules.** Each bill sets out its constitutional basis and where the legal risk sits, budget bills show what the Senate's Byrd rule may strike, prepared fallbacks cover most of the riskiest provisions, and every bill that changes federal taxes is numbered to start in the House, as the Origination Clause requires.
- **Attacked before release.** Eight adversarial reviews by a second AI model (GPT), each prompted to find faults, and a critical read by a separate Claude session working only from the public repository, with every finding sorted into a fix, an author decision, a note for counsel, or a disclosure, plus an internal red team that ranked every weakness by the damage it could do.

All of it is in the [Build Kit](The%20American%20Renewal%20Agenda%20-%20Build%20Kit.zip), with the law check's copy of the official Code in [`US Code Extract.zip`](US%20Code%20Extract.zip), so you can run every check yourself. In the release folder:

```
unzip "The American Renewal Agenda - Build Kit.zip" -d build-kit
unzip "US Code Extract.zip"
cd build-kit && python3 lint/check.py --all
python3 implementation/check_public.py
```

That runs the checker on the release's own files, with the law check, its twelve planted errors and its acceptance test on the first December release, whose files are in the kit (the PDFs are read with `pdftotext`, from poppler-utils). The last command checks the Implementation Guide, and the agenda's words it rests on, against the agenda.

## Built from what works

Each proposal's case strength weighs whether the policy has worked in comparable democracies and how hard it is to get there from here. The agenda carries over the lesson, not the institution, and rebuilds it from machinery American law already runs. Universal coverage is the clearest case. It takes the lesson of Germany and the Netherlands, that mixed public and private systems stay stable when money or risk is pooled across everyone, and builds it from Medicare's parts: a contribution on all wages like Medicare's hospital insurance tax, Medicare's provider agreements for the network, Medicaid's presumptive eligibility for enrolling people when they arrive for care, and Medicare's own funding warning as the financing trigger. When Medicare began in July 1966, about 18.9 million people were entitled to its hospital insurance from the first day.

## Start here

| If you have | Read |
|---|---|
| Two minutes | [One-Page Summary](The%20American%20Renewal%20Agenda%20-%20One-Page%20Summary.pdf) |
| Five minutes | [At a Glance](The%20American%20Renewal%20Agenda%20-%20At%20a%20Glance.pdf) (eight infographics) |
| Five minutes more | [The Bills, Simply](The%20American%20Renewal%20Agenda%20-%20The%20Bills%20Simply.pdf): the flagship bills in plain English; [The Agenda in Motion](The%20American%20Renewal%20Agenda%20-%20The%20Agenda%20in%20Motion.pdf): the order they move in |
| Ten minutes | [Candidate Brief](The%20American%20Renewal%20Agenda%20-%20Candidate%20Brief.pdf) |
| Half an hour | [The white paper](Project%20ARA%20White%20Paper.pdf): what Project ARA is, how it was built, how it checks itself, and what it shows |
| Where it sits politically | [Where it sits](ARA-where-it-sits.pdf): the ARA beside six political factions, track by track |
| An afternoon | Parts I–III of [the full document](The%20American%20Renewal%20Agenda.pdf), starting with the Core Agenda |
| A question about who would do it, and when | [Delivery](https://americanrenewalagenda.org/delivery/), on the website: the first 180 days, each office's part, and each proposal. The same in one file to download: the [Implementation Guide](The%20American%20Renewal%20Agenda%20-%20Implementation%20Guide.md) |
| A reason to doubt it | Part VI (the money), Part VII (the law), the [Source Reference Guide](The%20American%20Renewal%20Agenda%20-%20Source%20Reference%20Guide.md) and the [Scoring Sheet](The%20American%20Renewal%20Agenda%20-%20Scoring%20Sheet.md) |
| Plans to build your own | [Build Your Own](BUILD_YOUR_OWN.md) |

## Download

Everything is in this repository. Open any file below to read or download it, or use **Code → Download ZIP** to get all of it at once. What changed, and why, is in the [Release Notes](Release%20Notes.md).

<details>
<summary><b>Every file, and what it is</b></summary>

**The agenda**

| File | What it is |
|---|---|
| [`The American Renewal Agenda.pdf`](The%20American%20Renewal%20Agenda.pdf) | The full document. The fiscal model is attached inside the PDF (open your reader's attachments panel). |
| [`The American Renewal Agenda.md`](The%20American%20Renewal%20Agenda.md) | The same document as plain text, for searching, quoting, and reuse. |
| [`The American Renewal Agenda - Bills and Legal Review.md`](The%20American%20Renewal%20Agenda%20-%20Bills%20and%20Legal%20Review.md) | Parts VII and IX on their own: the constitutional and procedural review, and every draft bill with its notes for counsel. For readers and AI tools that cannot take the whole document at once. |
| [`The American Renewal Agenda - Implementation Guide.md`](The%20American%20Renewal%20Agenda%20-%20Implementation%20Guide.md) | Who would carry out each of the 115 proposals, and when: the first 180 days, the offices and what each carries, and each proposal's offices, law, dates, States and tribes, and measures. A plan, not an order. Easier to read [on the website](https://americanrenewalagenda.org/delivery/); this is the file to download. |
| [`The American Renewal Agenda - One-Page Summary.pdf`](The%20American%20Renewal%20Agenda%20-%20One-Page%20Summary.pdf) | The whole agenda on one page. |
| [`The American Renewal Agenda - Candidate Brief.pdf`](The%20American%20Renewal%20Agenda%20-%20Candidate%20Brief.pdf) | Four pages for candidates and staff: the ask, the twelve priorities, the fiscal case, and answers to hard questions. |
| [`The American Renewal Agenda - At a Glance.pdf`](The%20American%20Renewal%20Agenda%20-%20At%20a%20Glance.pdf) | Eight one-page infographics: the big picture, the pillars, the commitments, the first-term priorities, healthcare, the build sequence, the money, and how to check the work. |
| [`The American Renewal Agenda - Policy Areas.pdf`](The%20American%20Renewal%20Agenda%20-%20Policy%20Areas.pdf) | Fourteen cards, one per policy area: every proposal with its vehicle, phase and two scores. |
| [`The American Renewal Agenda - The Money in Full.pdf`](The%20American%20Renewal%20Agenda%20-%20The%20Money%20in%20Full.pdf) | Three cards on the fiscal case: what it costs and what pays for it, year by year and how sure, and who pays. |
| [`The American Renewal Agenda - The Agenda in Motion.pdf`](The%20American%20Renewal%20Agenda%20-%20The%20Agenda%20in%20Motion.pdf) | Four cards on the order the bills move in: the road from here, what can move before 2029, the gates and what changes the pace, and the Phase I targets. |
| [`The American Renewal Agenda - The Bills Simply.pdf`](The%20American%20Renewal%20Agenda%20-%20The%20Bills%20Simply.pdf) | Eleven cards: what the bills mean for a household, then the flagship bills in plain English. |
| [`ARA-at-a-glance-01.png`](ARA-at-a-glance-01.png) to [`-08.png`](ARA-at-a-glance-08.png) | The same eight infographics as images sized for social feeds (1080 × 1350). Free to post. |
| [`The American Renewal Agenda - Social Cards.zip`](The%20American%20Renewal%20Agenda%20-%20Social%20Cards.zip) | All 40 card images, one folder per series. Free to post. |

**Context**

| File | What it is |
|---|---|
| [`Project ARA White Paper.pdf`](Project%20ARA%20White%20Paper.pdf) / [`.md`](Project%20ARA%20White%20Paper.md) | Eleven pages on the project itself: why it was built, how one citizen working with AI produced it, how the work is checked, and what it shows about who can write a governing plan. |
| [`ARA-where-it-sits.pdf`](ARA-where-it-sits.pdf) / [`.png`](ARA-where-it-sits.png) | One page placing the ARA on the political landscape: six policy tracks, six factions, and where each one agrees or splits. |

**Checking it and building on it**

| File | What it is |
|---|---|
| [`The American Renewal Agenda - Source Map.html`](https://rdncforamerica.github.io/American-Renewal-Initiative-ARI/site/source-map.html) | An interactive map of the evidence: start from a proposal to see each claim it makes and the sources behind it, or from a source to see every claim that rests on it, with each source's tier, kind and audit status. Open it on the site, or open this file in any browser. |
| [`The American Renewal Agenda - Source Reference Guide.md`](The%20American%20Renewal%20Agenda%20-%20Source%20Reference%20Guide.md) | The 1,336 sources the agenda and its Scoring Sheet cite. Each has a link, what it says, where it is cited and its audit status. A claim table shows what each paragraph rests on, and every correction is listed. |
| [`The American Renewal Agenda - Scoring Sheet.md`](The%20American%20Renewal%20Agenda%20-%20Scoring%20Sheet.md) | Every score in the agenda: the five measures for each scored proposal, with the reason and sources for each, and the two scores and bands they make. |
| [`The American Renewal Agenda - Fiscal Model.zip`](The%20American%20Renewal%20Agenda%20-%20Fiscal%20Model.zip) | The program, inputs, workbook, and results behind Part VI, with its tests, its checksums and a command that rebuilds every output and compares it with the published one. |
| [`The American Renewal Agenda - Build Kit.zip`](The%20American%20Renewal%20Agenda%20-%20Build%20Kit.zip) | The scripts that build and check the document: the consistency checker and its self-test, the check of every bill citation against the U.S. Code, the source audit tools, the scoring record, the data behind the Implementation Guide, and the revision record. |
| [`US Code Extract.zip`](US%20Code%20Extract.zip) | The parts of the official U.S. Code (release point 119-149) that the law check reads: an index of all 59,787 sections and their headings, the full text of the 253 sections the agenda cites, and the scripts that built them from the House's official file. |
| [`BUILD_YOUR_OWN.md`](BUILD_YOUR_OWN.md) | How to use this repository to build your own platform, step by step, written for people and for the AI helping them. |
| [`Release Notes.md`](Release%20Notes.md) | What changed and why. |
| [`LICENSE`](LICENSE) | CC0 1.0 Universal: the project's own work is dedicated to the public domain. |
| [`SHA256SUMS`](SHA256SUMS) | The SHA-256 checksum of every other file in the release: `sha256sum -c SHA256SUMS` confirms your copies are the published ones, and the Build Kit's check does the same. |

**Images**

| File | What it is |
|---|---|
| [`IMG_1800.png`](IMG_1800.png) / [`IMG_1801.png`](IMG_1801.png) | The ARA logo (square) and the banner at the top of this page. |

</details>

## How the full document is organized

| Section | Parts | What's in it |
|---|---|---|
| The Case | I–II | The argument, the principles, and the six commitments |
| The Platform | III–V | The Core Agenda, all 115 proposals at a glance, the implementation sequence, and each proposal in depth |
| The Analysis | VI–VII | The fiscal case, and the constitutional and procedural review |
| The Texts | VIII–IX | Model executive actions and the draft bills, each with notes for counsel |
| Reference | X–XII | Scoring method, source register, method and authorship, and glossary |

## The money, briefly

- **Added to deficits over ten years:** the scored proposals of the agenda's first two phases, the Social Security bill aside, add about $0.5 trillion to deficits over FY2030–2039, interest included (the model's likely range is $0.4–0.9 trillion, its middle result about $0.6 trillion); the total would be about $0.9 trillion without the Medicare payment offsets, and about $1.9 trillion without the general revenue the BWDS Act raises for the series (Title VI). That title's surtax on high incomes rises half a point a year, up to 4%, while the bills it covers add to deficits before interest; it reaches the cap by FY2038 in the central case. The agenda is still not deficit-neutral: the yearly effect is about $31 billion in 2039, and a thirty-year projection in Part VI, carrying every line forward with no new policy, puts the added debt near 2 points of GDP by 2059 (the model's likely range 0.4–4.7). At the cap a gap of up to about 0.06% of GDP a year remains before interest, still rising when the projection ends in 2059, so Treasury's report of further options (Sec. 606) is due from about FY2039; and the model assumes surtax receipts scale with the rate, though people respond more to higher rates. The Social Security bill, which has its own ledger, the few proposals not yet scored, and universal coverage, planned for Phase III, are outside the total; universal coverage has its own contribution and no cost estimate yet for this design. For comparison, CBO puts the 2025 tax law at $4.1 trillion over FY2025–2034, or about $5.0 trillion moved into the same window; even with every line at its worst at once, the agenda's scored proposals come to about $2.9 trillion.
- **Taxes:** the corporate rate rises from 21% to 23%, U.S. companies' foreign income is taxed at the full rate, billionaires' gains on traded assets are taxed as income each year, large gains are taxed at gift or death whatever the owner's income, and the largest digital platforms and AI companies pay levies. Individual income-tax rates do not rise, with four exceptions at the top: a surtax of 2%, rising to at most 4% while the bills it covers add to deficits, on income above $300,000 for a single filer or $600,000 for a couple; carried interest, the share of an investment fund's profits that goes to its managers, taxed at the same rates as wages above those same lines; the 3.8% investment income tax on the business income of owners who actively run a partnership or S corporation and earn over $200,000 ($250,000 for couples), as the self-employed at that level already pay; and capital gains and dividends taxed at the same rates as wages on income above $1 million. A fifth, a surcharge on high earners' gains from AI companies, is held in reserve. Taxes on legal cannabis, digital platforms and AI companies could reach buyers at any income. Payroll contributions do rise, in three places: a paid-leave premium, estimated at under 1% of wages, in Phase II; the Social Security tax on earnings above $250,000, which reaches some people below the income-tax lines above; and, if universal coverage starts in Phase III, a healthcare contribution on all wages, like Medicare's hospital insurance tax, in place of premiums for people in the Fund; households up to 150% of the poverty line get the worker's share back, a worker on Medicare pays no share, and a worker who keeps their own employer's plan pays none until their age band opens. Its rate is the largest value left for Congress to set.
- **Social Security:** the payroll tax applies to earnings above $250,000. That would close about 57% of the long-range gap if begun in 2027, somewhat less from the bill's later start, and it cuts no current benefit.

To check it yourself:

```
unzip "The American Renewal Agenda - Fiscal Model.zip" && cd fiscal-model
pip install -r requirements.txt  # the versions that produced the published numbers
python3 verify.py                # rebuilds every output in a scratch folder and compares
python3 fiscal_model.py          # rebuilds the tables in place
python3 long_run.py              # the thirty-year projection
python3 gen_part6.py             # rebuilds the text of Part VI
```

Every amount, factor, and source number lives in `ara_fiscal_inputs.json`. Change an assumption and rerun to see what happens to the totals.

## How it was made

One private citizen with no staff, funding, or institution set the direction and made every policy call. Claude (Anthropic) did most of the research, drafting, and legal and fiscal analysis, and built the checking tools. GPT (OpenAI) was used as a second AI model for adversarial review, prompted to find what was wrong. Legislation on AI safety is reserved for human drafters.

## The fine print

- **The bills are drafts.** Parts of about forty proposals are still to be drafted (Part V says which), and amounts, rates, thresholds, and dates marked `[TBD]` are left open: some are policy choices for sponsors and Congress, the rest technical or fiscal values for legislative counsel, CBO, and JCT. The universal coverage bill sets which program pays first; its operating agreements with Medicare, Medicaid, TRICARE, the VA, and the Indian Health Service are still to be written, and the legal basis of its State contribution is for counsel to settle (Part VII).
- **The fiscal review follows CBO's conventions, names its exceptions and shows its work,** but only CBO and the Joint Committee on Taxation produce official scores.
- **Not legal advice.** No government or legislative counsel has reviewed the texts. Each bill says where its legal risks are.
- **Not a party platform or an organization to join.**
- **One of the two scores carries the agenda's values.** Agenda fit gives more weight to benefits that reach lower- and middle-income households, so proposals built on other values score lower on it by design. Case strength leaves that value out: its evidence comes from the 38 OECD democracies, U.S. States and cities, and rigorous studies, weighed by quality. Proposals one band apart are ties (Part X).
- **Public domain.** The project's own work is dedicated to the public domain under CC0 1.0 ([LICENSE](LICENSE)). Material from others that it quotes keeps its own terms.
- **The checks prove the files agree** with each other, with the model, and with the law. Whether the policies are right is for you to argue.

Facts, figures, and legal status are current as of October 2026 unless a later date is given. Every source the agenda cites was checked against the sentence that cites it in November and December 2026, and every citation in the bills against the official U.S. Code; the Source Reference Guide lists each correction.

## Check it, argue with it, fork it

This document is meant to be checked and argued with.

- **Found an error?** Open an issue. Name the page or part, quote the claim, and give the source that contradicts it. Corrections backed by evidence get made and recorded.
- **Disagree with a policy?** Also welcome. Open an issue and make the case.
- **Want your own version?** Fork it. Take what works, fix what doesn't, and publish it. Start with [Build Your Own](BUILD_YOUR_OWN.md).

---

**Public document. Free to distribute. The ideas belong to anyone willing to fight for them.**
