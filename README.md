<img src="assets/irtysh.svg" width="100%" alt="David Pak · Pavlodar, Kazakhstan">

**Student · Product builder · Aspiring AI engineer**

I'm 17 and in my final year of high school. Two questions have shaped my work so far. How can someone find a teacher in decades of school photographs? And when I get a practice question wrong, what should I study next?

## Featured projects

### [School Remembers](https://github.com/EISELXxX/school-remembers)

I built a digital museum for my school in Pavlodar. I collect stories, check captions and design ways to explore the archive. Visitors can search **91 stories** by name or year. If a date is uncertain, the record stays visible in a separate section.

The museum placed **third in a regional competition**. I also released a standalone starter with fictional records so another school can try the software with its own collection.

**[Visit the museum](https://school-remembers-david.pages.dev/)** · [Starter 1.0.0](https://github.com/EISELXxX/school-remembers/releases/tag/starter-v1.0.0) · [Guide for schools](https://github.com/EISELXxX/school-remembers/blob/main/SCHOOLS.md)

### [ENTcord](https://github.com/EISELXxX/orbit-ent)

I'm preparing for Kazakhstan's Unified National Testing (ЕНТ). I built ENTcord to connect lessons, worked examples, quizzes and spaced review in one place.

One detail I care about is what happens when a connection drops. The browser queues a flashcard rating, and the server checks its ID so a retry won't count twice toward the next review.

[<img src="https://raw.githubusercontent.com/EISELXxX/orbit-ent/166c5180bc77f106b2d02912909f33f56439ed8b/docs/assets/lesson.png" width="100%" alt="ENTcord lesson showing how four lights encode a binary number">](https://github.com/EISELXxX/orbit-ent#try-the-demo)

**[Run the local demo](https://github.com/EISELXxX/orbit-ent#try-the-demo)** · [Review queue](https://github.com/EISELXxX/orbit-ent/blob/main/apps/web/src/outbox.ts) · [Test assembly with Z3](https://github.com/EISELXxX/orbit-ent/blob/main/apps/api/learning/assessment.py)

### More projects

- **[iStudy Platform](https://github.com/EISELXxX/istudy-platform)** — An independent IELTS school demo. A student, teacher and manager each see a different side of the same course.
- **[MEDLINE Demo](https://github.com/EISELXxX/medline-demo)** — A mobile prototype for finding a doctor, checking availability and trying a simulated payment and consultation in Expo and React Native.
- **[Weekend Postcard](https://github.com/EISELXxX/weekend-postcard)** — A pixel-art invitation with a runaway button, a maze and a chase across an SVG map. The riverside scene uses Canvas and sprite animation.

## How I build

I decide what to build, sketch the user flows, make architecture choices and test the results. I use ChatGPT to explore ideas and Codex for much of the implementation and debugging.

**Open source.** I maintain the original code for School Remembers and ENTcord under MIT. Both have English and Russian documentation and automated tests in GitHub Actions. Feedback on [keyboard navigation](https://github.com/EISELXxX/school-remembers/blob/main/tests/quality.spec.js) or the [ENTcord demo](https://github.com/EISELXxX/orbit-ent/blob/main/CONTRIBUTING.md) is welcome.

**Project stack.** The museum uses JavaScript modules. ENTcord pairs a React 19 and TypeScript PWA with Django and PostgreSQL. It uses FSRS for review scheduling and supports OCR during content import.

**What I'm learning.** I'm studying Python and algorithms while preparing for the ЕНТ and IELTS. I plan to study AI or computer science in 2027. One question I want to explore is how well a review schedule predicts which cards I'll still remember a week later.
