# Shashwat Mishra

I build Python and TypeScript applications and contribute fixes to open-source projects. I like debugging failures that only show up when two requests overlap, a dependency changes, or a test runs on someone else's machine.

## Projects I maintain

[**RESQ-AI**](https://github.com/shashwatmishra18/RESQ-AI) simulates flooding and rescue routes in a fictional city. I maintain the [setup and tests for Windows, Linux and macOS](https://github.com/shashwatmishra18/RESQ-AI/issues/20) and merged a [contributor's navigation changes](https://github.com/shashwatmishra18/RESQ-AI/pull/17) that separate planning from mission tracking.

Why does the planner check twelve destinations when only ten buildings are flooded? The model predicts exposure at two more. Following [feedback on the replay](https://github.com/shashwatmishra18/RESQ-AI/issues/21), I [separated those counts](https://github.com/shashwatmishra18/RESQ-AI/pull/22) and explained why closing every road leaves zero assignments.

[Try the interactive replay](https://shashwatmishra18.github.io/RESQ-AI/) · [Reproduce the case](https://github.com/shashwatmishra18/RESQ-AI/blob/main/docs/DEMO_B_UNREACHABLE_ROUTES.md) · [See the evaluation](https://github.com/shashwatmishra18/RESQ-AI/blob/main/docs/SCIENTIFIC_EVALUATION.md) · [Check CI](https://github.com/shashwatmishra18/RESQ-AI/actions)

The scenarios are synthetic and intended for learning and testing. [Report how the demo went](https://github.com/shashwatmishra18/RESQ-AI/issues/18)

[**FixNest**](https://github.com/shashwatmishra18/FixNest) tracks a repair from the tenant’s initial report to the technician’s final update. I built it with Next.js, PostgreSQL and Prisma.

After a [workflow review](https://github.com/shashwatmishra18/FixNest/issues/3), I [added a timestamped repair timeline](https://github.com/shashwatmishra18/FixNest/pull/5) with a next step for each role. A [three-session browser test](https://github.com/shashwatmishra18/FixNest/pull/6) follows the same repair through completion and checks that reopening it removes the previous technician’s access.

[Try the browser demo](https://shashwatmishra18.github.io/FixNest/) · [Ticket workflow tests](https://github.com/shashwatmishra18/FixNest/blob/main/scripts/integration.cjs) · [Verification history](https://github.com/shashwatmishra18/FixNest/actions/workflows/verify.yml) · [Share feedback](https://github.com/shashwatmishra18/FixNest/issues/1)

## Selected contributions

| Project | What changed | Where it landed |
| --- | --- | --- |
| Internet Archive · Open Library | Kept template deduplication local to each FastAPI request and fixed how list and series handlers access the current site. | [#14000](https://github.com/internetarchive/openlibrary/pull/14000) · [#13996](https://github.com/internetarchive/openlibrary/pull/13996) · [27 Oct 2026 deployment](https://github.com/internetarchive/openlibrary/releases/tag/deploy-2026-10-27-at-20-59) |
| Sphinx · sphinxcontrib-spelling | Restored spelling checks on older document trees and removed assumptions about which words a local dictionary accepts. | [#243](https://github.com/sphinx-contrib/spelling/pull/243) in [8.0.3](https://github.com/sphinx-contrib/spelling/releases/tag/8.0.3) · [#265](https://github.com/sphinx-contrib/spelling/pull/265) in [9.0.0](https://github.com/sphinx-contrib/spelling/releases/tag/9.0.0) |
| PDM · pdm-backend | Documented where a wheel build writes the version file and why a local install can skip that step. | [#320](https://github.com/pdm-project/pdm-backend/pull/320) |
| Mesa | Fixed the initial heading of boids in a visualization and added a regression test for the first frame. | [#4322](https://github.com/mesa/mesa/pull/4322) in [v3.5.5](https://github.com/mesa/mesa/releases/tag/v3.5.5) |
| FOSSASIA · Eventyay | Added Escape handling and focus restoration to schedule dialogs. Separately, I checked an Orders layout change at six viewport widths using a local Chromium fixture. | [#6801](https://github.com/fossasia/eventyay/pull/6801) · [Review on #8285](https://github.com/fossasia/eventyay/pull/8285#discussion_r4898516482) |

[More merged contributions](https://github.com/pulls?q=is%3Apr+is%3Apublic+author%3Ashashwatmishra18+is%3Amerged+-user%3Ashashwatmishra18) · [A Sphinx issue I reproduced](https://github.com/sphinx-contrib/spelling/issues/225#issuecomment-7425865154)

## More about me

[Government Policy Assistant](https://github.com/shashwatmishra18/Gov_Policy_Agent) retrieves passages from policy documents and checks the evidence behind generated answers. [Evaluation](https://github.com/shashwatmishra18/Gov_Policy_Agent/blob/main/docs/EVALUATION.md)

I’m pursuing a B.Tech in Computer Science at KIET, Ghaziabad, and a BS in Data Science and Applications at IIT Madras. I also work with C++, Java, React and FastAPI.

[LinkedIn](https://www.linkedin.com/in/shashwatmishra18/) · [Email](mailto:thissideshashwatmishra@gmail.com)
