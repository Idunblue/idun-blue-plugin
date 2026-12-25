# Idun Blue

Idun Blue is a platform for creators who sell courses, coaching and memberships.
This plugin lets Claude work in your Idun Blue workspace: read your numbers and
prepare courses, website pages, offers and emails as private drafts.

## What you can ask for

- "Which of my courses are still drafts?"
- "Show my offers and their prices."
- "Create an empty course draft called Autumn workshop."
- "Write a draft newsletter to the people who bought my workshop."
- "Draft a sales page for my retreat."

## What the plugin contains

- **One skill**, `idun-blue`: short, readable guidance on choosing a workspace,
  saving drafts and asking before a page is published.
- **One remote MCP server**, `https://api.idun.blue/mcp/claude`, run by Idunblue AB.

The plugin contains no hooks, scripts or packages, and runs nothing on your computer.

## What the tools can do

| Area | Read | Save as a draft |
| - | - | - |
| Reports | Sales, activity, email results, launch readiness | |
| Members | Search, one member's details | |
| Courses | Courses, modules, lessons | New course, module or lesson; edit a draft |
| Offers | Offers and prices | New offer; edit a draft |
| Email | Broadcasts and their audience | New broadcast; edit a draft |
| Website | Pages, sections, templates | New page; edit a text on a page |

One tool can make something public: it requests publication of a page at an
address on your live website. Nothing is published until you approve the request
in Idun Blue Studio.

The tools cannot send email, take payments, make refunds or delete records.

## Connect

You need an Idun Blue account that is an owner or admin of a workspace.

1. Install the plugin and connect Idun Blue.
2. Sign in to Idun Blue in the browser window that opens. Never type your
   password in the chat.
3. Choose what Claude may do: read only (*Bara läsa*) or read and change
   (*Läsa och ändra*). You can change this or disconnect in Studio under Settings.

In Claude Code, run `/mcp` to start the sign-in.

## Data

Claude sends the tool name and its input to Idun Blue, for example a course title
or the text of a draft. The server answers with content from the workspace you
signed in to. That can include names and email addresses of your members when you
ask about them. Your Claude conversation, memory and files are not read.

- [Privacy policy](https://idunblue.com/en/legal/privacy/)
- [Terms](https://idunblue.com/en/legal/terms/)

## Help

- [Set up Claude with Idun Blue](https://idunblue.com/en/help/local-ai-idun-blue/)
- [Support](https://idunblue.com/en/support/)

If sign-in fails, disconnect Idun Blue in Claude and connect it again. If a
workspace is missing, check that your account is an owner or admin there.
