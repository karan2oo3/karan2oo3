<div align="center">

# Hi, I'm Karan Kumar 👋

I build checkout and payment systems at work, and full-stack web apps on my own time.<br />
Software engineer in Bangalore, working in TypeScript, React and Node.js.

[LinkedIn](https://www.linkedin.com/in/karankumar2003) · [Sorting visualizer demo](https://sorting-algorithms-visualizer-phi.vercel.app)

</div>

---

### 🧭 What I do

- **Checkout and payments:** Node.js APIs for multi-step checkout, and Stripe webhooks that are safe to retry.
- **Web interfaces:** internal review tools in React and Next.js, and responsive client websites.
- **Right now:** building [Quizify v2](https://github.com/karan2oo3/quizify-v2), a quiz app with server-side scoring.

---

### 🛠️ What I work with

<table align="center">
  <tr>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=ts&theme=dark" width="44" height="44" alt="" /><br /><sub>TypeScript</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=js&theme=dark" width="44" height="44" alt="" /><br /><sub>JavaScript</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=react&theme=dark" width="44" height="44" alt="" /><br /><sub>React</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=nextjs&theme=dark" width="44" height="44" alt="" /><br /><sub>Next.js</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=redux&theme=dark" width="44" height="44" alt="" /><br /><sub>Redux Toolkit</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=tailwind&theme=dark" width="44" height="44" alt="" /><br /><sub>Tailwind CSS</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=materialui&theme=dark" width="44" height="44" alt="" /><br /><sub>Material UI</sub></td>
  </tr>
  <tr>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=nodejs&theme=dark" width="44" height="44" alt="" /><br /><sub>Node.js</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=express&theme=dark" width="44" height="44" alt="" /><br /><sub>Express</sub></td>
    <td align="center" width="110"><img src="assets/icons/socketdotio.svg" width="44" height="44" alt="" /><br /><sub>Socket.IO</sub></td>
    <td align="center" width="110"><img src="assets/icons/stripe.svg" width="44" height="44" alt="" /><br /><sub>Stripe</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=postgres&theme=dark" width="44" height="44" alt="" /><br /><sub>PostgreSQL</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=redis&theme=dark" width="44" height="44" alt="" /><br /><sub>Redis</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=firebase&theme=dark" width="44" height="44" alt="" /><br /><sub>Firebase</sub></td>
  </tr>
  <tr>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=docker&theme=dark" width="44" height="44" alt="" /><br /><sub>Docker</sub></td>
    <td align="center" width="110"><img src="assets/icons/turborepo.svg" width="44" height="44" alt="" /><br /><sub>Turborepo</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=git&theme=dark" width="44" height="44" alt="" /><br /><sub>Git</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=githubactions&theme=dark" width="44" height="44" alt="" /><br /><sub>GitHub Actions</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=vite&theme=dark" width="44" height="44" alt="" /><br /><sub>Vite</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=vitest&theme=dark" width="44" height="44" alt="" /><br /><sub>Vitest</sub></td>
    <td align="center" width="110"><img src="https://skillicons.dev/icons?i=figma&theme=dark" width="44" height="44" alt="" /><br /><sub>Figma</sub></td>
  </tr>
</table>

---

### 🚧 Building now

<table>
  <tr>
    <td>
      <h4><a href="https://github.com/karan2oo3/quizify-v2">Quizify v2</a></h4>
      <p>A TypeScript rebuild of Quizify designed so the server, not the browser, scores every answer and a Redis sorted set ranks players on a live leaderboard.</p>
      <p><b>Stack:</b> Express 5, PostgreSQL, Redis, Socket.IO, React 18, Vitest, Docker Compose, GitHub Actions</p>
      <p>
        ✅ Monorepo, health checks and CI against real Postgres and Redis<br />
        ⬜ Accounts with httpOnly JWT cookies<br />
        ⬜ Server-scored quizzes from Open Trivia DB<br />
        ⬜ Live leaderboard over WebSockets, then deploy
      </p>
    </td>
  </tr>
</table>

### 📦 Projects

<table>
  <tr>
    <td width="45%">
      <a href="https://sorting-algorithms-visualizer-phi.vercel.app"><img src="assets/sorting-visualizer.png" alt="Sorting Algorithms Visualizer running six algorithms side by side" /></a>
    </td>
    <td>
      <h4><a href="https://github.com/karan2oo3/sorting-algorithms-visualizer">Sorting Algorithms Visualizer</a> <sub>2023 · redesigned 2026</sub></h4>
      <p>Steps through Bubble, Selection, Insertion, Heap, Merge and Quick sort, alone or side by side, counting swaps and comparisons.</p>
      <p><b>Stack:</b> React, Vite, zustand, styled-components, Material UI. Algorithms run as async generators so playback can pause and resume.</p>
      <p><b>Measured:</b> with up to 24 bars per sort and a 4× CPU slowdown, at least 99.7% of frames finish within 16.7 ms (60 FPS). See the <a href="https://github.com/karan2oo3/sorting-algorithms-visualizer/blob/main/docs/PERFORMANCE.md">method and limits</a>.</p>
      <p><a href="https://sorting-algorithms-visualizer-phi.vercel.app"><b>Live demo</b></a></p>
    </td>
  </tr>
  <tr>
    <td width="45%">
      <a href="https://github.com/karan2oo3/quizify"><img src="assets/quizify-v1.png" alt="Quizify v1 home page" /></a>
    </td>
    <td>
      <h4><a href="https://github.com/karan2oo3/quizify">Quizify</a> <sub>v1 · 2024 · archived</sub></h4>
      <p>Quiz app with Open Trivia questions, accounts and a points leaderboard.</p>
      <p><b>Stack:</b> React, React Router, Firebase Auth and Realtime Database</p>
      <p><b>Status:</b> archived. Its Firebase database is offline, so sign-up and quizzes no longer work on the <a href="https://quizify-your-learning.vercel.app/">old site</a>. v2 is being built to fix its known limits: client-side scoring and no tests.</p>
    </td>
  </tr>
</table>

---

### 💼 About my work

Most of my 2026 work is in private company repositories, so this contribution graph is not the full picture.

<div align="center">

<sub>Reach me on <a href="https://www.linkedin.com/in/karankumar2003">LinkedIn</a>.</sub>

</div>
