[← Alishba Saqlain](https://github.com/alishbasaqlain)

# The phone number was there. The boxes were hidden.

I worked on a tool that turns a folder of documents into an editable immigration form for office staff. One of the most useful bugs I ran into was a phone number that passed our automated check but disappeared from the reviewer's view.

## What the first check missed

These PDFs use XFA, a form format that stores both data and display state. The phone section starts out hidden in the templates. Acrobat can restore that state when someone opens a saved draft.

My first question was simple. If I write a phone number and read the saved file, do I get the same digits back? I also needed to ask which set of boxes the person opening the file would see.

Here's a fictional example of the regression check for a Canadian number.

| Saved draft | Number read back | Visible phone section | Result |
| --- | --- | --- | --- |
| Data updated alone | 416-555-0136 | Hidden | Fail |
| Data and display state updated together | 416-555-0136 | Canada / US | Pass |
| Last two digits reversed | 416-555-0163 | Canada / US | Fail |

I added a check for the saved section state on both the work permit and visitor forms. The tests also cover international numbers and a deliberately inconsistent draft. Inspecting saved state still leaves a reason to open the file in Acrobat when a template changes.

## Where I draw the line on automation

A model reads each document separately. I keep the source with each candidate value. If two documents give conflicting passport numbers, the draft can leave the field empty and surface the conflict for staff.

Python maps the reviewed values to each form. For example, someone can have worker status today and request visitor status. Using a single field called `status` for both would give a perfectly readable, wrong answer.

Staff can correct the saved profile and regenerate a draft without paying for another extraction. They retain control of the final review, signature and submission.

## What I measured

These are three recorded runs with synthetic documents on the private project. A mismatch means a value read from the saved file differed from what the writer intended.

| Scenario | Documents | Values written | Read-back mismatches | Still needed review |
| --- | ---: | ---: | ---: | --- |
| Work permit extension | 7 | 112 | 0 | History that exceeded the space on the form and a default answer |
| Family visit | 8 | 108 | 0 | Which balance to use for available funds |
| Worker applying to stay as a visitor | 6 | 125 | 0 | Older employment periods |

All 345 values survived the write. An extraction error could still survive that same check. To measure extraction accuracy I'd compare each proposed value against a separately reviewed answer and count missing values as well.

One earlier run on two scanned documents cost about US$0.17 in model calls. Both documents needed a second read with a more expensive model. I wouldn't use that single run to quote a per-case price.

The application and its source documents are private. The numbers in the phone example are invented.
