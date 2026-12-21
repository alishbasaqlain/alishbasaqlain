![Alishba Saqlain](assets/masthead.svg)

I’m a software engineering student at McMaster. I build full-stack web apps and browser automation. I’m especially interested in what happens when a receipt goes missing, a bill arrives twice or a scanner misreads one digit.

[LinkedIn](https://www.linkedin.com/in/alishbasaqlain/) · [saqlaina@mcmaster.ca](mailto:saqlaina@mcmaster.ca) · [GitHub activity](#github-activity)

## [Waybill Review](https://alishbasaqlain.github.io/waybill-review/)

A freight invoice can have the right total and two wrong charges. I built a review desk that checks each charge against the purchase order and dock receipt. On sample invoice **8842**, the receipt reveals a **CAD 120 overcharge** for waiting time.

**[Try the demo](https://alishbasaqlain.github.io/waybill-review/)** · [Python, SQLite & JavaScript](https://github.com/alishbasaqlain/waybill-review) · [10,000-invoice test](https://github.com/alishbasaqlain/waybill-review/blob/main/tests/test_volume.py)

## [Marquee Relay](https://github.com/alishbasaqlain/marquee-relay)

What happens if a calendar saves a show but the browser never gets a confirmation? I simulated that failure with two local calendars. After a restart, my Playwright worker recovered the missing receipt and skipped two confirmed submissions. The calendars still held **three listings**, with no duplicates.

**[Read the one-page report](https://github.com/alishbasaqlain/marquee-relay/blob/main/Marquee-Relay.pdf)** · [Python, Playwright & SQLite](https://github.com/alishbasaqlain/marquee-relay) · [Browser test](https://github.com/alishbasaqlain/marquee-relay/blob/main/test_browser.py)

## [Edge Workload Bench](https://alishbasaqlain.github.io/edge-workload-bench/)

I set out to benchmark my laptop and ended up chasing the difference between `0` and `O`. At 24 px, Tesseract averaged **99.80% text similarity** but misread **5 of 24 order IDs**. Try switching the first order to 16 px.

**[Compare transcripts](https://alishbasaqlain.github.io/edge-workload-bench/)** · [Python source](https://github.com/alishbasaqlain/edge-workload-bench) · [Raw results](https://github.com/alishbasaqlain/edge-workload-bench/blob/main/examples/ocr-study.json)

## Private projects

**Immigration forms** · I built a Python workflow that extracts facts from documents and fills editable PDFs for staff to review. I wrote about [a phone number my code could read but staff couldn’t see in Acrobat](https://github.com/alishbasaqlain/alishbasaqlain/blob/main/notes/pdf-review.md).

**RequestFlow** · I’m building a Next.js and PostgreSQL app for bookkeepers to track monthly document requests and follow up with clients about missing files.

## GitHub activity

<p align="center">
  <a href="https://github.com/alishbasaqlain?tab=overview#js-contribution-activity-description">
    <img src="https://streak-stats.demolab.com/?user=alishbasaqlain&amp;hide_border=true&amp;background=211D31&amp;stroke=51445D&amp;ring=FF987A&amp;fire=FF987A&amp;currStreakNum=FFF5DE&amp;sideNums=FFF5DE&amp;currStreakLabel=FFBAA4&amp;sideLabels=D4C4FF&amp;dates=CDC2DD&amp;date_format=j%20M%5B%20Y%5D&amp;mode=weekly" width="530" alt="Alishba Saqlain’s total GitHub contributions, current weekly streak and longest weekly streak" />
  </a>
</p>

[`354f831`](https://github.com/alishbasaqlain/waybill-review/commit/354f831c7156711afbead75b16f96ad9304324c9) Flag duplicate bills even when the invoice numbers differ. [Waybill commits](https://github.com/alishbasaqlain/waybill-review/commits/main/)

[`937ba5d`](https://github.com/alishbasaqlain/marquee-relay/commit/937ba5d44e8308c527f6b8d0de7e0cdb00a5c4c2) Restart the browser after a lost receipt and check for duplicate listings. [Marquee commits](https://github.com/alishbasaqlain/marquee-relay/commits/main/)

[`b341c91`](https://github.com/alishbasaqlain/edge-workload-bench/commit/b341c9125f5f5a8de2feaa5359c77d08c0bf4f78) Score order IDs and totals separately from the full transcript. [Benchmark commits](https://github.com/alishbasaqlain/edge-workload-bench/commits/main/)
