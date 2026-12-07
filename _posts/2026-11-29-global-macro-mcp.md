---
title: "A macro desk in my pocket: building a local MCP server"
description: "How to build a small MCP server that gives Claude public rates data, run it on your own computer, and reach it from your phone."
tags: [claude, mcp, python, rates]
last_modified_at: 2026-12-06
---

On a trading desk, staying on top of markets and research is the easy part: four to six screens, half of them Bloomberg. But my questions about macro tend to show up away from the desk, on the commute or at home. Lately I've been working on bringing that information into a Claude chat, where I can get at it easily and talk it through.

I use Claude on my phone a lot: walking to work, waiting for a coffee, or when a data print drops and I'm nowhere near a screen (top 5 trader sin, I know). For macro and rates questions it kept hitting the same wall. *Where's SOFR against the policy rate? How much has the curve steepened since the last FOMC?* These are simple questions, but the answers live in a dozen places. Bloomberg is a great tool, but not everyone has access to a terminal.

A lot of that data is free from the people who publish it. What's missing is the piece that connects it to Claude, and you can build that yourself in about 40 lines of Python. This post builds one that fetches SOFR, the US overnight secured funding rate, and runs it on your own computer.

## What an MCP server is

MCP stands for Model Context Protocol, the standard way to plug outside data and tools into Claude. A server is a small program that offers Claude a list of *tools*. Each tool is a function with a name, a description and some inputs. When you ask a question, Claude reads the descriptions, decides which tool to call, and uses the result in its answer.

So you write ordinary functions, and the protocol library does the rest.

## Build it: one file, one tool

You need Python 3.10 or newer. Make a folder, create a virtual environment and install two packages:

```sh
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS or Linux
pip install "mcp>=2,<3" httpx
```

Run only the `activate` line for your system. Then save this as `server.py`:

```python
import sys

import httpx
from mcp.server.mcpserver import MCPServer
from mcp.server.transport_security import TransportSecuritySettings
from mcp.types import ToolAnnotations

mcp = MCPServer("rates", instructions="Overnight rates from the New York Fed. Latest published, not live.")

URL = "https://markets.newyorkfed.org/api/rates/secured/sofr/last/{n}.json"


@mcp.tool(annotations=ToolAnnotations(read_only_hint=True))
def get_sofr(days: int = 5) -> str:
    """Latest SOFR fixings in percent, newest first. Use for questions about
    US overnight funding or where SOFR is. `days` is business days, 1 to 20."""
    days = max(1, min(days, 20))
    try:
        r = httpx.get(URL.format(n=days), timeout=15)
        r.raise_for_status()
        rows = r.json()["refRates"]
    except (httpx.HTTPError, KeyError, ValueError) as e:
        return f"The New York Fed did not return SOFR ({type(e).__name__}). Try again shortly."
    lines = [f"{x['effectiveDate']}: {x['percentRate']:.2f}%" for x in rows]
    return "SOFR, by effective date\n" + "\n".join(lines) + "\nSource: New York Fed"


if __name__ == "__main__":
    if "--http" in sys.argv:
        # Local addresses, plus a tunnel hostname if one is given after --http
        hosts = ["127.0.0.1:*", "localhost:*", *sys.argv[2:]]
        mcp.run("streamable-http", port=8000, stateless_http=True,
                transport_security=TransportSecuritySettings(allowed_hosts=hosts))
    else:
        mcp.run()  # stdio: the Claude app starts this script itself
```

The New York Fed's data needs no key or sign-up. Three choices in this file matter more than they look:

- **The docstring is the interface.** It's what Claude reads to decide when to call the tool, so say what it returns, in what units, and which questions it answers.
- **The answer carries its source and date.** A rate without a date is how you end up discussing last week's fixing.
- **Errors are sentences.** If the publisher is down, Claude gets a message it can pass on, not a stack trace.

## Run it on your own computer

**In the Claude desktop app**, open Settings from the Claude menu, then Developer, then Edit Config. Add your server, using full paths:

```json
{
  "mcpServers": {
    "rates": {
      "command": "C:\\path\\to\\folder\\.venv\\Scripts\\python.exe",
      "args": ["C:\\path\\to\\folder\\server.py"]
    }
  }
}
```

On a Mac the command is `/path/to/folder/.venv/bin/python`. Quit Claude completely, reopen it, and ask "Where has SOFR been this week?"

There's nothing to keep running: the app starts the script itself and talks to it over standard input and output. That's also the classic trap. Standard output carries the protocol's messages, so send any debug printing to `sys.stderr`.

**In Claude Code**, you can run it as a small web server instead. Start it in one terminal:

```sh
python server.py --http
```

Then add it from another:

```sh
claude mcp add --transport http rates http://localhost:8000/mcp
```

It only listens on your own machine, so nothing else on your network can reach it.

## Reach it from your phone

Custom connectors on your phone connect from Anthropic's cloud, not from the phone itself, so they can't see `localhost`. The server needs a public HTTPS address, and a tunnel gives you one while it keeps running at home.

1. Open the tunnel. This one is free and needs no account:

   ```sh
   ssh -R 80:127.0.0.1:8000 nokey@localhost.run
   ```

2. It prints an address such as `abc123.lhr.life`. Start the server with that name, because it refuses hostnames it doesn't know:

   ```sh
   python server.py --http abc123.lhr.life
   ```

3. On claude.ai, go to Customize, then Connectors, and add a custom connector with the address `https://abc123.lhr.life/mcp` and no sign-in. It belongs to your account, so it shows up on your phone too.

I tried Cloudflare's quick tunnels first. In November 2026 claude.ai couldn't connect through them, even though other clients could.

Two limits. The free address changes from time to time, and your computer has to stay on. When that gets annoying, the same code can move to a small cloud host.

**Be careful what you put behind a tunnel.** This server has no login, so anyone with the address can call it. That's fine for a public SOFR fixing. It isn't fine for a brokerage account, private files or anything that can place an order. And use your own computer, not your employer's.

## What I learned building a bigger one

My own version has grown to cover yield curves, policy rates and inflation from several publishers. These are the lessons I'd pass on.

**Leave exact arithmetic to code.** Claude is a quick analyst but a sloppy rates quant. Given a futures strip and a SOFR fixing, it compared every futures-implied rate with *today's* SOFR, which mixes forward rates with spot. If a calculation has to be right, make it a tested tool.

**Publishers' websites have quirks.** The US Treasury's site answered in about 0.3 seconds, unless my request's identifying string included a contact web address, in which case it took 17 seconds every time. The ECB moved euro area inflation to a new dataset, and the old codes stopped updating in December 2025. Nothing failed with an error; the series went stale. Check the dates, not only that a number came back.

**One slow source shouldn't freeze the rest.** A single source that stopped answering once made a "what moved" question take over a minute. Set timeouts, and skip a source for a couple of minutes after it fails.

**Keep answers short, and leave the story to Claude.** Nobody wants a 400-row table on a phone. My tools return numbers, units and dates, with no "surged" and no "because of". Claude does the interpreting.

**Don't rebuild what exists.** I wrote my own code for FRED, the St. Louis Fed's database, then found it already runs an official connector. I deleted mine.

## Where to go from here

Add a second tool. The same New York Fed service publishes the effective fed funds rate, and once Claude has both it can answer the first question at the top of this post. Then pick the question you keep looking up by hand and build the tool that answers it.

What would yours be?

<p class="disclaimer">Not investment advice. This is a personal project, not affiliated with or endorsed by my employer, Anthropic, the Federal Reserve or any data provider or company mentioned. Data is the latest published by each source, not a live feed.</p>
