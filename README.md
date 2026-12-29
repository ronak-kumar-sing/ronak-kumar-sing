[<img src="assets/masthead.svg" width="100%" alt="Ronak Kumar Singh — Full-stack developer">](https://profile-gamma-henna-24.vercel.app/)

<p align="center">
  <a href="https://profile-gamma-henna-24.vercel.app/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/ronak-km/">LinkedIn</a> ·
  <a href="https://leetcode.com/u/Ronak_Kumar_singh/">LeetCode</a> ·
  <a href="mailto:ronakkumar20062006@gmail.com">Email</a>
</p>

I study computer science at **Lovely Professional University** in Punjab, India. I build web and mobile applications with TypeScript, Next.js and React Native. During my internship at **Runfly**, I helped ship two mobile apps. I also built [System Design Visualizer](https://github.com/ronak-kumar-sing/visual-learning) to explain how web systems work.

## Can you prevent a double charge?

Your app sends a $149 payment with the key `pay-42`. The charge succeeds, but the app times out waiting for the receipt. **Pick an option** to see what happens when the app tries again.

<details name="payment-retry">
<summary><kbd>A</kbd> &nbsp; Use a new key, <code>pay-43</code></summary>

**Risk of a second charge.** The server has no receipt for `pay-43`, so it treats the retry as a new payment. Which key would lead it back to the first receipt?

</details>

<details name="payment-retry">
<summary><kbd>B</kbd> &nbsp; Reuse the key <code>pay-42</code></summary>

**Correct. Two requests, one $149 charge.** The server finds the saved receipt under `pay-42` and returns it. This is how an **idempotency key** makes a retry safe in this example.

<details>
<summary><em>What if the first request is still running?</em></summary>

In the [example API](https://github.com/ronak-kumar-sing/visual-learning/blob/main/lib/system-design/lessons/reliability/idempotency.ts), the server marks the key as busy while it processes the payment. A second request with that key gets `409 Conflict` until the receipt is ready.

</details>
</details>

<details name="payment-retry">
<summary><kbd>C</kbd> &nbsp; Send no key</summary>

**Request rejected.** This API requires a key and returns `400 Bad Request` without one. The original charge went through, but the app still has no receipt.

</details>

[Try the simulator](https://visual-learning-eight.vercel.app/system-design/reliability-and-traffic/idempotency) · [All 30 lessons](https://visual-learning-eight.vercel.app/system-design)

## Selected work

### [Student Nest](https://github.com/ronak-kumar-sing/student-nest-frontend)

Students can find rooms near campus and contact owners directly. The [map](https://github.com/ronak-kumar-sing/student-nest-frontend/blob/main/src/components/rooms/room-map.tsx) shows an approximate location until the owner shares the address. I led the four-person team that built the first version in 48 hours. We placed **second at IIITM Gwalior’s hackathon**.

[Browse rooms](https://student-nest.live/rooms) · [Mobile app](https://github.com/ronak-kumar-sing/student-nest-mobile)

### [FreelanceGuard](https://github.com/ronak-kumar-sing/FreelanceGuard)

This prototype uses AI to draft project milestones from client conversations. I [tested the drafts](https://github.com/ronak-kumar-sing/FreelanceGuard/blob/main/docs/EVALS.md) for errors in prices and deadlines. A FastAPI backend records simulated payments in PostgreSQL.

### [Make-it](https://github.com/ronak-kumar-sing/Make-it-app)

A study planner built with React Native and Expo. Its [focus timer](https://github.com/ronak-kumar-sing/Make-it-app/blob/d7144a600bfd4b71a4e0eb5e23ebee90840172f2/app/screens/TimerScreen.tsx#L206-L235) saves the end time and recalculates the time remaining when you return to the app.
