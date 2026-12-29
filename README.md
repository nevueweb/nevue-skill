# Nevue skill for AI agents

Teaches your coding agent to add [Nevue](https://nevue.io) to your website, count sign-ups and sales, and answer questions such as "Which post sold last week?"

Nevue is web analytics that shows which post, ad, search or AI assistant brings people to your site, and which of them bring sales. One script of about 4 KB, compressed. No cookies.

## Install

```
npx skills add nevueweb/nevue-skill
```

It works with Claude Code, Codex, Cursor and the other agents that the [skills](https://skills.sh) command knows. To do it by hand, copy the folder `skills/nevue-analytics` into the skills folder of your agent. For Claude Code that is `.claude/skills/` in your project.

In Claude Code you can also install it as a plugin. That brings the skill and the connection to your numbers in one step:

```
/plugin marketplace add nevueweb/nevue-skill
/plugin install nevue@nevue
```

Then type `/mcp`, choose **nevue** and sign in.

## Then ask

- "Add Nevue to this site."
- "Count sign-ups and purchases with Nevue."
- "Nevue shows no visits. Find out why."
- "Connect Nevue to this assistant."
- "Which post sold last week?"

## What you need

- A site ID. Type your address on [nevue.io](https://nevue.io). You get the code without an account, and your dashboard opens when you create one.
- For questions about your numbers: the Business plan or the free trial. The trial has every feature for 30 days and asks for no card.

## What the skill does and does not do

It is text for your agent: no program, no key, and it sends nothing anywhere. Your agent changes your site only when you ask it to. The connection to your numbers can only read.

The skill follows the public documentation at [nevue.io/docs](https://nevue.io/docs). If the two differ, the documentation is right. Questions: support@nevue.io

The text of this skill is under the [MIT license](LICENSE). Nevue itself is a paid service, and its code is not public.
