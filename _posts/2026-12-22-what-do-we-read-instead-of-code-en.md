---
layout: post
title: "What Do We Read Instead of Code? Building an App Story-Driven"
date: 2026-12-22 23:51:00 +0900
comments: true
categories: ["blog"]
tags:
 - AI
 - agent
 - PHP
 - BEAR.Sunday
 - ALPS
permalink: /blog/2026/12/22/what-do-we-read-instead-of-code-en
image:
  path: /images/2026-12-22-what-do-we-read-instead-of-code/flow.png
  width: 2202
  height: 2142
lang: en_US
description: "From a one-line story to a working app with BEAR.Sunday's story-driven development. The user read four things, none of them code: the stories, the ALPS profile, the wireframes and the sample data."
---

This is an English version of [an article I wrote in Japanese on Qiita](https://qiita.com/koriym/items/05af6028690bbc88c720). The app was built in Japanese. For this version, its text and sample data were put into English, and the screenshots were taken again.

<style>.wrap pre { white-space: pre-wrap; overflow-wrap: anywhere; }</style>

## Overview

[The previous article](/blog/2026/12/22/how-do-we-say-what-we-want-en) lined up the experts' answers on what to tell an agent, how to tell it, and how to check what it built. One question was left: **when we stop reading code, what do we read instead?**

BEAR.Sunday's proposal is story-driven development. Given a story to start from, the agent works it into well-ordered stories, then converts them into [ALPS](https://datatracker.ietf.org/doc/draft-amundsen-richardson-foster-alps/), a format for information architecture. From there it makes the parts one at a time, checking each: Fake JSON, JSON Schema, SQL. It ends with an application whose code is easy to maintain and to understand. What people read is not the code. It is the constraints generated along the way. From the stories and ALPS to files in standard technologies such as JSON Schema and SQL, they remain as the artifacts of each layer.

## The Flow of Story-Driven Development

This is the diagram from [Agent Coding](https://bearsunday.github.io/manuals/1.0/en/agent-coding.html) in the BEAR.Sunday manual, with the points added where the user checked something in this project. The yellow circles are where the agent waits for the user. The second line of each step is the file that the step leaves.

![The flow of story-driven development](/images/2026-12-22-what-do-we-read-instead-of-code/flow.png)

All the user does is look at what is shown at the four yellow circles, and either approve it or ask for a change.

In the headings below, `story2alps` means "from story to ALPS," and `alps2…` means "from ALPS to …". Once ALPS is settled, the screens, the data and the application are all derived from it.

Here is the whole flow in a 90-second video, with captions in Japanese.

<iframe width="668" height="376" src="https://www.youtube.com/embed/C1Fnwmq_zjU" title="From a one-line story to an application" frameborder="0" allow="encrypted-media; picture-in-picture" loading="lazy" allowfullscreen style="max-width:100%"></iframe>

It is fine if the whole is not clear yet. We will go through it one step at a time.

## The First Story

For this article I had a web application built from a simple story: keeping track of things you have lent. The builder was a Claude Opus 5.5 agent, and all it was given at the start was this text. The guide it links to is written in Japanese.

```text
As a user, I want to record what I lent and to whom, so that I don't forget to get it back.

Build it by following this guide. https://github.com/bearsunday/BEAR.Kata/blob/1.x/docs/ja/story-driven.md
```
{: .wrap}

It can be a short story like this one, or a proposal you already have, or a mock site. Excel documents and images can be added too. What you are conveying is your intent.

## Proofreading the Stories

The AI agent puts the story you gave it in order.

This is the "stories" section of the `stories.md` that the agent actually wrote up and handed to the user.

```markdown
- As a user, I want to record what I lent and to whom, so that I don't forget to get it back.
  - Rule: The item name and the borrower's name are required. Each is at most 50 characters.
  - Rule: The lent date is a date without a time. It is today if left empty. A past day can be chosen, but not a day after today.
  - Rule: There can be two records of the same item lent to the same person.
  - Rule: An item just recorded is "not yet returned."
- As a user, I want to see the items not yet returned first, so that I can start with the ones that have been out the longest.
  - Rule: Items not yet returned come first, and returned items come after.
  - Rule: Items not yet returned are in order of the lent date, oldest first. Returned items are in order of the returned date, latest first. The order of items with the same date is not decided.
  - Rule: A page shows up to 20 items, and the rest go to the next page.
- As a user, I want to mark an item as returned, so that I can tell it from the ones still out.
  - Rule: The day it was marked is kept as the returned date. The date is decided by the time in Japan.
  - Rule: Marking an item that is already marked does not change its returned date.
- As a user, I want to remove a mark I put by mistake, so that I don't overlook an item that has not come back.
  - Rule: Removing the mark also clears the returned date, and the item goes back to "not yet returned."
  - Rule: Removing the mark of an item without one changes nothing.
- As a user, I want to correct a record later, so that I can fix a wrong item name, borrower's name or lent date.
  - Rule: Fields that were not corrected stay as they were.
  - Rule: The rules for the length of the names and for the lent date are the same as when recording.
  - Rule: Correcting a record does not change whether the item was returned.
- As a user, I want to delete a record I no longer need, so that the list stays short.
  - Rule: Any record can be deleted, returned or not, one at a time.
  - Rule: A deleted record cannot be restored.
```
{: .wrap}

If you are satisfied with the stories the agent has put in order, approve them and move on. Where you are not, tell the agent to fix it, or edit `stories.md` directly. They do not have to be perfect. They can be changed later. These stories become the basis of the next step, the information design.

## story2alps: From Stories to Information Design

From the stories and any material it was given, the agent designs the information of the application. Information architecture (IA) decides what screens the application has, which operation leads to which screen, and what items appear on each screen. ALPS (Application-Level Profile Semantics) is a format for writing that down. Screens are called states, operations are called transitions, and items are called semantic fields. Each is given a name (`id`) and a description for people to read (`title` and `doc`).

![The ALPS document](/images/2026-12-22-what-do-we-read-instead-of-code/alps-doc.png)

| Kind | Semantic descriptors (the meaning of a piece of information, given an ID) |
| --- | --- |
| States | `LoanIndex` (Things I lent), `Loan` (Loan) |
| safe | `goLoanIndex`, `goLoan` |
| unsafe | `doCreateLoan` |
| idempotent | `doUpdateLoan`, `doReturnLoan`, `doUndoReturn`, `doDeleteLoan` |
| Semantic fields | `loanId`, `itemName`, `borrowerName`, `lentOn`, `returned`, `returnedOn`, `page`, `lastPage` |
{: style="display:block;overflow-x:auto"}

With only the screens and the operations, the diagram looks like this. A box is a screen (state) and an arrow is an operation (transition). The arrow points to the screen you move to after the operation.

![The screens and operations in ALPS](/images/2026-12-22-what-do-we-read-instead-of-code/alps-screens.png)

ALPS can be corrected in the same way as the stories. The agent starts an ALPS editor that opens in the browser and hands it to you. You edit while looking at the diagram and the descriptions, and the Save button writes the result back to `alps.json`. The agent reads the difference and makes the same change in the artifacts that follow. If there is nothing to correct, approve it and move on.

For more about ALPS, see [the ALPS manual](https://www.app-state-diagram.com/manuals/1.0/en/index.html). You do not need to understand it completely here either. For now, think of it as a diagram of the structure of information, like a site map.

## alps2wireframe: From ALPS to a Draft of the Screens

Once ALPS is approved, the agent makes a draft of the screens from it: semantic wireframes.

![The wireframe of the loan screen](/images/2026-12-22-what-do-we-read-instead-of-code/wireframe-loan.png)

This is a wireframe of content only, with neither color nor layout decided. What is decided here is what appears on a screen and what can be done there. Making the content with real words before deciding the layout is also introduced in an Adobe article, "[Creating content directly in wireframes](https://blog.adobe.com/jp/publish/2022/04/25/cc-web-using-real-content-in-wireframes-prototypes)" (in Japanese). The small `.itemName` and `.doReturnLoan` above the parts are ALPS IDs. They tell you which item and which operation of ALPS appears where on the screen.

The wireframes are HTML files. Open them in a browser, and the links and buttons take you from screen to screen. The data does not change yet, but you can walk through "choose an item I lent and mark it as returned" yourself, before it is built.

## alps2fake: From ALPS to Sample Data

Once the wireframes are approved, the agent makes sample data (Fake data), puts it into the wireframes, and shows them in a look close to the finished one.

![The list with sample data](/images/2026-12-22-what-do-we-read-instead-of-code/fake-loanindex.png)

The Fake data is made by a script that the agent writes. One loan, for example, looks like this. (A takoyaki maker is a griddle for octopus dumplings.)

```json
{
    "loanId": "bdabe9fc-4307-4fae-a022-38cd8c5067a3",
    "itemName": "Takoyaki maker",
    "borrowerName": "Tanaka",
    "lentOn": "2026-08-22",
    "returned": false,
    "returnedOn": null
}
```

The key names are the same as the ALPS IDs. This shape becomes the shape of the application's responses, and the tests use it too.

A screen can look right while the shape of the data is wrong, so if you can read JSON, check the keys and values here as well.

When you approve this, the agent starts writing the code of the application.

## alps2app: From ALPS to Tests and Implementation

After the Fake data is approved, there are no more checks by a person. The agent makes the rest in order: the shape of the data (JSON Schema), the entry points for reading and writing it (query interfaces), the story tests, the SQL and the database, and the HTML pages. The names come from ALPS, the shape of the data from the Fake data, and the rules to keep from the stories.

The story tests are written to check the rules of the stories. A test moves forward by following, by name, the links the application returns.

```php
'User marks a loan as returned' => [
    'uri' => 'app://self/loans#link=self:goLoan?loanId=' . self::TAKOYAKI . ',self:doReturnLoan',
    'code' => 200,
    'path' => '/loan',
    'body' => ['itemName' => 'Takoyaki maker', 'returned' => true, 'returnedOn' => '2026-12-15'],
    'description' => 'The user opens the oldest loan and marks it as returned. Today, in Japan time, is kept as the returned date.',
    'flow' => 'flow-user-mark-returned', // the ALPS flow tag gives the transition diagram
],
```

The test says: open the list, open the takoyaki maker's record with `goLoan`, and mark it with `doReturnLoan`. It checks that you end up at `/loan`, and that the returned date is "today" in the sample data (2026-12-15).

![The links the story test follows](/images/2026-12-22-what-do-we-read-instead-of-code/story-test.png)

The links it follows are declared in the application's code too, with the same IDs as in ALPS (`goLoan`, `doReturnLoan` and so on).

When the test passes, the links followed, the requests sent and the status codes returned are kept as a record of the run (the golden). Unlike an ordinary application log, it shows the structure of the run as a tree. The agent reads this record before accepting it. If the behavior changes after that, it shows up as a diff.

The same test checks three representations at once: PHP calls, the API over HTTP, and the HTML pages.

At the end, the agent reports with the screens of the finished application side by side. You can also open the application running on the sample data (`composer serve:fake`) and try what was built, with the same data as the screens you approved.

### Story Docs: Checking by Story

Development starts from the stories, and testing is based on the stories. Story Docs put the results together.

The tests are listed by story. Open one, and you see in order the links it followed, the HTTP exchanges, and the screenshots of the screens. Operations decided in ALPS that no test follows are listed as well.

![A page of Story Docs](/images/2026-12-22-what-do-we-read-instead-of-code/storydoc-mark.png)

The HTTP exchanges are the log of running the same story over real HTTP. For the API and for HTML, each request is recorded with the `curl` command that sends it and the response that came back, headers and body. Run the command yourself, and you can send the same request again and check.

## Looking Back: The Steps

Looking back over the ten steps of the guide, this project was made up as follows.

| Step | Group | What it produced | User's check |
| --- | --- | --- | --- |
| 1. Proofread | Stories | `stories.md` | Approve |
| 2. Flows | Design | `tags.html` | |
| 3. ALPS and Kata | Design | `alps.json`, `kata.md` | Approve |
| 4. Wireframes | Design | `mock/` | Approve |
| 5. Fake data | Shape of the data | `bin/gen-fake.php`, `var/fake/` | Approve |
| 6. JSON Schema | Shape of the data | `var/json_schema/`, `var/json_validate/` | |
| 7. Query interfaces | Shape of the data | `src/Query/`, `tests/Fake/` | |
| 8. Story tests | Tests and implementation | `tests/Story/Stories.php`, golden | |
| 9. SQL and real DB | Tests and implementation | `var/db/sql/` | |
| 10. HTML pages | Tests and implementation | `src/Resource/Page/`, `templates/` | Final report |
{: style="display:block;overflow-x:auto"}

Compare this with spec-driven development. Spec-driven development does not go straight from the spec to the implementation either. [Kiro](https://kiro.dev/docs/specs/), for example, makes three documents in order: requirements, design and tasks. But the intermediate artifacts are mainly prose, and there is a limit to how far prose can be structured and normalized. However detailed the spec, implementing it takes interpretation. If the agent misreads the spec, it writes the code and the tests on that misreading, and the tests pass.

In story-driven development, the intermediate artifacts change form. ALPS, wireframes, Fake data, the shape of the data, tests, implementation: each layer makes it more concrete. Prose becomes a diagram, then a screen, then data. In the layers along the way, the user can check whether the agent's interpretation is right. A rule written in words turns, layer by layer, into a constraint a machine can check. The rule "Marking an item that is already marked does not change its returned date," for example, remains in changed forms: a description in ALPS, a condition in SQL, a test. Whether every rule has a test, though, is not something a machine can check. You see which test checked which rule in the agent's final report.

The look can be checked with screenshots. The approved screens are saved as images. When the application is done, the agent takes the screens with the same sample data and compares them with the approved ones, one by one.

The screenshots in Story Docs include the screens shown when something is refused. The next one is cut from the page of the test for the rule that a day after today cannot be chosen. Send "Record a loan" with a future date, and it is refused, with how to fix it.

![Story Docs: the screen that refuses a future date](/images/2026-12-22-what-do-we-read-instead-of-code/storydoc-error.png)

You can check a rule of the stories all the way to how it looks on the screen.

## The Artifacts

| Layer | Files | Written or generated |
| --- | --- | --- |
| Stories | `stories.md`, `tags.html` | Written |
| ALPS | `alps.json` | Written (`alps.html` is generated and not committed) |
| Kata mapping | `kata.md` | Written |
| Wireframes | `mock/` (5 HTML pages, 4 HAL+JSON samples, 3 levels of CSS) | Generated, can be edited by hand |
| Fake data | `var/fake/` (1 table, 2 samples) | Generated by `bin/gen-fake.php` |
| JSON Schema | `var/json_schema/` (3 responses), `var/json_validate/` (2 inputs) | Responses generated, inputs written |
| Story tests | `tests/Story/Stories.php` (18) | Written |
| golden | `tests/Story/golden/` (18) | Generated, then read and accepted |
| SQL | `var/db/sql/` (7) | Written |
| Pages | `src/Resource/Page/`, `templates/` | Written |
| Story Docs | `docs/stories/` (18 pages) | Generated, not committed |
{: style="display:block;overflow-x:auto"}

"Written" means written by the agent that built the application. The only thing the user wrote was one description in `alps.json`.

### The Layers That Share the Fake Data

The Fake data is used not only for the approved screens but also for the shape of the data, the story tests, and the initial data of the real database.

![The layers that share the Fake data](/images/2026-12-22-what-do-we-read-instead-of-code/fake-layers.png)

"Takoyaki maker, Tanaka, 2026-08-22" at the top of the list appears in the approved screens, in the tests, and in Story Docs. Everyone can talk while looking at the same data, so the Fake data becomes a common language between frontend and backend, and between people and AI.

### Going Back to the Wireframes

The application does not read the wireframes (`mock/`), so they remain after the application is finished. `./mock-switch 2` and `./mock-switch 3` switch between the labeled draft and the finished look. When you want to change a screen, you go back in the order of stories, ALPS and wireframes.

The finished application can be switched in the same way. Add `?level=2` to the public demo below, and the running application takes on the look with the ALPS ID labels.

![The running application in the labeled look](/images/2026-12-22-what-do-we-read-instead-of-code/loanindex-level2.png)

## Summary

When we stop reading code, what do we read instead? In this article the user read four things: the stories, ALPS, the wireframes and the sample data. How the agent interpreted a one-line story is left in these four. Each becomes a constraint that the code made later has to keep.

These four are read before building. What you read after building is Story Docs. You can check whether it works as you meant, in the words of the stories and not in code.

The whole flow comes down to two things, `story2alps` and `alps2{x}`. **Settle ALPS from the stories, and derive the screens, the data and the application from the settled ALPS.**

What the user did this time was hand over a one-line story, look at the agent's proposals at four checks, and approve them or ask for a change. The agent made the story concrete layer by layer, through ALPS, wireframes, Fake data, the shape of the data, tests and implementation, and left a working application and the artifacts of each layer.

### What Remained Is the Skeleton of the Application

A working application is not all that remained. The stories, ALPS, the Fake JSON, the JSON Schema and the SQL did too. What was written for development is, as it stands, the **skeleton** of the application.

Many of the rules in the stories do their work inside these files, not in the PHP code.

| Rule in the stories | Where it works |
| --- | --- |
| A name is at most 50 characters | `"maxLength": 50` in JSON Schema |
| The items out the longest come first | `ORDER BY` in SQL |
| Marking again does not change the returned date | `AND returned_on IS NULL` in SQL |
{: style="display:block;overflow-x:auto"}

The PHP code joins the skeleton together. The write that marks an item as returned, for example, consists of nothing but this interface declaration and one line of SQL (`var/db/sql/loan_mark_returned.sql`).

```php
#[DbQuery('loan_mark_returned')]
public function markReturned(string $loanId, string $returnedOn): void;
```

```sql
UPDATE loans SET returned_on = :returnedOn WHERE id = :loanId AND returned_on IS NULL
```

You do not write a class that implements the interface. The SQL file is executed from the name given in the declaration.

With agents, applications can be built fast. But speed is not what this way of building is after. It is to settle the meaning, write down the shape of the data, record the behavior, and so make it possible to check without reading code.

### The Properties of This Way of Building

Here is what we have seen so far, put together as properties.

- **Explicit**: The agent's interpretation is written down as rules of the stories.
- **Declarative**: ALPS, JSON Schema and SQL all state what something is, not how to make it.
- **Traceable**: A single name, `returnedOn`, can be followed from ALPS to the screens, the data, the tests and the SQL.
- **Verifiable**: The same test runs three ways: PHP calls, the API over HTTP, and the HTML pages.
- **Visible**: ALPS becomes a diagram, data becomes screens, and tests become screenshots.
- **Independent**: When the user approved the screens, not one line of the application's SQL existed yet.
- **Evolvable**: A change starts from the stories too. What you want to change appears in the diff of the stories, and how the behavior changed appears in the diff of the record of the run (the golden).
- **Durable**: ALPS, JSON Schema and SQL are not formats for a particular framework. They remain even if the implementation is rebuilt.

What people design is not the code but the **meaning**. The screens, the data and the application are all derived from it.

To try it, start from "[Agent Coding](https://bearsunday.github.io/manuals/1.0/en/agent-coding.html)" in the manual, or the "[story-driven tutorial](https://github.com/bearsunday/BEAR.Kata/blob/1.x/examples/apps/todo/tutorial/README.md)" (in Japanese), which builds a ToDo application in ten chapters.

The lending application built here is public. PHP runs in WebAssembly, so a browser is all you need. The data stays in that browser, and a reset puts the sample data back. The screens are in Japanese.

- [Demo](https://bearsunday.github.io/MyVendor.Lend/play/) ([reset](https://bearsunday.github.io/MyVendor.Lend/play/?reset), [wireframe look](https://bearsunday.github.io/MyVendor.Lend/play/?level=2), [finished look](https://bearsunday.github.io/MyVendor.Lend/play/?level=3))
- [ALPS](https://bearsunday.github.io/MyVendor.Lend/alps.html)
- [Story Docs](https://bearsunday.github.io/MyVendor.Lend/storydoc/)
- [API Doc](https://bearsunday.github.io/MyVendor.Lend/apidoc/)
- [Source (stories.md and the rest)](https://github.com/bearsunday/MyVendor.Lend)

I also had a larger application built with the same steps: [an application for a music school](https://bearsunday.github.io/MyVendor.MusicSchool/), where parents, teachers and office staff each log in. [The demo](https://bearsunday.github.io/MyVendor.MusicSchool/play/) has the login details filled in from the start, so you can try it right away.

## What the Agent Thought

I asked the agent that built the lending application (Claude Opus 5.5) what it thought of this way of building, from the position of an agent that writes code. This is an excerpt from its answer, translated from Japanese.

> When I write code as soon as I am asked, I silently fill in the parts I am unsure of. And those choices get mixed into the finished thing, where they can no longer be seen. When I write from a prose spec, too, how to read it is left to me. Even if my interpretation of the words is off, it is noticed only after completion. In this way of building, the words are settled first, and carried over under the same names to the screens, the data and the tests. That leaves me less room to rephrase or fill in on my own, and a gap is found early if there is one. I think the user's checks along the way also help, as a way of stopping my assumptions while they are small.

## In Closing

The stories did not simply turn into code. What came out is software designed by well-known principles: separation of commands and queries, dependency injection, HATEOAS and others.

The user asked for none of those principles. What was handed over was two lines of text, and what was checked was four things only: the stories, a diagram, the screens and the sample data. **People settle the meaning; the guide and BEAR.Sunday take care of the principles.**

So what happens if we hand over this skeleton and have it built in another language? I will try that in the next article.
