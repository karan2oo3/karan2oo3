# Karan Kumar

Software engineer in Bangalore. I build checkout and payment systems at work, and full-stack web apps in TypeScript, React and Node.js on my own time.

[LinkedIn](https://www.linkedin.com/in/karankumar2003) · [Email](mailto:karankr.work@gmail.com) · [Resume (PDF)](assets/Karan-Kumar-Resume.pdf) · [Quizify v2 (live)](https://quizify-v2.vercel.app) · [Sorting Visualizer (live)](https://sorting-algorithms-visualizer-phi.vercel.app)

## Projects

<table>
  <tr>
    <td width="42%" valign="top">
      <a href="https://quizify-v2.vercel.app"><img src="assets/quizify-v2.png" alt="Quizify v2 results page after a round" /></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/karan2oo3/quizify-v2">Quizify v2</a></h3>
      <p>A quiz app where the server scores every answer and a Redis sorted set ranks players on a leaderboard that updates live.</p>
      <ul>
        <li>Express 5 API with httpOnly JWT cookies, PostgreSQL through Prisma, and leaderboard updates pushed over Socket.IO</li>
        <li>137 tests: API (Vitest, Supertest), web, and Playwright end-to-end, run in GitHub Actions on every pull request</li>
        <li>Measured on the live build: warm requests p50 about 190 ms, and a submitted quiz reaches connected clients' leaderboards p50 325 ms later (<a href="https://github.com/karan2oo3/quizify-v2#measurements">method</a>)</li>
      </ul>
      <p><a href="https://quizify-v2.vercel.app"><b>Live demo</b></a> · <a href="https://github.com/karan2oo3/quizify-v2">Code</a> · <sub>Free hosting: the first visit after a quiet spell takes about 30 s</sub></p>
    </td>
  </tr>
  <tr>
    <td width="42%" valign="top">
      <a href="https://sorting-algorithms-visualizer-phi.vercel.app"><img src="assets/sorting-visualizer.png" alt="Sorting Algorithms Visualizer running six algorithms side by side" /></a>
    </td>
    <td valign="top">
      <h3><a href="https://github.com/karan2oo3/sorting-algorithms-visualizer">Sorting Algorithms Visualizer</a></h3>
      <p>Steps through bubble, selection, insertion, merge, heap and quick sort, alone or all six side by side, counting swaps and comparisons.</p>
      <ul>
        <li>Each sort is an async generator, so playback can pause and resume mid-step</li>
        <li>Strict TypeScript; 77 tests check every sort on empty, duplicate-heavy and random arrays</li>
        <li>With a 4× CPU slowdown and up to 24 bars per sort, at least 99.3% of frames finish within 16.7 ms (<a href="https://github.com/karan2oo3/sorting-algorithms-visualizer/blob/main/docs/PERFORMANCE.md">method</a>)</li>
      </ul>
      <p><a href="https://sorting-algorithms-visualizer-phi.vercel.app"><b>Live demo</b></a> · <a href="https://github.com/karan2oo3/sorting-algorithms-visualizer">Code</a></p>
    </td>
  </tr>
</table>

Earlier: [Quizify v1](https://github.com/karan2oo3/quizify) (2024), React and Firebase. Archived; v2 rebuilds it with scoring on the server and tests.

## At work

- **Checkout and payments:** Node.js APIs for multi-step checkout, and Stripe webhooks that are safe to retry.
- **Client-specific features:** TypeScript and React work for individual clients across live products.
- **Internal tools:** admin and review screens in React and Next.js.

## Tools

TypeScript · JavaScript · React · Next.js · Redux Toolkit · Node.js · Express · PostgreSQL · Prisma · Redis · Socket.IO · Stripe · Firebase · Tailwind CSS · Vite · Vitest · Playwright · Docker · Turborepo · GitHub Actions · Figma
