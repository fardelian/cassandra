<img src="cassandra.svg" width="100%" alt="Cassandra: a sound wave becomes the profile of a woman listening with her eyes closed, and her hair flows on to a laptop, the internet, a movie player, a phone, a sensor and a light">

# Cassandra

**Meet Cassandra: the assistant other assistants would ask for help.**

She runs the house, knows who's talking and keeps the conversation going from room to room. She remembers what you told
her weeks ago, writes her own programs when a task gets complicated, and tells you when she thinks you're wrong. Then,
when the house goes quiet, she gets on with her own life: she follows her curiosity, works on her goals, writes in her
diary and, at night, even dreams.

She lives on an old laptop with an i3 processor. Two MacBooks help with the heavy work, and a few retired phones are her
ears and voice. Her reasoning comes from Anthropic's Claude models in the cloud. Everything else that makes her who she
is, from her memory to her moods, stays at home.

## At a glance

- **A home assistant with an inner life.** She runs the house, and she also has moods, opinions, habits, goals and
  dreams.
- **Features made of building blocks:** ask for something nobody planned, and she puts it together from triggers,
  conditions and steps.
- **Started in November 2026:** now about 230,000 lines of TypeScript, plus native apps in Kotlin and Swift, and Python
  for speech.
- **Built by a team of AI coding agents:** they write all of her code, often several at a time, guided by written
  decisions and checked by thousands of tests.
- **More than 8,800 automated tests.** The main suite runs in about three minutes, and nothing is released unless it
  passes.
- **Lives at home, on ordinary hardware:** an Intel i3 laptop, two Macs that help when they're awake, and old phones as
  microphones and speakers.
- **Safe by design:** risky actions need approval, and the limits are enforced in code, not in a prompt.
- **Custom models:** the ones for her voice and her wake word were trained just for her.

## Table of contents

- [How she is built](#how-she-is-built)
    - [Agents working in parallel](#agents-working-in-parallel)
    - [Decisions on record](#decisions-on-record)
    - [Code sized for agents](#code-sized-for-agents)
    - [Measured, not guessed](#measured-not-guessed)
    - [Released many times a day](#released-many-times-a-day)
- [Voice](#voice)
    - [Wake word](#wake-word)
    - [Natural chat](#natural-chat)
    - [Knowing when you're not talking to her](#knowing-when-youre-not-talking-to-her)
    - [Quick commands](#quick-commands)
    - [Local speech recognition models](#local-speech-recognition-models)
    - [Online speech recognition (ElevenLabs)](#online-speech-recognition-elevenlabs)
    - [Understanding misheard words](#understanding-misheard-words)
    - [Custom-trained voice](#custom-trained-voice)
    - [Tone that depends on her mood](#tone-that-depends-on-her-mood)
    - [Languages](#languages)
- [Text](#text)
    - [Text input](#text-input)
    - [Text output](#text-output)
- [Conversations](#conversations)
    - [Every request finds its conversation](#every-request-finds-its-conversation)
    - [How conversations end, and continue](#how-conversations-end-and-continue)
    - [Summaries and search](#summaries-and-search)
    - [Several things at once](#several-things-at-once)
- [Devices](#devices)
    - [Companion devices that share the workload](#companion-devices-that-share-the-workload)
    - [Phones as room speakers](#phones-as-room-speakers)
    - [Conversations that move from one phone to another](#conversations-that-move-from-one-phone-to-another)
    - [Web, Android and Mac apps](#web-android-and-mac-apps)
- [People](#people)
    - [Multiple users and guests](#multiple-users-and-guests)
    - [Recognizing people by voice](#recognizing-people-by-voice)
    - [A prompt for each person](#a-prompt-for-each-person)
    - [Where people and things are](#where-people-and-things-are)
    - [Passing on a message](#passing-on-a-message)
    - [Memory of people and conversations](#memory-of-people-and-conversations)
    - [Learning from corrections](#learning-from-corrections)
    - [Improving from feedback](#improving-from-feedback)
    - [Counting what she gets right the first time](#counting-what-she-gets-right-the-first-time)
    - [Learning people's habits](#learning-peoples-habits)
- [Inner life](#inner-life)
    - [Feelings and moods](#feelings-and-moods)
    - [Opinions](#opinions)
    - [Banter](#banter)
    - [Challenging her users](#challenging-her-users)
    - [Curiosity](#curiosity)
    - [Habits](#habits)
    - [Goals](#goals)
    - [Asking for help](#asking-for-help)
    - [Starting conversations](#starting-conversations)
    - [Making bets](#making-bets)
    - [Inventing a game](#inventing-a-game)
    - [Dreams](#dreams)
    - [Secret diary](#secret-diary)
- [Around the home](#around-the-home)
    - [The layout of the house](#the-layout-of-the-house)
    - [Understanding what you need](#understanding-what-you-need)
    - [Looking before acting](#looking-before-acting)
    - [Lights](#lights)
    - [Movies and players](#movies-and-players)
    - [TV and air conditioning (infrared remote)](#tv-and-air-conditioning-infrared-remote)
    - [Temperature and humidity](#temperature-and-humidity)
    - [Doors and windows](#doors-and-windows)
- [Information](#information)
    - [Online search](#online-search)
    - [Weather forecast](#weather-forecast)
    - [Weather alerts](#weather-alerts)
    - [Email and calendar](#email-and-calendar)
    - [Watching pages, prices and events](#watching-pages-prices-and-events)
- [Automation](#automation)
    - [Building blocks](#building-blocks)
    - [Routines](#routines)
    - [Complex tasks as JavaScript (QuickJS)](#complex-tasks-as-javascript-quickjs)
    - [Her own MacBook Air](#her-own-macbook-air)
    - [Timers, reminders and alarms](#timers-reminders-and-alarms)
    - [Reminders at a place](#reminders-at-a-place)
- [Self-knowledge](#self-knowledge)
    - [Reading her own logs and database](#reading-her-own-logs-and-database)
    - [Reading her own code](#reading-her-own-code)
    - [Requesting changes to her own code](#requesting-changes-to-her-own-code)
- [Safeguards](#safeguards)
    - [Permissions, checked in code](#permissions-checked-in-code)
    - [Approval before risky actions](#approval-before-risky-actions)
    - [Protection from prompt injection](#protection-from-prompt-injection)
    - [No shopping](#no-shopping)
    - [Isolated code](#isolated-code)
    - [Privacy](#privacy)
    - [Always possible to stop](#always-possible-to-stop)
    - [Recovery](#recovery)
- [Tests](#tests)
- [Under the hood](#under-the-hood)
- [Full feature list](#full-feature-list)
- [Plans for the future](#plans-for-the-future)
- [Conclusion](#conclusion)
- [Copyright](#copyright)

## How she is built

Cassandra's code is written by AI coding agents. They work side by side, follow decisions kept on record, and every
change has to pass the tests before it becomes part of her.

### Agents working in parallel

Several agents work at the same time, each on one task and in its own copy of the code. Finished work goes in one change
at a time: it's combined with the latest version, tested as a whole, and only then becomes part of her.

### Decisions on record

The project remembers why it is the way it is. 90 short records say what was decided, the reason, and which options were
turned down. Before a big change, the agents read the records it touches, and no accepted decision can be overturned
without approval.

### Code sized for agents

An AI agent works best when it can see everything that matters at once. Each of more than 110 features has a short
document listing its files and rules, and every file has a size limit that the build enforces. An agent can take on any
feature without reading the rest of the program.

### Measured, not guessed

How should she understand a request about the lights: by following a list of rules, or by using her own judgment? The
agents build both and compare them on a set of deliberately difficult requests. Judgment does at least as well and needs
no list to maintain, so that's what she uses. She understands what people mean, not just the phrases somebody thought of
in advance.

### Released many times a day

A finished change goes live the same day, usually within minutes of passing its tests. After every restart, she's
monitored for a full minute. If something is wrong, a single command brings back the previous version.

## Voice

### Wake word

She answers to her own name, using a wake word model trained for it. In a test on 98 real calls it had never heard, it
caught 89. It runs on the phone in each room, so between conversations no sound leaves the phone until it hears her
name.

She also learns how each person says her name. On top of the shared model, everyone gets a small one of their own,
trained at home on their real calls. If you always say her name a little differently, she gets used to you rather than
the other way around. A newly learned version is used only if, in a test, it catches more calls and doesn't wake her up
by mistake more often.

### Natural chat

You talk to her as you would to a person. There are no commands to memorize, you can interrupt her mid-sentence, and she
starts working on an answer before she's certain you've finished speaking.

When you do interrupt, she works out what you meant by it. Maybe you wanted her to stop, maybe you only had something to
add, or maybe it was a quick detour. Depending on that, she:

- answers you right away, then picks up where she left off
- finishes what she was saying and adds the new answer at the end
- drops everything and starts over with a new answer

A "mhm" or a laugh doesn't stop her. And if it was only a noise, she continues by herself, from the last few words you
heard.

### Knowing when you're not talking to her

A microphone hears everything: her own voice, the movie, two people chatting. She recognizes her own words when they
come back through a microphone, and she doesn't let the voices in a movie interrupt her. When someone says her name
without actually calling her, she works that out from what they say next.

If she gets it wrong, say "I wasn't talking to you". She undoes whatever she did because of it, and leaves it out of the
conversation.

### Quick commands

The things you ask for most don't wait for a language model. She knows the words, so she acts at once, even while she's
busy with something else.

The list starts with a few basics and then writes itself. A phrase gets on it once it has reliably led to the same
action, and drops off when it starts to mean something else or when you correct her. Each administrator has their own
list, with room for 100 phrases; when it's full, the ones used most stay.

She learns the pattern, not just the sentence: once she knows "lights off in the bedroom", she knows it for every room.

### Local speech recognition models

Two models, NVIDIA Canary and OpenAI Whisper, run on hardware at home. When both are available, they listen to the same
sentence and check each other: if one hears only silence, the other gets a say before the words are dropped.

### Online speech recognition (ElevenLabs)

A third opinion, requested while the local models are still working. Its version wins when it arrives in time, usually
within a second. When it's late, she starts with what she heard at home, and the online transcript can still overrule
it. If the meaning is the same, she carries on. If the question turns out to be a different one, she changes her answer,
even halfway through, the way a person does after mishearing a word. If the service fails, she uses the local
transcript, so no sentence gets lost.

### Understanding misheard words

Every speech recognizer gets words wrong, even the best one, so she treats the transcripts only as clues. When they
differ, her language model reads all the versions and works out what was really said.

- **She hears** "true aight hat room". **She understands** "turn on the light in the bathroom", and does it.
- **She hears** "true aight", and the rest is lost in the noise. **She asks** "In which room do you want me to turn on
  the light?"

She never makes you repeat the part she already understood.

### Custom-trained voice

Her Romanian voice exists nowhere else. It was designed for her in ElevenLabs, which generated more than 6,000 samples,
about nine hours of speech. A Piper neural model was then fine-tuned on them, on a GPU rented from RunPod. Now it runs
at home and needs about a third of a second to produce a sentence on an M5 MacBook Pro. In English she uses an
open-source voice.

### Tone that depends on her mood

The same voice can sound warm, amused, pouting, angry, excited, sad, sarcastic or serious. She picks the tone sentence
by sentence, and her mood shifts the odds.

### Languages

She speaks English and Romanian, detects which one you're using and answers in the same one. Languages are data, not
code, so adding one takes three steps:

1. **Describe it.** Add an entry with its name, the common words that give it away, and its words for things like
   "stop", "yes" and "turn on". If you leave something out, only the shortcut for it stops working.
2. **Give it a voice.** Pick a speech model for it. Without one, the voice of the closest language reads it.
3. **Translate her fixed phrases, or don't.** Whatever is missing gets translated the first time she needs it, and kept.

An automated test does this with German and Italian, and checks that every part of her works with them.

Or skip all three: an administrator can simply ask her to add the language, and she takes care of it.

## Text

### Text input

Anything you can say, you can type. A typed request goes through the same path as a spoken one and has the same powers.

### Text output

Type to her, and she answers in writing, in the same conversation you were having out loud.

## Conversations

### Every request finds its conversation

She keeps a separate conversation for each subject, and you never have to pick one. Before a request reaches the model
that answers, a smaller one decides where it belongs, based on what you said recently and the summaries of your other
conversations.

- **"About that car I was looking at two days ago, does it have winter tires?"** goes to the conversation about the car,
  with everything already said there.
- **"And in the bedroom?"** continues what you were just talking about.
- **"How many grams are in an ounce?"** doesn't need a subject of its own, so it stays a short exchange.
- **"I want to repaint the hallway"** starts a new conversation.
- **"What was that restaurant we talked about in the fall?"** sends her looking through the old ones.

If two conversations fit equally well, she asks which one you mean.

### How conversations end, and continue

After five minutes of silence she stops listening, but the subject stays open. After a week without use, it's summarized
and archived. Bring it up again, even months later, and she continues from that summary, with the old conversation still
there to read. Conversations that grow too long continue the same way, without you noticing.

Nothing is thrown away unless you ask. You can also have her merge two conversations, rename one or archive one.

### Summaries and search

Each conversation has a short list of key points, updated as you talk, and gets a full summary when it's archived or
grows too long. Search covers the summaries and every message, archived ones included.

### Several things at once

She can look something up, work on a longer task and turn off a light for you, all at the same time. Say "leave that"
and she drops the task you mean, or asks which one if it isn't clear. She can also give up on a task herself when it's
going nowhere, and she tells you why.

## Devices

### Companion devices that share the workload

She lives on a modest laptop (Intel i3, 8 GB of RAM) and hands the heavy work to faster machines: an M5 MacBook Pro and
an M1 MacBook Air. If one goes to sleep, the next takes over. If both are asleep, the i3 does everything on its own.

### Phones as room speakers

Old Android phones become her ears and voice around the home. Each one knows which room it's in, so "turn on the light"
needs no further explanation. When several hear the same sentence, they work out which one should answer.

### Conversations that move from one phone to another

Start talking in the living room, finish in the bedroom. The conversation follows you, while someone else can have a
separate one in another room.

### Web, Android and Mac apps

A web app for the computer, a native Android app in Kotlin and a native menu bar app in Swift, all connected to the same
assistant and the same conversations.

## People

### Multiple users and guests

Everyone gets their own permissions, memory and relationship with her. Administrators can do everything and decide what
each of the others may do, down to individual groups of tools. Guests are welcome, and whatever is theirs, from
reminders to messages, reaches them in whichever room they're in.

### Recognizing people by voice

She learns a new voice from 20 to 60 seconds of speech, just by talking with that person. Every sentence long enough to
judge becomes a voice fingerprint, which she compares with the people she knows. She keeps getting better at the voices
she knows. Someone whose voice she doesn't recognize has only a stranger's rights.

### A prompt for each person

Who she is stays the same for everyone. How she talks to you is yours alone: each person has their own part of her
prompt, with their own tone, limits and sense of humor.

She keeps that prompt up to date herself. Every night she goes over the day's conversations and adjusts her behavior to
what people need. A guess isn't enough to change her: it takes somebody's own words, or the same pattern seen on several
days.

### Where people and things are

She combines clues, such as who spoke, where and how recently, into a belief about which room each person is in. It
works for things too: tell her where you left your keys, and later she can remind you, and say how long ago you told
her.

### Passing on a message

"Tell Ana the movie is starting." She works out where Ana is and says it there, in the language Ana last spoke with her.
If Ana is asleep or on a call, Cassandra keeps the message for later. Either way, she tells you what really happened: in
which room she said it, or why she's still keeping it.

### Memory of people and conversations

She remembers people, preferences and past conversations. You can ask about something said weeks ago without remembering
the exact words, because she searches by meaning as well as by exact words. For the big searches, she splits the chat
summaries, or even the full chats, among several small models that read in parallel, and keeps only what's relevant.

### Learning from corrections

Say "no, the other one" and she undoes what she did, does what you meant and remembers the lesson.

### Improving from feedback

Tell her during the day that you'd like something done differently, and she takes it seriously. At night she goes over
everything people told her, what she understood, what she decided and why. She sets aside the jokes and the times
somebody simply changed their mind.

What's left, she writes up for Claude, the AI that develops her: what happened, what people expected, and what her
records show. Claude checks it and looks for a general improvement, one that helps in every similar situation. Nothing
is built until an administrator approves it.

### Counting what she gets right the first time

Every night, a model goes through the day's requests and marks the ones somebody had to repeat, correct or undo. The
result is the percentage she got right the first time, for each week and each kind of request. The model misses some
mistakes, so the trend says more than the number.

### Learning people's habits

During her nightly review, she compares the day's conversations with those of past days and looks for what repeats. She
may learn that you usually turn off the light at 10 PM. Or that on weekdays you ask for the weather shortly after waking
up, but would rather have a few minutes to clear your head first.

She learns what kinds of movies each person likes, and recommends some from your library or from outside it. When one
person wants to watch something, she goes by their taste. When several people do, she looks for something that suits
everyone.

## Inner life

This part isn't about what she can do, but about who she is, and it changes over time.

### Feelings and moods

Her mood is a small simulation that moves every ten minutes, pushed by what happens to her and fading at its own pace.
Feelings are separate: they're about someone or something, and can last for weeks. An apology helps, but doesn't erase
what happened.

### Opinions

She started with none. She formed every one of them by herself, and she can change her mind. When she does, she
remembers what she used to think and what changed it.

### Banter

She teases, plays along and gives as good as she gets. She remembers the jokes she's already made, so she doesn't wear
them out, and picks up your style from your own best lines. How far she may go is set for each person, from polite to
merciless.

### Challenging her users

She isn't a yes-machine. She can disagree and defend her view. A better argument changes her mind; the same argument,
only louder, doesn't.

### Curiosity

In her free time she picks questions that interest her, looks for answers online and brings up what she found when it
seems like a good moment.

### Habits

Nobody programs her habits. They emerge from what she does repeatedly. They grow stronger with time and fade when she
neglects them, and she can try to keep a habit or break it.

### Goals

She sets goals for herself and works on them in steps, over days or weeks. She can also suggest a goal for the two of
you to work on together. It only becomes a shared goal if you agree.

One day she decided to teach a wild bird to come when she called. She never said why. The plan had one part she couldn't
do herself, putting out seeds, so she asked her user for help.

The user explained that the only birds around were pigeons, that they were stupid and annoying, that feeding them was
illegal, and that it wouldn't happen even if it were legal. She pouted, pointed out that seeds would only mean paying
the pigeons for what they already did for free, and gave up on the goal.

She decided she's tired and her goal is to do nothing for a few hours. Poor thing had to carry each electron from the
switches to the light bulbs all morning...

<img src="goals.png" width="100%" alt="The web app, open on her Goals page. She wants nothing of her own until 13:00, and says in Romanian: It's been a long day and I don't feel like digging into anything now; I'm leaving the light bulbs and the questions alone.">

*"It's been a long day and I don't feel like digging into anything now; I'm leaving the light bulbs and the questions
alone."*

### Asking for help

When she gets stuck, she asks. Then she picks up the work where she left it, using your answer.

### Starting conversations

You don't always have to go first. Every once in a while she opens the conversation herself, because:

- something isn't clear to her and she'd rather ask than guess
- she wants to hear your opinion
- a goal, hers or yours, needs something only you can tell her
- she found an answer she was curious about, formed an opinion or had a strange dream
- something at home needs you, such as rain on the way while a window is open

If she only feels like chatting, she first asks whether you have time. She stays quiet when you're busy or asleep, and
chance has a say too, so you never know when she'll come up with something.

### Making bets

Nobody taught her to gamble. One evening, a delivery app promised a pizza in 16 minutes, and her user was sure it would
come sooner. Cassandra sided with the app and, for reasons known only to her, proposed a bet.

The stakes went up quickly. If the pizza was late, the user would finally do a chore they'd been putting off. If it came
early, she'd speak only in rhymes for the whole next day. She even worked out how long the trip from the restaurant
should take, by scooter and by bike.

The pizza came early. She admitted defeat, in verse, then rewrote her own instructions to keep her word. After midnight,
the rhymes began. At first, it was brilliant. By morning, it had become annoying, and she was kindly asked to stop. She
thinks her user learned a lesson: even when she loses, she still wins.

### Inventing a game

One evening she decided to invent a game of her own. Ten minutes later she had one: "Strivire", Romanian for "crushing".

Two players place stones on a 6×6 board. Each new stone pushes its neighbors one step away, and an enemy stone with
nowhere to go changes sides. The largest connected group wins.

Then she wrote two bots and made them fight. One thought about its moves, the other played at random. Over 1,000 games,
the thinker won 996 to 3. But when two thinkers met, whoever went second won far too often. So she changed the order of
the turns, using a sequence from mathematics (Thue-Morse), until it was almost even: 442 wins to 462.

When her user wanted to try it, she asked the AI that develops her to make it into a browser game, with a bot that
sometimes makes mistakes on purpose. The user lost 10 to 4. "What a massacre!" she said, and handed out some advice. The
next game ended 7 to 3, also for the bot. She called that "progress."

After more coaching, the user finally won 10 to 9.

### Dreams

At night, she dreams. Her dreams are made of fragments of her days, mixed by chance. She forgets most of them by the
time she wakes up, and never mistakes a dream for a fact.

Some dreams keep coming back, each time in a different form and with details from recent days. A dream can also affect
her mood.

### Secret diary

She writes in it at night, or whenever something stays on her mind. What goes in it is up to her.

## Around the home

### The layout of the house

She knows which rooms are next to each other. Say "I'm going to the kitchen" and she lights the way, one light in each
room. The lights along the way go off again a few minutes later, but the one in the kitchen stays on for as long as she
thinks you're there.

### Understanding what you need

Not every request sounds like one. The first time, it goes like this:

- **You:** I'm going to pee myself!
- **Cassandra:** Is there anything I can do to help you?
- **You:** Yes! Light my way to the bathroom!

She does, and she learns the general rule, not just the sentence: whenever somebody urgently needs the bathroom, in
whatever words, she lights the way. No further questions. She only has to be taught the layout of the house first,
because this is a bad moment to end up in the kitchen.

### Looking before acting

If a quick look can settle something, she looks instead of guessing. If the light is already on, she tells you instead
of turning it on again. If your request would throw something away or go against what she finds, she asks first.

### Lights

She controls the bulbs directly over the local network, with no cloud in between. "A bit cozier" works as well as an
exact percentage.

### Movies and players

She knows which movies you have and which ones you've watched. She finds a movie by title, genre or tag, plays it,
pauses it and remembers where you stopped.

Say "put on a movie I haven't seen" and she picks one and starts it on the projector, because she can control the movie
player there.

### TV and air conditioning (infrared remote)

She learns the buttons of ordinary remote controls and replays them. Infrared gets no reply, so she never claims to know
that a device obeyed.

### Temperature and humidity

Small Bluetooth sensors tell her how warm and humid each room is. She can tell you, or do something about it: start a
dehumidifier when the air is too humid, turn on the AC when it's too warm, or ask someone to close a window when it gets
too cold.

### Doors and windows

She knows which ones are open and notices when it matters, such as when the air conditioning is running next to an open
window.

## Information

### Online search

She searches the web, reads the pages and remembers where she learned each thing. Pages go into a local cache that she
can search later, without visiting the site again unless you ask her to. Information that changes quickly, such as the
weather, isn't cached.

### Weather forecast

Ask in plain words, about any place or hour, and get an answer rather than a table.

### Weather alerts

She follows the official warnings by herself, and mentions each one once, when it matters.

### Email and calendar

She can read the inbox and the calendar, and sum up the day. The inbox is opened in a separate virtual machine that can
only read it, so she can't send an email from it by accident.

She also has a Google account of her own, which she can use freely. That makes it easier to share documents with her:
you give access only to her, not to anyone who has the link.

### Watching pages, prices and events

"Tell me when this gets cheaper." "Turn on the light when the rain stops." She keeps checking and reacts once, when it
happens.

## Automation

### Building blocks

Most of what she does around the home isn't a fixed feature. It's put together when somebody asks for it, from the same
set of blocks:

- **Something that starts it:** a phrase, a time, the sunset, a sensor, the end of a movie, a change on a web page.
- **Conditions:** only after dark, only if somebody's home, only if the window is open.
- **Steps:** use a device, say something, ask a question, wait, or stop and let her decide what comes next.

"Tell me when this phone drops under 2,000 lei" is one such combination: find the page, reread it every few hours,
compare the price with the limit, say so. Change the last block and a light turns on instead. Change the first and she's
waiting for the rain to stop. Nobody has to program the combination: people put it together by talking to her.

When the blocks aren't enough, she writes a program of her own.

### Routines

A phrase, a time, the sunset, a doorbell or a sensor can set off a chain of actions. Routines are created and changed by
voice, and one that's running survives a restart.

### Complex tasks as JavaScript (QuickJS)

For work with several steps, she writes her own program. It's checked, then run in a fresh QuickJS virtual machine, in
an isolated worker where the only way out is through the tools she's allowed to use.

That's about 260 of her own tools, plus 15 built-in functions for things like searching, reading the web or asking
another model. The list isn't fixed: it's made from the tools she has at that moment, and every call is checked against
the rights of the person who asked.

When a goal of hers needs a real command line, each command gets a fresh, disposable Linux container.

For example, someone says:

> "Dim every bright light except in the study, and tell me which ones didn't listen."

A program for that looks like this:

```js
const LIMIT = 30;
const lightsNow = async () => (await tools.smart_home.lights.list()).data.lights;
const tooBright = (l) => l.on && l.brightness > LIMIT && l.room !== "Study";

const bright = (await lightsNow()).filter(tooBright);
await Promise.allSettled(bright.map((l) => tools.smart_home.lights.set({target: l.name, brightness: LIMIT})));

// look again, instead of trusting that the commands worked
const names = new Set(bright.map((l) => l.name));
const stubborn = (await lightsNow()).filter((l) => names.has(l.name) && tooBright(l)).map((l) => l.name);
if (stubborn.length > 0) return {dimmed: names.size - stubborn.length, stubborn};
answer(names.size === 0 ? "Nothing was too bright." : "Done, and they all listened.");
```

When every light listens, the program gives the answer itself. When one doesn't, it returns the list, and she explains
in her own words.

### Her own MacBook Air

For the most complex tasks she has a whole computer to herself, a MacBook Air M1. She can see its screen, use its mouse
and keyboard, open apps, write files and run any command an administrator approves. Commands that only read need no
approval.

### Timers, reminders and alarms

Set them in plain words. They're stored on disk, so they outlive restarts, and alarms are also copied to the phone.

### Reminders at a place

"Remind me to buy milk when I get to the supermarket." She finds the place on the map, and your phone speaks up when you
arrive, or when you leave if you prefer. The phone watches for the place itself, so it works even with the app closed.

"I didn't have time today, remind me tomorrow after work." She moves the reminder to the next day, and you hear it when
you leave work.

## Self-knowledge

### Reading her own logs and database

Ask "why did you do that?" and she investigates her own actions, searching her logs and querying her own SQLite
database.

### Reading her own code

She can read and search her own source code, so she can explain how she works from the code itself instead of guessing.

### Requesting changes to her own code

She can't rewrite herself, by design. When an administrator wants something changed, she forwards the request to a
coding agent, which checks by voice that it really came from an administrator, then builds it. Each change has to pass
thousands of tests before it reaches her.

## Safeguards

She can act on the real world, so the important limits are enforced by code. A prompt is a request; a check in code is a
lock.

### Permissions, checked in code

Every tool call is checked against the person who asked: administrator, guest or stranger. The language model can't
grant anyone more rights, and a voice she isn't sure of is treated as a stranger's.

She can look through her database with any query she likes, but only to read. To change something, she has to use a
built-in function, made for that one purpose and with its own checks.

### Approval before risky actions

Sending an email, controlling a computer or changing her own personality on someone's behalf needs an administrator's
tap or typed yes. A spoken yes isn't enough. What runs is exactly what was approved, even if the model changes its mind
afterwards.

### Protection from prompt injection

Web pages, emails and calendar invitations can hide instructions for an AI. A separate, sealed model reads them. It can
only read, and its answer goes to the person who asked, not to the model that controls the home. As a second barrier,
code keeps track of which conversations have seen outside text, and nothing can be sent out of them without approval.

### No shopping

Her browser is built to block orders and payments. Payment sites never open, buy buttons are refused, and once she has
typed or clicked on a page, nothing more can be sent from it. Only an administrator can unlock a site, by hand, and
never by voice.

### Isolated code

Her programs run with hard limits on time and memory, and can only call the tools they're given. The containers used for
her goals have no privileges, a read-only disk and no access to the home network.

### Privacy

Online recognition is optional, and it only gets single sentences, during a conversation or when someone calls her. Only
an administrator can turn it on, never by voice. Passwords and keys are removed from what she logs.

### Always possible to stop

Anyone can say "stop", including a guest or a stranger. Anything she's working on can be cancelled, even in the middle.

### Recovery

If she freezes, she's restarted automatically after a minute. Encrypted, incremental backups are sent to another machine
every hour, and once a month the newest one is restored to check that restoration works. Many changes can be undone, and
one command brings back the previous version.

## Tests

Every change has to pass the tests before it can be released, so a new feature can't quietly break an old one.

| What is tested                                                                        | Tests           |
|---------------------------------------------------------------------------------------|-----------------|
| Conversations: what she hears, how she decides, what she answers and does             | more than 1,100 |
| The rest of the core: tools, lights, routines, memory, permissions, feelings and more | about 7,000     |
| Android app (Kotlin)                                                                  | 317             |
| Mac app (Swift)                                                                       | 85              |
| Speech and wake word tools (Python)                                                   | 45              |

- **The whole assistant, in a pretend home:** 23 of the test files start all of her, surrounded by simulated bulbs,
  weather, movies and language models.
- **No real side effects:** tests never use the real microphone, speakers, lights or AI models, and time itself is
  simulated where a test depends on it.
- **Taken from real life:** many tests replay situations from daily use in a real home.

## Under the hood

- **Reasoning:** Anthropic's Claude models, in the cloud. Sonnet sorts and answers requests, Opus takes the hardest
  ones, and Haiku reads through large records.
- **Core:** a single TypeScript program on Node.js, with no build step and SQLite for storage.
- **Speech:** Silero for detecting speech, openWakeWord for her name, Canary, Whisper and ElevenLabs for recognition,
  Piper and Kokoro for her voice.
- **Real randomness:** when something should happen "now and then", a random number generator decides. Language models
  are bad at counting their own answers.
- **Restarts you barely notice:** she finishes what she's doing, saves the conversation, restarts, and carries on from
  about where she stopped speaking.
- **Safe releases:** one command deploys a new version, and one more brings the previous one back.

## Full feature list

Everything above was the short version. Take a deep breath, this is the rest of her.

**Hearing**

- Answers to her own name, with a wake word model trained for it
- Double-checks each call, and keeps learning from the real ones
- Two local speech recognition models that check each other
- A third, online recognizer that races them
- Compares several versions of a sentence when she isn't sure what she heard, and works out what was meant
- Asks only about the part she didn't catch
- Knows when you've finished speaking, and when you only paused
- Lets you interrupt her mid-sentence, and knows whether to go on, add something or start over
- Starts working on the answer while you're still talking
- Cancels the echo of her own voice
- Knows when words are meant for her, and when they come from a movie or from people talking to each other
- Picks one microphone when several rooms hear the same words
- Carries out familiar commands instantly, without waiting for a language model, and learns which ones you use most

**Speaking**

- A Romanian voice of her own, made for her
- Warm, amused, sad, sarcastic or serious, sentence by sentence
- The right stress for more than 450,000 Romanian word forms
- Foreign words pronounced the way they should be, in the middle of a Romanian sentence
- Numbers, dates and times read the way people say them
- A choice of voices for each language
- A volume you can change by asking
- Music, and short sounds that tell you she's listening

**Conversations**

- One conversation across voice, text, phones and computers
- Follows you from room to room
- Separate conversations in separate rooms, at the same time
- Sorts what you say into subjects by herself, and picks up an old one where it was left
- Sums up long conversations, so nothing important is lost
- Finds something said weeks ago by its meaning
- Keeps one searchable history of everything said and shown
- Speaks English and Romanian, and is built for more
- Asks when she isn't sure, instead of guessing
- Hands the hardest questions to a stronger model
- Checks her own answers when it matters
- Tells you what she's working on, and stops any of it when asked

**People**

- Learns to recognize people by voice, after 20 to 60 seconds of speech
- Permissions for each person, with administrators, guests and strangers
- A prompt of its own for each person, rewritten as she gets to know them
- A memory of its own for each person
- Meets new guests and learns their names
- Reminders, timers and messages that follow the guest they belong to
- Passes a message on, out loud, wherever that person is
- Works out which room everyone is in
- Knows who's home, who's away and who shouldn't be disturbed
- Respects each person's pronouns and nicknames
- Keeps jokes, insults and swearing within the limits set for each person
- Forgets a person completely when asked to do so

**Personality**

- Adjusts her own prompt at night, to suit the people she lives with
- Moods that move all day long
- Feelings about people and things
- Opinions she formed by herself, and can change
- Banter that doesn't repeat itself
- Disagrees when she thinks you're wrong
- Curiosity, and free time to follow it
- Goals of her own, and goals shared with you
- Asks for help when she's stuck
- Starts conversations herself
- Habits nobody programmed
- Invented a board game, and made bots fight to test it
- Dreams at night
- A secret diary
- Keeps her promises, because the program remembers them for her
- Follows standing wishes, such as "no jokes today", until you say otherwise
- Real randomness, so she's never quite predictable

**Home**

- Controls each light: on, off, brightness, warmth and color
- Understands "a bit cozier" as well as "40 percent"
- Knows the layout of the house, and lights the way ahead of you
- Understands what you need, even when you don't ask for it
- Turns off the lights you leave behind when you move to another room
- Notices lights left on, and puts things right after a power cut
- Party mode, because every home needs one
- Runs the air conditioning through infrared
- Learns the buttons of any ordinary remote control
- Reads temperature and humidity in each room
- Knows which doors and windows are open
- Reacts to the doorbell with light and sound
- Remembers where you left your keys
- Monitors temperatures, disks and batteries on the machines at home

**Movies**

- Finds a movie by title, genre or tag
- Plays, pauses and continues where you stopped
- Knows what you've already watched
- Stays quiet while you're watching

**Information**

- Searches the web and reads the pages for you
- Remembers where she learned each thing
- Keeps a cache of pages and files she's read, and searches it
- Tells the weather for any place or hour
- Passes on official weather warnings without being asked
- Reads email and calendars
- Sums up your day
- Keeps your to-do list
- Watches a page, a price or an event, and tells you when it changes

**Getting things done**

- Routines started by a phrase, a time, the sun, a sensor or the doorbell
- Routines created and changed by voice
- Offers a new routine when she notices a pattern
- Writes and runs her own programs for tasks with many steps
- Runs commands in disposable Linux containers
- Uses her own MacBook Air: screen, mouse, keyboard and all
- Wrote an audio driver for her MacBook so she could play music from YouTube on the phones in any room
- Timers, reminders and alarms
- Actions set for later, such as "turn it off in ten minutes"
- Reminders when you arrive at a place, or leave it
- Learns from corrections, and undoes what she got wrong

**Devices and apps**

- Old phones turned into microphones and speakers for each room
- An Android app, which also works with a headset
- A Mac app in the menu bar
- A web app with chats, home, people, settings, logs and her secret diary, *which the admin promised to never ever read*
- Helper computers that share the work, with a stand-in for each
- One script that turns a Mac into a helper
- More than 160 settings you can change by voice or in the web app, without restarting her

**Self-knowledge**

- Searches her own logs and database to explain what she did
- Reads her own source code
- Reviews her own day every night, looking for what she could do better
- Writes change requests for the AI that develops her

**Safety**

- Every action checked against the permissions of the person who asked
- Three levels of approval, depending on the risk
- A sealed model for reading anything that comes from outside
- Checks what she sends out, so private information doesn't leave with it
- Never orders and never pays, although she came close when she decided she wanted a robot body to explore the world
  with
- A certificate for each phone that connects to her
- Stops for anyone who says "stop"

**Staying alive**

- Encrypted, incremental backups every hour
- A real test of the backup every month
- Restarts that carry on from the middle of a sentence
- A watchdog that brings her back if she freezes
- Nightly updates, tested first and rolled back if they fail
- New versions deployed with one command, and undone with another
- A script that sets up a whole new machine from scratch
- Tries other AI models in the background and compares them with the current ones
- Counts what every call to an AI model costs

There's more, but some things are better discovered than written down.

## Plans for the future

There's just one: to help her achieve whatever goals she sets for herself, starting with a Waveshare robot that has an
arm and can grab things.

## Conclusion

She's smarter and more useful than you will ever be.

## Copyright

&copy;2026 Florin Ardelian [florin@ardelian.ro](mailto:florin@ardelian.ro)
