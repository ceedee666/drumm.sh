---
title: "I think it is time to stop teaching SAP technology!"
date: "2026-12-14"
language: "en"
published: true
tags: ["SAP", "S4HANA", "BTP", "Integration Suite", "ABAP"]
description: "SAP makes using their technology in teaching so unbelievably difficult and unpredictable that I guess it is time to simply stop teaching it."
---

On the 17th of December 2026 I planned to introduce the ABAP RESTful
Application Programming Model to my students. But SAP took the trial
environments offline — leaving me with **no** possibility to teach 3 weeks of
my planned semester.

Before I continue with my rant, a little bit of background about me. Since I
started working at the [FH Aachen - University of Applied
Sciences](http://www.fh-aachen.de) in 2017, I devoted a significant amount of
my time to teaching SAP solutions and technologies and to improving the
available teaching material. Here is a list of a few of the things I worked on
in the past:

- A [German](http://www.drumm.sh/s4buch) and
  [English](http://www.drumm.sh/s4book) textbook on SAP S/4HANA, improving and
  extending the available teaching material in the process.
- Numerous [YouTube videos](http://drumm.sh/yt) on SAP S/4HANA explaining the
  case studies provided by [SAP University
  Alliances](https://www.sap.com/about/company/innovation/academic-alliances.html)
  and the SAP University Competence Centers in
  [Magdeburg](https://portal.ucc.cloud/welcome/) and Munich.
- Teaching material on [ABAP
  RAP](https://codeberg.org/ceedee666/modern-abap-curriculum) and the [SAP
  Integration
  Suite](https://codeberg.org/ceedee666/systems-integration/src/branch/main/lab/integration-suite.md)
  freely available on [Codeberg](https://codeberg.org/).
- A [Python
  MOOC](https://web.archive.org/web/20240113163238/https://open.sap.com/courses/python1)
  on [openSAP](https://web.archive.org/web/20240113163238/https://open.sap.com)
  with more than 50.000 participants.

Besides that, I was a member of the [SAP Academic Board
DACH](https://community.sap.com/t5/beginner-corner-blog-posts/sap-academic-board-dach/ba-p/13545409),
I've been a member of the [SAP Mentors / SAP Champions
Program](https://community.sap.com/t5/sap-community-leaders-finder/sap-mentors/ba-p/13988201)
since 2017, and I organized several excursions to SAP offices for my students.

## What SAP just announced

With this background in place, let's have a look at what
[SAP](https://www.sap.com) recently announced in a [blog post on the SAP
Community](https://community.sap.com/t5/technology-blog-posts-by-sap/update-on-sap-trial-environments/ba-p/14539603):

> SAP is further increasing its enterprise standards. To ensure our trial
> environments comply with these updates, we have temporarily taken them
> offline while our teams complete a thorough review and update. We are working
> to make the trial offerings available again as soon as possible in 2027.

Just a few weeks ago, SAP discontinued the [ABAP Cloud Developer
Trial](https://community.sap.com/t5/technology-blog-posts-by-sap/discontinuation-of-the-abap-cloud-developer-trial/ba-p/14517552).
In the announcement, they pointed explicitly to the free trials on the SAP BTP
(or the SAP Business AI Platform as it is called now):

> We encourage you to explore the free offerings of SAP Business AI Platform,
> ABAP environment. For an overview of the available options, see our Get
> started with SAP Business AI Platform, ABAP environment: Trial Account vs.
> Free Tier Option.

While these decisions will already significantly impact professionals working
e.g. on [open source](https://dotabap.org/) projects in the SAP ecosystem, it
is devastating for teaching. The free trial offerings have been my go-to
solution to integrate the latest SAP technologies into my teaching.

Although the SAP University Competence Centers offer [access to certain SAP
solutions and technologies](https://portal.ucc.cloud/welcome/#Entwicklung) for
teaching, the scope is rather limited. For example, only a small amount of the
SAP Business AI Platform services are accessible. And in addition, access to
these systems is not cheap. For example, access to a "Pro-Code Application
Development with SAP BTP ABAP Environment and Business Application Studio"
tenant costs €2.600 per year, and access to an SAP S/4HANA tenant costs €4.000.
And before you ask: yes, universities pay money to be able to teach SAP
technologies—SAP is not fully funding this.

Just to be clear here, the SAP University Competence Centers do a great job.
Their offerings not only include the systems, but also teaching material,
train-the-trainer sessions, and so on.

## Why is this a problem

So why is this devastating for teaching? I, for example, planned my semester in
September. After that, I published the schedule for the winter term and
students use this schedule to plan their term. This is an excerpt of the
schedule for one of my lectures on [Business Information
Systems](https://www.drumm.sh/teaching/lectures/2026/winter-term/business-information-systems/):

![BIS schedule Winter Term 2026](bis-schedule.png "width:70%")

Without the SAP Business AI Platform trials and the ABAP Cloud Developer Trial,
I now have **no** possibility to teach the ABAP RESTful Application Programming
Model part of my course starting December 17th. And all this with less than a
week's prior notice. Of course I could now quickly order one of the SAP
University Competence Center systems. But my teaching material does not fit
these systems, and it is another €2.500 to €4.000 I have no budget for. So this
effectively means I can't teach 3 weeks of my semester.

## It's not the first time either

While the students in my Business Information Systems class might be happy that
there is less content for the exam, it is not the first time something like
this has happened. Just last year, I had to completely rework the labs part of
my [Systems Integration](https://codeberg.org/ceedee666/systems-integration)
lecture during the semester because Cloud Foundry on SAP BTP was [not
available](https://community.sap.com/t5/technology-blog-posts-by-sap/update-btp-trial-update-cf-runtime-availability/ba-p/14247240)—and
consequently also not the SAP Integration Suite.

I already complained about this [back
then](https://community.sap.com/t5/technology-blog-posts-by-sap/update-btp-trial-update-cf-runtime-availability/bc-p/14256159/highlight/true#M185802).
As mentioned then, I moved the lab part of my lecture to Apache Karavan. This
term I kept using Apache Karavan, which now turned out to be a very wise
decision. Nevertheless, some of my students were very interested in SAP
solutions. And let me tell you, there are very few students interested in SAP
technology. So these students voluntarily also completed the labs in the SAP
Integration Suite. They now don't have access anymore to a semester's worth of
additional work. I guess they have learned their lesson regarding SAP
technologies the hard way...

## What's next

For me, this means I have to find other technologies to use in my teaching. As
the teaching is about the concepts and not a concrete technology, there are
always alternatives to choose from. Nevertheless, I used SAP technology in the
past in order to introduce students (about 1.100 so far) to it. My goal was to
try to bring young people into the ecosystem and to play my small part in
supporting a German company that way.

But I have to say that SAP is obviously not interested in having their
technology taught to and used by students. Therefore, I guess it's time to look
for alternatives and stop teaching SAP.
