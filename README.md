# Alishba Saqlain

I study software engineering at McMaster University. I build tools for people who spend part of their day checking one document against another.

My code could read a phone number back from a saved PDF while Acrobat still hid the boxes from the reviewer. [How I test for that bug now](https://github.com/alishbasaqlain/alishbasaqlain/blob/main/notes/pdf-review.md)

## Public projects

**[Waybill Review](https://github.com/alishbasaqlain/waybill-review)** · Python, SQLite, JavaScript

A freight invoice can have the right total and two wrong charges. I built a review desk that checks the freight rate and waiting time separately, then shows how the receipt changes the bill. [See the desk](https://github.com/alishbasaqlain/waybill-review/blob/main/docs/desk.png) or [read the tests](https://github.com/alishbasaqlain/waybill-review/blob/main/tests/test_review.py).

**[Edge Workload Bench](https://github.com/alishbasaqlain/edge-workload-bench)** · Python, Tesseract

I wanted a better way to compare laptops for the work I actually do. This runs the same fictional orders through file parsing, database writes and optional OCR, and reports what came back correct alongside the timings.

## What I'm working on privately

- **Immigration forms** · I use AI to extract facts from documents and Python to prepare editable drafts. Staff can trace a value to its source, correct it and rebuild the PDF without another model call. [Design notes and test results](https://github.com/alishbasaqlain/alishbasaqlain/blob/main/notes/pdf-review.md)
- **RequestFlow** · A Next.js and Postgres app for bookkeepers to track missing client documents and schedule follow-ups. The demo uses fictional clients and keeps outgoing email disabled.

[LinkedIn](https://www.linkedin.com/in/alishbasaqlain/) · [saqlaina@mcmaster.ca](mailto:saqlaina@mcmaster.ca)
