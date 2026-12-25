<div align="center">

# Hi, I'm Karan Kumar 👋

I build checkout and payment systems at work, and full-stack web apps on my own time.<br />
Software engineer in Bangalore, working in TypeScript, React and Node.js.

[LinkedIn](https://www.linkedin.com/in/karankumar2003)

</div>

---

### 🧭 What I do

- **Checkout and payments:** Node.js APIs for multi-step checkout, and Stripe webhooks that are safe to retry.
- **Client-specific features:** custom TypeScript and React work for individual clients across live products.
- **Internal tools:** admin and review screens in React and Next.js.
- **Latest:** shipped [Quizify v2](https://quizify-v2.vercel.app), a quiz app with server-side scoring and a live leaderboard.

---

### 🛠️ What I work with

<table align="center">
  <tr>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=ts&theme=dark" width="44" height="44" alt="" /><br /><sub>TypeScript</sub></td>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=js&theme=dark" width="44" height="44" alt="" /><br /><sub>JavaScript</sub></td>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=react&theme=dark" width="44" height="44" alt="" /><br /><sub>React</sub></td>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=nextjs&theme=dark" width="44" height="44" alt="" /><br /><sub>Next.js</sub></td>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=redux&theme=dark" width="44" height="44" alt="" /><br /><sub>Redux Toolkit</sub></td>
  </tr>
  <tr>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=nodejs&theme=dark" width="44" height="44" alt="" /><br /><sub>Node.js</sub></td>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=postgres&theme=dark" width="44" height="44" alt="" /><br /><sub>PostgreSQL</sub></td>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=redis&theme=dark" width="44" height="44" alt="" /><br /><sub>Redis</sub></td>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=firebase&theme=dark" width="44" height="44" alt="" /><br /><sub>Firebase</sub></td>
    <td align="center" width="150"><img src="assets/icons/stripe.svg" width="44" height="44" alt="" /><br /><sub>Stripe</sub></td>
  </tr>
  <tr>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=tailwind&theme=dark" width="44" height="44" alt="" /><br /><sub>Tailwind CSS</sub></td>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=vite&theme=dark" width="44" height="44" alt="" /><br /><sub>Vite</sub></td>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=docker&theme=dark" width="44" height="44" alt="" /><br /><sub>Docker</sub></td>
    <td align="center" width="150"><img src="assets/icons/turborepo.svg" width="44" height="44" alt="" /><br /><sub>Turborepo</sub></td>
    <td align="center" width="150"><img src="https://skillicons.dev/icons?i=figma&theme=dark" width="44" height="44" alt="" /><br /><sub>Figma</sub></td>
  </tr>
</table>

---

### 📦 Projects

<table>
  <tr>
    <td width="45%">
      <a href="https://quizify-v2.vercel.app"><img src="assets/quizify-v2.png" alt="Quizify v2 results page after a round" /></a>
    </td>
    <td>
      <h4><a href="https://github.com/karan2oo3/quizify-v2">Quizify v2</a> <sub>2026</sub></h4>
      <p>A TypeScript rebuild of Quizify. The server scores every answer, a Redis sorted set ranks players, and the leaderboard updates live over WebSockets.</p>
      <p><b>Stack:</b> Express 5, PostgreSQL (Prisma), Redis, Socket.IO, React 18, Redux Toolkit. Tested with Vitest, Supertest and Playwright in GitHub Actions.</p>
      <p><b>Measured</b> on the live build from one connection: warm API requests p50 about 190 ms, and the leaderboard push reaches a connected browser p50 325 ms after a quiz is submitted. See the <a href="https://github.com/karan2oo3/quizify-v2#measurements">method and limits</a>.</p>
      <p><a href="https://quizify-v2.vercel.app"><b>Live demo</b></a> <sub>(free hosting: the first visit after a quiet spell takes about 30 s)</sub></p>
    </td>
  </tr>
  <tr>
    <td width="45%">
      <a href="https://sorting-algorithms-visualizer-phi.vercel.app"><img src="assets/sorting-visualizer.png" alt="Sorting Algorithms Visualizer running six algorithms side by side" /></a>
    </td>
    <td>
      <h4><a href="https://github.com/karan2oo3/sorting-algorithms-visualizer">Sorting Algorithms Visualizer</a> <sub>2023 · redesigned 2026</sub></h4>
      <p>Steps through Bubble, Selection, Insertion, Heap, Merge and Quick sort, alone or side by side, counting swaps and comparisons.</p>
      <p><b>Stack:</b> TypeScript, React, Vite, zustand, styled-components, Material UI, Vitest. Algorithms run as async generators so playback can pause and resume, and tests check all six on edge cases.</p>
      <p><b>Measured:</b> with up to 24 bars per sort and a 4× CPU slowdown, at least 99.3% of frames finish within 16.7 ms (60 FPS). See the <a href="https://github.com/karan2oo3/sorting-algorithms-visualizer/blob/main/docs/PERFORMANCE.md">method and limits</a>.</p>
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
      <p><b>Status:</b> archived. Its Firebase database is offline, so sign-up and quizzes no longer work on the <a href="https://quizify-your-learning.vercel.app/">old site</a>. Replaced by <a href="https://github.com/karan2oo3/quizify-v2">Quizify v2</a>, which fixes its known limits: client-side scoring and no tests.</p>
    </td>
  </tr>
</table>
