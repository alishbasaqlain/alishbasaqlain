![Alishba Saqlain](assets/masthead.svg)

I’m a software engineering student at McMaster University. I build full-stack web apps with **TypeScript, React, Next.js and PostgreSQL**. I also use **Python** for document processing and browser automation.

**[Live demo](https://requestflow-lab.vercel.app/)** · [LinkedIn](https://www.linkedin.com/in/alishbasaqlain/) · [saqlaina@mcmaster.ca](mailto:saqlaina@mcmaster.ca) · [GitHub activity](#github-activity)

## Tech stack

<p align="center">
  <img src="assets/stack/web.svg" width="352" alt="TypeScript, React, Next.js, Node.js" />
  <img src="assets/stack/data.svg" width="352" alt="Python, PostgreSQL, SQLite, Stripe" />
  <img src="assets/stack/browser.svg" width="352" alt="JavaScript, HTML5, CSS, Playwright" />
  <img src="assets/stack/delivery.svg" width="352" alt="Git, Docker, GitHub Actions, Vercel" />
  <img src="assets/stack/jvm.svg" width="352" alt="Java, Spring Boot, Maven, JUnit" />
  <img src="assets/stack/languages.svg" width="352" alt="C, C++, C#, .NET" />
</p>

## [RequestFlow Lab](https://requestflow-lab.vercel.app/)

A bookkeeper queues a reminder. The client submits the last statement a minute later. Should the email still go out?

**[Try the live app](https://requestflow-lab.vercel.app/)** · [Source code](https://github.com/alishbasaqlain/requestflow-lab) · [Architecture](https://github.com/alishbasaqlain/requestflow-lab/blob/main/docs/architecture.md) · [Tests](https://github.com/alishbasaqlain/requestflow-lab/actions/workflows/verify.yml)

Choose **Try client view → Submit sample → Return to desk**. The reminder disappears from the queue, but the statement still needs approval. Open a second tab before approving it and try saving two different decisions. PostgreSQL accepts the first and the app asks the other reviewer to check the newer version.

[![RequestFlow Lab showing seven sample clients, a missing statement and one queued reminder](https://raw.githubusercontent.com/alishbasaqlain/requestflow-lab/main/docs/desk.png)](https://requestflow-lab.vercel.app/)

This is a public demo of a workflow from my private bookkeeping project. Each visitor gets a separate workspace with fictional records. Email stays in the demo outbox.

## More projects

| Project | What to look for |
| --- | --- |
| [Waybill Review](https://github.com/alishbasaqlain/waybill-review) · Python, JavaScript, SQLite | A bill can have the right total and two wrong charges. [Inspect invoice 8842](https://alishbasaqlain.github.io/waybill-review/) or [see the 10,000-invoice test](https://github.com/alishbasaqlain/waybill-review/blob/main/tests/test_volume.py). |
| [Marquee Relay](https://github.com/alishbasaqlain/marquee-relay) · Playwright, Python | The calendar saved a show and lost the receipt. [See how the worker recovered](https://github.com/alishbasaqlain/marquee-relay/blob/main/Marquee-Relay.pdf) without posting a duplicate. |
| [Kiln Book](https://github.com/alishbasaqlain/kiln-book) · JavaScript | A ceramics studio has eight wheels and a request for twelve seats. [See how a reply changes the follow-up queue](https://github.com/alishbasaqlain/kiln-book/blob/main/Kiln-Book.pdf). |
| [Edge Workload Bench](https://github.com/alishbasaqlain/edge-workload-bench) · Python, Tesseract | At 24 px, text similarity averaged 99.80%, but 5 of 24 order IDs were wrong. [Compare the 72 transcripts](https://alishbasaqlain.github.io/edge-workload-bench/). |

## From my work on immigration forms

My Python code could read a phone number from a saved PDF while Acrobat hid the field from the reviewer. [I wrote up the bug and the regression test](https://github.com/alishbasaqlain/alishbasaqlain/blob/main/notes/pdf-review.md) using fictional records. Across three synthetic runs, all 345 written values matched on read-back. That check measures what survived the save. Extraction accuracy needs a separate comparison with the source documents.

## GitHub activity

<p align="center">
  <a href="https://github.com/alishbasaqlain?tab=overview#js-contribution-activity-description">
    <img src="https://streak-stats.demolab.com/?user=alishbasaqlain&amp;hide_border=true&amp;background=211D31&amp;stroke=51445D&amp;ring=FF987A&amp;fire=FF987A&amp;currStreakNum=FFF5DE&amp;sideNums=FFF5DE&amp;currStreakLabel=FFBAA4&amp;sideLabels=D4C4FF&amp;dates=CDC2DD&amp;date_format=j%20M%5B%20Y%5D&amp;mode=weekly" width="530" alt="Alishba Saqlain’s total GitHub contributions, current weekly streak and longest weekly streak" />
  </a>
</p>

[`17f86c4`](https://github.com/alishbasaqlain/requestflow-lab/commit/17f86c43d0dadb02e6c234cca741634a76933e62) Scope client sessions and test concurrent decisions. [RequestFlow commits](https://github.com/alishbasaqlain/requestflow-lab/commits/main/)

[`354f831`](https://github.com/alishbasaqlain/waybill-review/commit/354f831c7156711afbead75b16f96ad9304324c9) Flag duplicate bills even when the invoice numbers differ. [Waybill commits](https://github.com/alishbasaqlain/waybill-review/commits/main/)

[`937ba5d`](https://github.com/alishbasaqlain/marquee-relay/commit/937ba5d44e8308c527f6b8d0de7e0cdb00a5c4c2) Restart the browser after a lost receipt and check for duplicate listings. [Marquee commits](https://github.com/alishbasaqlain/marquee-relay/commits/main/)

[`b341c91`](https://github.com/alishbasaqlain/edge-workload-bench/commit/b341c9125f5f5a8de2feaa5359c77d08c0bf4f78) Score order IDs and totals separately from the full transcript. [Benchmark commits](https://github.com/alishbasaqlain/edge-workload-bench/commits/main/)
