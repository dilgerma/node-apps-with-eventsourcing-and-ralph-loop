# Webinar: Production-Ready Node Apps

## Event Sourcing, Ralph-Loop & AI

This project demonstrates how to build a production-ready Node.js
application using **Event Sourcing**, **Ralph-Loop**, and AI-assisted
slice generation.

------------------------------------------------------------------------

## Getting Started

### 1. Build Slices with Ralph-Loop

This setup allows you to experiment with Ralph-Loop and Claude Code.

Run:

    ./ralph.sh

This starts Claude Code in a simple loop.\
It reads the slice definitions and generates the corresponding
implementation.

------------------------------------------------------------------------

## Skills

Find the skills in .claude/skills

## Slice Definitions

All slices are defined in:

    .slices/index.json

By default, the agent builds all slices with the status:

    "planned"

------------------------------------------------------------------------

## Running the Application

### 1. Prepare the Environment

Create a free account at:

https://supabase.com/

Then run:

    ./prepare-env.sh

Add your Supabase credentials to the `.env` file.

------------------------------------------------------------------------

### 2. Start the Application

    npm run dev

The application starts an Express server on:

    http://localhost:3000

------------------------------------------------------------------------

## Resources

-   Event Model (Miro Board):\
    https://miro.com/app/board/uXjVG-rAcdI=/?moveToWidget=3458764660219842110

-   Event Modeling Book:\
    https://leanpub.com/eventmodeling-and-eventsourcing

-   Self-Paced Learning:\
    https://www.eventsourcingcourse.com/

-   Event Modeling Toolkit:\
    https://nebulit.de/eventmodeling-tooling

------------------------------------------------------------------------

## Want to Apply This with Your Team?

If you want to onboard your team to Event Modeling and Event Sourcing,
let's talk.

Book a short call:\
https://tidycal.com/1gj56y6/15-minute-meeting
