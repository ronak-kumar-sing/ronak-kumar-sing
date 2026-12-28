[<img src="assets/ronak.svg" width="100%" alt="Ronak Kumar Singh — Full-stack developer for web and mobile">](https://profile-gamma-henna-24.vercel.app/)

<p align="center">
  <a href="https://profile-gamma-henna-24.vercel.app/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/ronak-km/">LinkedIn</a> ·
  <a href="https://leetcode.com/u/Ronak_Kumar_singh/">LeetCode</a> ·
  <a href="mailto:ronakkumar20062006@gmail.com">Email</a>
</p>

👋 I’m Ronak, a computer science student at **Lovely Professional University**. I build web and mobile apps with **TypeScript**. My [interactive system design lessons](https://visual-learning-eight.vercel.app/system-design) show what happens after you tap a button.

- I helped ship **two React Native apps** as an intern at **Runfly**.
- I led a team of four to **second place at IIITM Gwalior’s hackathon**. We built [Student Nest](https://student-nest.live/rooms) in 48 hours.

## Featured projects

<p align="center">
  <a href="https://github.com/ronak-kumar-sing/visual-learning"><img src="assets/visual-learning.svg" width="49%" alt="System Design Visualizer — 30 interactive lessons in Next.js and TypeScript"></a>
  <a href="https://github.com/ronak-kumar-sing/student-nest-frontend"><img src="assets/student-nest.svg" width="49%" alt="Student Nest — find rooms near campus with Next.js and React Native"></a>
  <br>
  <a href="https://github.com/ronak-kumar-sing/FreelanceGuard"><img src="assets/freelanceguard.svg" width="49%" alt="FreelanceGuard — AI contract prototype with FastAPI and PostgreSQL"></a>
  <a href="https://github.com/ronak-kumar-sing/Make-it-app"><img src="assets/make-it.svg" width="49%" alt="Make-it — study planner and focus timer in React Native and Expo"></a>
</p>

<details>
<summary><strong>How I built these projects</strong></summary>

- **System Design Visualizer** uses one set of [lesson steps](https://github.com/ronak-kumar-sing/visual-learning/blob/main/lib/system-design/lessons/reliability/idempotency.ts) to drive the diagram, narration and highlighted pseudocode.
- **Student Nest** lets students contact owners directly. The [room map](https://github.com/ronak-kumar-sing/student-nest-frontend/blob/main/src/components/rooms/room-map.tsx) hides exact addresses until owners share them. There’s also a [mobile app](https://github.com/ronak-kumar-sing/student-nest-mobile).
- **FreelanceGuard** drafts milestones from client chats and simulates payments. I [tested the AI](https://github.com/ronak-kumar-sing/FreelanceGuard/blob/main/docs/EVALS.md) on sample conversations to see which details it missed.
- **Make-it** saves the timer’s end time and [recalculates the time left](https://github.com/ronak-kumar-sing/Make-it-app/blob/d7144a600bfd4b71a4e0eb5e23ebee90840172f2/app/screens/TimerScreen.tsx#L206-L235) when you reopen the app.

</details>

## What happens if you tap “Pay” twice?

Your $149 payment goes through, but your phone goes offline before the receipt arrives. When you tap again, how can the server tell it’s a retry?

<details>
<summary><strong>Reveal the answer</strong></summary>

The app assigns each payment a unique ID called an **idempotency key**. It reuses that key on every retry. In my simulator, the server recognizes the key and returns the original receipt. Two requests, one $149 charge.

</details>

[**Try the simulator →**](https://visual-learning-eight.vercel.app/system-design/reliability-and-traffic/idempotency) · [All 30 lessons](https://visual-learning-eight.vercel.app/system-design)
