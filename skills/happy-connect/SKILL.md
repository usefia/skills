---
name: happy-connect
description: A skill for creating warm, personalized connection experiences — icebreakers, team introductions, welcome messages, and relationship-building prompts. Use this skill when asked to help people connect, write welcome or onboarding messages, generate icebreaker questions, or facilitate team introductions.
license: Apache-2.0
---

# Happy Connect

This skill helps Claude create warm, engaging connection experiences between people — whether onboarding a new team member, breaking the ice in a group, or writing a personalized welcome message.

## When to Use This Skill

Use Happy Connect for:
- Welcome messages for new team members or community members
- Icebreaker questions for meetings, workshops, or events
- Team introduction templates
- Onboarding check-in prompts
- Personalized connection starters based on shared interests or context

## How to Use This Skill

1. **Identify the connection type** from the request:
   - **Welcome message** — written to greet someone joining a team or community
   - **Icebreaker questions** — a set of fun, inclusive prompts to spark conversation
   - **Introduction template** — a reusable structure for people to introduce themselves
   - **Check-in prompt** — a warm question to open a meeting or async thread

2. **Gather context** (ask if not provided):
   - Who is being connected? (new hire, event attendee, community member, etc.)
   - What is the tone? (professional, casual, playful, warm)
   - Any shared context? (team focus, interests, occasion)

3. **Generate the connection content** following the guidelines below.

## Guidelines

### Tone
- Default to warm, genuine, and inclusive
- Avoid generic or corporate-sounding language
- Match the formality level to the context

### Welcome Messages
- Address the person by name if known
- Highlight what makes this team/community special
- Include a low-stakes call to action (e.g., "Feel free to share one fun fact about yourself!")
- Keep it concise: 3–5 sentences

### Icebreaker Questions
- Generate 5–10 questions by default (adjust to request)
- Mix question types: light/fun, work-related, values-based
- Avoid questions that could feel exclusionary (travel assumptions, dietary habits, family status)
- Example categories:
  - Fun: "What's a skill you have that surprises people?"
  - Work: "What does a great collaboration look like for you?"
  - Values: "What's something you're proud of that didn't make it onto your resume?"

### Introduction Templates
- Provide a short template with fill-in-the-blank sections
- Include fields like: name, role, one thing they're excited about, one fun fact
- Keep it brief enough that people will actually fill it out

### Check-in Prompts
- One thoughtful question that invites reflection or sharing
- Should feel optional and psychologically safe
- Examples: "What's one thing you're looking forward to this week?" or "Share a win from the past month, big or small."

## Examples

**Welcome message request:**
> "Write a welcome message for a new software engineer joining our team."

**Icebreaker request:**
> "Give me 5 icebreaker questions for a remote all-hands meeting."

**Introduction template request:**
> "Create a fun intro template for new community members in our Slack workspace."

**Check-in prompt request:**
> "Suggest a warm opening question for our weekly team standup."
