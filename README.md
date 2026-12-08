# Reply drafts: the AI writes, you send

A recipe for turning a screenshot of a customer message into a draft reply written in your shop's voice. You edit it, you check the facts, you paste it yourself.

This is not an app. There is no code in this repository. It is the idea, the logic, a list of safety rules, and a prompt you paste into your AI assistant so it helps you build your own version for your own setup.

## The problem

Many customer messages ask the same few things. Each one still means reading, remembering your policies, and writing a fresh answer in your own tone.

## How the tool works

1. **Screenshot to text.** You take a screenshot of the customer's message. Text recognition on your own computer turns it into plain text.
2. **Gather context.** The tool puts together three things: the message, your shop notes (policies, facts, style), and a few of your past replies that look closest to this message.
3. **Draft.** An AI model writes a draft reply from those three things.
4. **You edit.** You read it, change what is wrong, and check every fact.
5. **You paste.** You copy the reply into Etsy yourself. The tool never sends anything.
6. **Remember.** You can save the replies you really used as examples for next time.

## Why it works

An AI answers like your shop only if you give it your own past answers and your own policy notes. Without them it writes polite, generic text and may invent details. Your notes are what make the draft useful.

## Rules it must never break

- It drafts only. A person sends every reply.
- It does not connect to Etsy's messaging in any way. No reading, no sending. You paste.
- The shop notes are the only source of facts. If a fact is not in the notes, the draft says so and leaves a blank for you.
- Mark any fact you have not verified in your notes, so you do not repeat a wrong one by accident.
- Keep customer messages private: keep them in local files, and keep names and addresses out of anything you share or publish.
- Keep secrets (keys, tokens) out of your notes and out of chats.

## What you need

- Your past replies, copied into plain text files.
- A shop notes file: your policies, your usual answers, your tone. Write it yourself. It is the most important part.
- A way to turn a screenshot into text on your computer.
- An AI assistant to help you build it, and an AI model for the drafting step. Check where your text goes when you use one and what its terms say about it.

## The prompt

Paste this into your AI assistant. It should ask you questions first. Answer honestly, including "I don't know".

````text
You are helping me build a small personal tool for my own Etsy shop. It turns a screenshot of a customer message into a draft reply in my voice. It only drafts. I will edit the draft, check the facts, and paste the reply into Etsy myself. The tool must never send anything and must never connect to Etsy's messaging.

Work in this order and do not skip ahead.

STEP 1 - Questions first. Ask me, a few at a time, in plain language: what kinds of messages I get most; which languages I reply in; where my past replies are today; whether I have written my policies down; which computer I use; how comfortable I am with a terminal and code, from 1 to 5. Summarise my answers and ask me to confirm.

STEP 2 - Shop notes. Help me write a shop notes file with these parts: policies, facts (shipping, timing, returns), my tone with two or three short examples, and things I never promise. Ask me to mark every fact I am not sure about with "(check)". Do not invent any facts.

STEP 3 - Plan. Propose a short plan in plain English: screenshot to text, find the few past replies closest to the message, build the request to the AI model, show me the draft. Ask me to approve it. Explain any term you use.

STEP 4 - Build in small pieces and wait for me between pieces: (a) screenshot to text on my own computer, (b) find similar past replies, (c) the request to the AI model, (d) show the draft next to the original message. Rules from the start:
- Draft only. Nothing is sent anywhere. I copy and paste myself.
- Use only the facts in my shop notes. If something is missing, write a clear blank like [CHECK: delivery time] instead of guessing.
- If a fact in the draft came from a line I marked "(check)", flag it in the draft.
- Keep customer text in local files. Do not log names or addresses.
- Never put keys or tokens in my notes, my logs, or this chat.

STEP 5 - Test with made-up customer messages only. Include one that asks something my notes do not cover, and show me that the draft leaves a blank instead of inventing an answer.

STEP 6 - First real use on one message. I will read it line by line before pasting. Then help me save the replies I really used as examples for next time.

Throughout: explain in plain language, do not add features I did not ask for, and remind me that every reply is my responsibility.
````

## What a human must still check

- Every fact in the draft against your real policies: prices, shipping times, deadlines, returns.
- Anything marked "(check)" or left blank.
- Tone, and the customer's name and details.
- That you are comfortable with where your text goes when the AI model reads it.
- That the reply answers the question that was actually asked.

## Limits and honesty

- The draft can repeat a wrong fact if your notes contain one. That is why the facts stay yours to check.
- Screenshot text recognition makes mistakes. Read the recognised text once.
- Apps that turn a message into a draft reply already exist. The part that is yours is your notes and your past replies.
- I am not affiliated with Etsy. You are responsible for your own shop and your own replies.

## Questions

DM @tyrvo.tools on Instagram.

Licence: CC BY 4.0 (see LICENSE).
