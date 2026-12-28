![American Renewal Agenda](ARA-banner.png)

# The American Renewal Agenda

*Published under the name of the Reform Democrats of the New Commonwealth, for public adoption by the American Renewal Initiative*

**A complete governing plan for the United States: 115 proposals, 16 draft bills, a thirty-year build sequence and a fiscal model you can rerun. Every cited source checked against its sentence. Every citation in the bills checked against the official U.S. Code. Free for anyone to use.**

*Fix the Foundations · Same Rules for Everyone · Build What Lasts*

115 proposals · 16 draft bills + 6 standalone measures · 1,467 sources cited · 434 pages

For AI agents: [start here](https://github.com/RDNCforAmerica/American-Renewal-Initiative-ARI/blob/main/AGENTS.md).

> The playbook behind Project 2025 came from a think tank that spent $142 million in 2024 and drew on hundreds of contributors. This plan was built by one private citizen with consumer AI, no staff and no funding, and it ships with the tools to check it.

## What you get

- **115 proposals in 14 policy areas.** Each scored proposal carries two scores, kept apart: case strength (will it work, can it be done, will it hold up in court) and agenda fit (how many people it reaches, and who gains). The reason and sources for every score are in the scoring sheet.
- **16 draft bills and 6 standalone measures.** The bills are in legislative form, each with notes for counsel and a constitutional profile. Five of the standalone measures are drafted; the sixth, on AI safety, is reserved for human authors.
- **Model executive texts** for the 23 proposals a president can start by executive action, plus two companion texts.
- **A thirty-year build sequence** with a Day-1 cabinet briefing and dependency gates, led by a Core Agenda of twelve priorities, each with support across party lines or a bipartisan record.
- **An implementation guide:** for each proposal, the offices that would act, under what law, what States and tribal governments do, when it starts, and how anyone could tell that it worked. Whatever the agenda itself does not say is marked.
- **A fiscal ledger and the model behind it:** about $495 billion added to deficits over ten years by the scored proposals of the first two phases if every estimate comes true, about $660 billion in the middle of all outcomes, Social Security aside; 20,000 simulated outcomes, stress tests, and the model itself attached inside the PDF.
- **1,467 cited sources,** each checked against the sentence that cites it.

**No permission, fee, or membership required.** Run on all of it, the Core, one pillar, or a single proposal. Attribution is appreciated but not required. The work is dedicated to the public domain under [CC0 1.0](LICENSE).

## Built to be checked, not trusted

Policy documents usually ask for trust. This one ships the machinery to check it: the practices software teams use to keep large codebases honest, applied to a governing plan.

- **Every citation in the bills, traced to the official Code.** A program reads the official U.S. Code as the House's Office of the Law Revision Counsel publishes it, all 59,787 sections, after confirming the file against an independent checksum record. Every reference to federal law in the bills must point to a section that exists, is in force and contains the subsection named. The agenda cites 441 distinct sections of the Code; every one is found. Public laws are matched to the Code's source credits (one of December 2026, newer than the file, was read as enrolled), and regulations to the current Code of Federal Regulations. The check confirms where each citation points, not what the law there says or whether a bill achieves its aim; that is for legislative counsel.
- **One set of facts, enforced on every page.** The plan's facts (its counts, bill titles and years, phase dates, fiscal results and page count) live in one table generated from the documents that own them. Before release, a checker runs 30 kinds of tests across the agenda, its companion documents and every card: numbers that drift, wording retired by a decision, references to sections that don't exist, procedures used outside their legal scope, prose that no longer matches the model that produced it, and scores that do not follow their formulas.
- **A checker that is itself tested.** It has to catch 37 known errors, planted one at a time in copies of the files. Its acceptance test is the 37 problems that GPT's reviews found in the first release, and it catches every one. Tested against changes it was not written for, placed at random in a copy of the release, it caught 41 of 55 on its first run; after the gaps that run found were closed, a fresh run caught 54 of 54, with no error on the clean files and none of the 10 harmless edits flagged. A fact changed consistently in every file and in its data is caught only by the release's checksums and the model's rebuild.
- **Every cited claim traced to its source.** Of the 1,467 cited sources, 1,360 were verified as cited and 107 corrected. Where a source did not carry its sentence, the sentence was changed. A claim table maps 623 lines to what they rest on: 622 to checked sources, 1 marked as the plan's own analysis. The source guide refuses to build if the table and the text disagree. Most sources are the court decision, statute, official record or neutral study itself, and the register rates every one, the remaining law-firm, news and advocacy pages among them.
- **Every change on the record.** Nothing in the agenda is edited by hand. Each correction is a numbered script, kept in the Build Kit as a record. The kit also lists all 4,747 changes to the text since the first December release, each with the reason, and nearly all with what the text said before and after.
- **Numbers that rebuild themselves.** The fiscal section is generated by the model, not typed; one command, `verify.py`, rebuilds its figures from the inputs and compares them with the published ones. Three parts have programs and tests of their own: the count of families for childcare, the tables on who gains and who pays, and the estimate of universal coverage. Stress tests push revenue 20 percent short, costs 20 percent high, interest 1.5 points higher, and everything wrong at once, and even the harshest case for the ledger stays below the cost of the 2025 tax law in the same ten years ($3.9 trillion against about $5.0 trillion).
- **Every bill tested against the Constitution and Congress's rules.** Each bill sets out its constitutional basis and where the legal risk sits, budget bills show what the Senate's Byrd rule may strike, prepared fallbacks cover most of the riskiest provisions, and every bill that changes federal taxes is numbered to start in the House, as the Origination Clause requires.
- **Attacked before release.** Eight adversarial reviews by a second AI model (GPT), each prompted to find faults, and a critical read by a separate Claude session working only from the public repository, with every finding sorted into a fix, an author decision, a note for counsel, or a disclosure, plus an internal red team that ranked every weakness by the damage it could do.

All of it is in the [Build Kit](The%20American%20Renewal%20Agenda%20-%20Build%20Kit.zip), with the law check's copy of the official Code, so you can run every check yourself. In the release folder:

```
unzip "The American Renewal Agenda - Build Kit.zip" -d build-kit
cd build-kit && python3 lint/check.py --all      # about four minutes
python3 implementation/check_public.py
```

That runs the checker on the release's own files, with the law check, its 37 planted errors and its acceptance test on the first December release, whose files are in the kit (the PDFs are read with `pdftotext`, from poppler-utils). The last command checks the Implementation Guide, and the agenda's words it rests on, against the agenda.

## Built from what works

Each proposal's case strength weighs whether the policy has worked in comparable democracies and how hard it is to get there from here. The agenda carries over the lesson, not the institution, and rebuilds it from machinery American law already runs. Universal coverage is the clearest case. It takes the lesson of Germany and the Netherlands, that mixed public and private systems stay stable when money or risk is pooled across everyone, and builds it from Medicare's parts: a contribution on all wages like Medicare's hospital insurance tax, Medicare's provider agreements for the network, Medicaid's presumptive eligibility for enrolling people when they arrive for care, and Medicare's own funding warning as the financing trigger. When Medicare began in July 1966, about 18.9 million people were entitled to its hospital insurance from the first day.

## Start here

| If you have | Read |
|---|---|
| Two minutes | [One-Page Summary](The%20American%20Renewal%20Agenda%20-%20One-Page%20Summary.pdf) |
| Five minutes | [At a Glance](The%20American%20Renewal%20Agenda%20-%20At%20a%20Glance.pdf): eight cards on the whole agenda, then eleven that explain the bills in plain English |
| Ten minutes | [Candidate Brief](The%20American%20Renewal%20Agenda%20-%20Candidate%20Brief.pdf) |
| Half an hour | [The white paper](Project%20ARA%20White%20Paper.pdf): what Project ARA is, how it was built, how it checks itself, and what it shows |
| An afternoon | Parts I–III of [the full document](The%20American%20Renewal%20Agenda.pdf), starting with the Core Agenda |
| Where it sits politically | [Where it sits](https://americanrenewalagenda.org/where-it-sits/), on the website: the ARA beside six political factions, track by track |
| A question about who would do it, and when | [Delivery](https://americanrenewalagenda.org/delivery/), on the website: the first 180 days, each office's part, and each proposal. The same in one file to download: the [Implementation Guide](The%20American%20Renewal%20Agenda%20-%20Implementation%20Guide.md) |
| A reason to doubt it | Part VI (the money), Part VII (the law), the [Source Reference Guide](The%20American%20Renewal%20Agenda%20-%20Source%20Reference%20Guide.md), the [Scoring Sheet](The%20American%20Renewal%20Agenda%20-%20Scoring%20Sheet.md), and the [Source Map](https://americanrenewalagenda.org/source-map/) on the website, which follows any claim to its sources |
| Plans to build your own | [Build Your Own](BUILD_YOUR_OWN.md) |

## Download

Everything is in this repository. Open any file below to read or download it, or use **Code → Download ZIP** to get all of it at once. What changed, and why, is in the [Release Notes](Release%20Notes.md).

<details>
<summary><b>Every file, and what it is</b></summary>

**The agenda**

| File | What it is |
|---|---|
| [`The American Renewal Agenda.pdf`](The%20American%20Renewal%20Agenda.pdf) | The full document. The fiscal model is attached inside it (open your reader's attachments panel). |
| [`The American Renewal Agenda.md`](The%20American%20Renewal%20Agenda.md) | The same text, for searching, quoting and AI tools. |
| [`The American Renewal Agenda - Bills and Legal Review.md`](The%20American%20Renewal%20Agenda%20-%20Bills%20and%20Legal%20Review.md) | Parts VII and IX on their own, for readers and AI tools that cannot take the whole document at once. |
| [`The American Renewal Agenda - Implementation Guide.md`](The%20American%20Renewal%20Agenda%20-%20Implementation%20Guide.md) | Who would carry out each proposal, and when. A plan, not an order. Easier to read [on the website](https://americanrenewalagenda.org/delivery/). |

**Short versions**

| File | What it is |
|---|---|
| [`The American Renewal Agenda - One-Page Summary.pdf`](The%20American%20Renewal%20Agenda%20-%20One-Page%20Summary.pdf) | The whole agenda on one page. |
| [`The American Renewal Agenda - Candidate Brief.pdf`](The%20American%20Renewal%20Agenda%20-%20Candidate%20Brief.pdf) | Four pages for candidates and staff: the ask, the twelve priorities, the fiscal case, and answers to hard questions. |
| [`The American Renewal Agenda - At a Glance.pdf`](The%20American%20Renewal%20Agenda%20-%20At%20a%20Glance.pdf) | Nineteen cards: eight on the whole agenda, and eleven that explain the bills in plain English. |
| [`The American Renewal Agenda - Social Cards.zip`](The%20American%20Renewal%20Agenda%20-%20Social%20Cards.zip) | The nineteen cards as pictures. Free to post. |
| [`Project ARA White Paper.pdf`](Project%20ARA%20White%20Paper.pdf) | Why the project was built, how one citizen working with AI produced it, and how the work is checked. |
| [`Project ARA White Paper.md`](Project%20ARA%20White%20Paper.md) | The same text, for searching, quoting and AI tools. |

**Checking it and building on it**

| File | What it is |
|---|---|
| [`The American Renewal Agenda - Source Reference Guide.md`](The%20American%20Renewal%20Agenda%20-%20Source%20Reference%20Guide.md) | The 1,467 sources the agenda and its Scoring Sheet cite: a link to each, what it says, where it is cited and what the check found. A claim table shows what each paragraph rests on. |
| [`The American Renewal Agenda - Scoring Sheet.md`](The%20American%20Renewal%20Agenda%20-%20Scoring%20Sheet.md) | Every score, with the reason and sources for each. |
| [`The American Renewal Agenda - Fiscal Model.zip`](The%20American%20Renewal%20Agenda%20-%20Fiscal%20Model.zip) | The program, inputs, workbook and results behind Part VI, with a command that rebuilds them. |
| [`The American Renewal Agenda - Build Kit.zip`](The%20American%20Renewal%20Agenda%20-%20Build%20Kit.zip) | The scripts that build and check the document, the official text of the 441 sections of the U.S. Code it cites, the programs behind the estimate of universal coverage, the count of families for childcare, and the tables on who gains and who pays, the data behind the Implementation Guide, and the record of every change. |
| [`BUILD_YOUR_OWN.md`](BUILD_YOUR_OWN.md) | How to build a platform of your own this way, written for people and for the AI helping them. |
| [`Release Notes.md`](Release%20Notes.md) | What is new, and where the files of the last release have gone. |
| [`LICENSE`](LICENSE) | CC0 1.0 Universal: the project's own work is dedicated to the public domain. |
| [`SHA256SUMS`](SHA256SUMS) | The checksum of every other file: `sha256sum -c SHA256SUMS` confirms that your copies are the published ones. |

**Images**

| File | What it is |
|---|---|
| [`ARA-logo.png`](ARA-logo.png) / [`ARA-banner.png`](ARA-banner.png) | The ARA logo (square) and the banner at the top of this page. |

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

- **Added to deficits over ten years:** about $495 billion over FY2030–2039 if every estimate comes true, and about $660 billion in the middle of all outcomes, interest included, by the scored proposals of the agenda's first two phases, the Social Security bill aside. Seven outcomes in ten cost more than the first number; the model's likely range is $0.2–1.1 trillion. The agenda does not pay for itself. In 2039 it adds $52 billion with interest, about 0.1% of GDP.
- **What would make it more:** if the second budget bill never passes, the total is about $0.8 trillion. Without the Medicare savings it is $943 billion, without the tax on companies' foreign profits $1.10 trillion, and without the two taxes on high incomes in the second budget bill (BWDS Act Title VI) $1.33 trillion. In a slump like that of 2008 it is $1.1 to $1.5 trillion, and in one half again as deep $1.9 to $2.3 trillion, because the plan's own taxes fall too. With every line at its worst at once it is about $3.9 trillion. For comparison, CBO puts the 2025 tax law at $4.1 trillion over FY2025–2034, or about $5.0 trillion moved into the same window.
- **After the ten years:** Part VI carries every line forward to 2059 with no new policy: a projection, not an estimate. From 2040 to 2055 the plan, universal coverage aside, stays close to balance before interest; then health and childcare costs pull away, and by 2059 the added debt is about 1.1 points of GDP. The projection lets recession help end after fiscal 2039, as its bill says. If Congress renews it, the added debt is 2.2 points.
- **Not in the total:** the Social Security bill, which has its own ledger and costs the rest of the budget at least about $0.5 trillion in income tax; twenty-one items without an estimate; and universal coverage, planned for Phase III, which has its own contribution; general revenue pays most of the rest, about 70% of the first year at an example rate of 8% of pay. By this agenda's own estimate, not an official one, its Fund would pay $1.5 trillion to $2.1 trillion in a full year at 2026 prices, the lower amount only if hospitals and doctors were paid at Medicare's rates, most of it in place of premiums, bills and Medicaid.
- **Taxes:** companies pay the most. The corporate rate rises from 21% to 28%, below the 35% top rate in force before 2018 and for companies of every size, and U.S. companies' foreign profits are taxed at the full rate, both from 2030. Billionaires' new gains on traded assets are taxed as income each year, large gains are taxed at gift or death whatever the owner's income, and the largest digital platforms and AI companies pay levies. Individual income-tax rates stay as they are, with four exceptions at the top: a surtax on income above $300,000 for a single filer or $600,000 for a couple, at rates the law sets (2% for 2033, rising to 4% for 2037 and 5% from 2041); carried interest, the share of an investment fund's profits that goes to its managers, taxed at the same rates as wages above those same lines; the 3.8% investment income tax on the business income of owners who actively run a partnership or S corporation, above the same lines too; and capital gains and dividends taxed at the same rates as wages on income above $1 million, except, once in an owner's lifetime, up to $5 million from the sale of a family business. A fifth exception, a surcharge on high earners' gains from AI companies, is held in reserve. Taxes on legal cannabis, digital platforms and AI companies could reach buyers at any income. Payroll contributions do rise, in three places: a paid-leave contribution from 2033, an estimated 50 cents for each $100 of pay, half from the worker and half from the employer; the Social Security tax on earnings above $250,000, which reaches some people below the income-tax lines above; and, if universal coverage starts in Phase III, a healthcare contribution on all wages, like Medicare's hospital insurance tax, in place of premiums for people in the Fund; households up to 150% of the poverty line get the worker's share back, a worker on Medicare pays no share, and a worker who has only a job plan pays none until their age band opens. Workers without legal status pay it and can't join, as with Medicare. Its rate is the largest value left for Congress to set.
- **Who comes out ahead:** by this agenda's own estimate, the Social Security bill aside, the lower three fifths of households get more from the new programs on average than they pay for them; the fourth comes out about even, and the highest pays. A household in the lower four fifths pays about $540 a year on average and gets about $1,500 back, about $1,060 of it in services such as childcare and health coverage. In any one year the help goes to few and the cost to many: about three of four households lose, half of them more than $500 (Part VI). Over ten years, with the Social Security checks that the plan keeps, about six of ten households come out ahead.
- **Social Security:** the payroll tax applies to earnings above $250,000. The tax alone would close about 57% of the long-range gap if begun in 2027; the bill's later start and its minimum benefit, about 3 of those points, leave somewhat less. It cuts no current benefit. After 30 years of work the smallest full pension is 125% of the poverty line for people who turn 62 from then on: $1,662 a month at 67, by the 2026 line, and less for whoever starts earlier.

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

The estimate of universal coverage is a program of its own, in the Build Kit, with its data, its inputs and its tests. It runs on Python with numpy; the tests also read the fiscal model, which needs scipy.

```
unzip "The American Renewal Agenda - Build Kit.zip" -d build-kit && cd build-kit/universal-coverage
python3 try_it.py rate=.10 price=mark   # one full year with numbers of your own, beside the standard case
python3 test_coverage.py "../The American Renewal Agenda.md"   # its checks, with the agenda's amounts, about half a minute
```

The tables on who gains and who pays are a program of their own, too, in the folder beside it. It needs Python 3.13 or newer and two packages more.

```
cd ../who-gains && pip install numpy scipy pandas taxcalc==6.9.1
python3 test_who_gains.py               # its checks, about a minute
python3 who_gains.py                    # the tables once more, one to two minutes
```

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

Facts, figures, and legal status are current as of October 2026 unless a later date is given. Every source the agenda cites was checked against the sentence that cites it in November and December 2026, and every citation in the bills against the official U.S. Code; the Build Kit lists each correction.

## Check it, argue with it, fork it

This document is meant to be checked and argued with.

- **Found an error?** Open an issue. Name the page or part, quote the claim, and give the source that contradicts it. Corrections backed by evidence get made and recorded.
- **Disagree with a policy?** Also welcome. Open an issue and make the case.
- **Want your own version?** Fork it. Take what works, fix what doesn't, and publish it. Start with [Build Your Own](BUILD_YOUR_OWN.md).

---

**Public document. Free to distribute. The ideas belong to anyone willing to fight for them.**
