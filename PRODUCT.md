# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two audiences with equal weight, each with its own clear door:

- **Start-up founders and small-business owners** (also student organizations and non-profits) who want strategy, market research or operational advice and cannot pay for it. Their job: decide whether ACE fits, then fill out the client interest form.
- **University of Waterloo students** who want real consulting experience in their first year. Their job: understand the Associate, Director, Managing Director path and how recruitment works, then follow for dates and apply.

Alumni (142) are a third, smaller audience: they read and contribute alumni stories and stay connected.

## Product Purpose

ACE Consulting Group is a student-run, pro bono consulting group at the University of Waterloo. It gives start-ups strategy, market research and operational advice for free, and gives its members live client work. The website's job is to get founders to the client form and students to the join page, and to prove the work is real through case studies, client logos, the team and alumni stories.

## Positioning

Durable facts a neighbouring product could not truthfully copy (confirmed by the owner):

- Free and student-run: every engagement is pro bono and run by University of Waterloo students.
- Since 2009: one of the longest-running student consultancies serving Kitchener-Waterloo start-ups.
- A student-to-alumni pipeline: members grow over three years (Associate, Director, Managing Director), then join an alumni network of 142.
- Real client work: Associates work on live engagements with real start-ups, not simulations.

## Operating Context

- The team changes every year. Members, alumni stories and the figures live in one data file, `js/content.js`, which the club edits for routine updates (add a team member, add an alumni story, change the alumni count).
- Recruitment is seasonal: the join page says "Meet us in September" and points to the Club Crawl during AFM Orientation Week and a fall info session.
- Founders reach ACE through a Google Form (client interest form) and the email on the site. Both are external links. The alumni "Share your story" button goes to the Contact page.

## Capabilities and Constraints

- Eight pages: Home, Services, About, Team, Alumni, Alumni story, Join, Contact.
- On a wide screen with a mouse or trackpad, each scroll gesture moves exactly one stop (script paging in `js/home.js`); phones, tablets and reduced motion scroll normally.
- Plain static HTML, CSS and JavaScript. No framework and no build step; fonts are self-hosted.
- The site must keep working with scripts off, with reduced motion, on phones, and in browsers without scroll-driven animation (pinned scroll sequences are an enhancement above 900px).
- Current figures on the site: 142 alumni, 100+ clients, 17 members this year, 17 years. The alumni and client counts come from `SITE` in `js/content.js`.
- Terminology: "pro bono" (not "free trial" or "volunteer"), "Associate / Director / Managing Director" for the three levels, "start-ups" hyphenated, "non-profit" for the sector.
- Undecided: where the site is hosted for production (GitHub Pages in earlier notes, a `.vercel` entry also appears in `.gitignore`).

## Brand Commitments

- Name: ACE Consulting Group (also "ACE"). Logo files are `img/logo-white.png` and `img/logo-navy.png`; the mark is a set of squares and an arc.
- The navy and cyan colour identity of the ACE logo and previous site is kept.
- Voice: plain and direct, written by students for founders and for other students. No hype words.

## Evidence on Hand

- Real team photos (`img/team/`, group photos in `img/`), client and alumni company logos (`img/logos/`), and seven alumni stories with banners and portraits.
- Case studies for six industries with challenge, what we did and outcome; client names are withheld for confidentiality.
- Client highlights stated on the site: Velocity Fund winners, Y Combinator and HAXLR8R graduates, Dragons' Den alumni, press and awards (including The Next 36, James Dyson Award, Forbes 30 Under 30, Global Startup Battle).
- One client quote (CodeGem) is on the home page.
- Absent, so do not fabricate: more testimonials, client revenue or funding figures beyond those on the site, pricing (there is none), and credit lines for the three Wikimedia Commons photos on the About page (removed at the owner's request on 2026-12-02; their Creative Commons licences ask for attribution).

## Product Principles

1. Both doors are always findable: a founder can reach the client form and a student can reach joining within a few seconds from any page.
2. Show the real thing: real members, real clients, real stories. Facts are never invented or rounded up.
3. Calm over clever: motion and effects support reading and are never required to understand a page.
4. Easy to keep current by students: routine updates happen in one data file with no build step.
5. Plain words, specific claims, and the same terms on every page.

## Accessibility & Inclusion

No formal standard was requested. Practical commitments already in the build: visible keyboard focus, reduced-motion support, readable contrast on the navy ground, and a plain layout on phones and without scripts.
