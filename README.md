# AlpacaLingua

Language learning platform for schools, independent teachers and their students. Lessons, homework, scheduling, progress and communication live in one place instead of five.

**Live:** https://alpacalingua.com

*This repository is a case study, not source code. The application itself is private. What follows is the architecture, the feature set and my role on the project.*

## The problem

Most language schools run on spreadsheets, messengers and paper. The schedule lives in one place, homework in another, progress in the teacher's head. Nobody has a single view: the student does not know what is due, the teacher rebuilds the same report every month, and the administrator cannot see how a group is actually doing.

## What it does

One system, three separate role-based experiences.

**Students** see their lesson schedule, submit homework, track their own progress over time and message their teacher directly.

**Teachers** manage groups and students, assign and grade homework, run the lesson calendar and follow per-student progress.

**Administrators** manage teachers, students and groups across the school, configure the platform and get the operational overview.

Each role has its own dashboard and its own access boundary. A teacher never sees another teacher's students; a student sees only their own record.

## Architecture

A TypeScript frontend and a Go API over PostgreSQL.

**Frontend.** Next.js and React with TypeScript. Server rendering for the pages that benefit from it, client state for the interactive dashboards. The three dashboard shells share one component library, so a change to a form or a table lands in all of them at once.

**API.** Go HTTP services exposing a REST API. Authentication and role resolution happen at the edge of every request, and authorisation rules live next to the handlers rather than in the UI, so the access boundaries hold no matter which client calls them.

**Data.** PostgreSQL. The schema models the relationships that actually matter in a school: a student belongs to groups, a group belongs to a teacher, homework belongs to a lesson, a submission belongs to a student and a homework. Progress is derived from those relations rather than stored as a denormalised score that drifts.

## Stack

`Next.js` `React` `TypeScript` `Go` `PostgreSQL` `REST` `JWT`

## My role

I designed and built the platform end to end: the PostgreSQL data model, the Go backend services and REST API, the three role-based frontends in Next.js and TypeScript, and deployment.
