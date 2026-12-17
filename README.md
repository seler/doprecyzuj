# doprecyzuj

*Polish for "make it precise".* A skill for Claude that helps when you know what you want, but not how
to ask for it, or not what an expert in that field would ask first.

Two editions with the same method: **`specify`** for English and **`doprecyzuj`** for Polish.

[Po polsku](#po-polsku)

## What it does

You type or dictate a rough request. Claude then:

1. does it right away if it is small and clear, with no questions;
2. looks at your files and other sources before asking you anything;
3. explains an unfamiliar field in a few lines: what is required, what is your choice, what usually goes wrong;
4. asks at most 5 plain questions, each with a recommended answer and "I don't know, check and show me";
5. shows a sample before it finishes anything you look at, print, publish or change in several places;
6. agrees on a short brief, then continues or gives you a prompt to paste elsewhere.

Claude answers in your language.

## Install

Claude Code:

```
/plugin marketplace add seler/doprecyzuj
/plugin install specify@doprecyzuj
```

For the Polish edition install `doprecyzuj@doprecyzuj` instead.

Claude desktop app and claude.ai:

1. In the sidebar open **Plugins** (or **Customize**, then **Plugins**).
2. Select **Add**, then **Add marketplace**, and enter `seler/doprecyzuj`.
3. Open `specify` (or `doprecyzuj` for Polish) in the list and select **Add**.
4. Start a new conversation.

## Use

```
/specify I want a sign for my studio door, something nice
```

If another command has the same name, use `/specify:specify`. You can also say "specify this" or "help me
specify". Claude can start it on its own when a request is vague. To make that more likely, add this line to
your own Claude instructions:

> At the start of new work, and whenever we misunderstand each other, use the skill `specify`.

## How well it works

A small test, not proof. Claude Opus 5.5 handled 8 invented requests once per method: told to interview
the person first, or with this skill. An AI model played the person. All 4 blind AI judges, from 2
model families, preferred the skill on 6 requests, called 1 a tie and preferred the interview on 1.
Afterwards the instructions were revised, and the new answers to some of the requests were only read,
without another blind comparison. No test with real people yet.

## Po polsku

Skill dla Claude na sytuacje, gdy wiesz, czego chcesz, ale nie wiesz, jak o to poprosić, albo nie znasz
się na temacie. Piszesz lub dyktujesz po swojemu. Claude najpierw sam sprawdza, co się da, zadaje kilka
prostych pytań, pokazuje próbkę i dopiero potem kończy pracę. Małe, jasne sprawy robi od razu, bez pytań.

Wpisz `/doprecyzuj` i swoją prośbę albo po prostu użyj w rozmowie słowa „doprecyzuj”:

```
/doprecyzuj chcę podnieść ceny od stycznia, co muszę zmienić
```

## License

MIT
