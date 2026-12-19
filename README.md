<div align="center">

# Hi, I'm David

*Building personal tools that work well with AI agents to help improve our crazy lives*

</div>

---

## What I'm Working On

I'm currently focused on building a personal agent that people can completely own.

### [GACA](https://github.com/damont/gaca): the good and cheap agent
> A phone app for the AI agent you run yourself.

Your [Hermes](https://github.com/NousResearch/hermes-agent) agent posts alerts, briefings and interactive pages to your phone, and you chat with it from anywhere. One server belongs to one person, running on a machine you control, with the model provider you choose.

<div align="center">
<a href="https://github.com/damont/gaca">
<img src="images/gaca-architecture.png" alt="How GACA fits together: the phone app connects through a Cloudflare tunnel to gaca-api, which talks to Hermes on the same machine; Hermes uses your model provider" width="900" />
</a>
</div>

It's open source: [server and skills](https://github.com/damont/gaca) · [Android app](https://github.com/damont/gaca-android) · [iOS app](https://github.com/damont/gaca-ios)

### Sharing with [GACA Cloud](https://goodandcheapagent.com)

Your agent builds **GACA artifacts**: small pages with their own data, like trackers and planners. They start out private on your own server. When one is worth sharing, link your server to GACA Cloud (optional) and pick how:

| To... | What happens |
|-------|--------------|
| **Work on it together** | Move the page to the cloud and send an invite link. Each person joins as a viewer, editor or maintainer. |
| **Give others a starting point** | Publish it to the gallery as a template. The page and its structure are copied, never your data. |
| **Take it back** | Bring it home to your own server. Anyone you shared it with loses access. |

Linking doesn't give your agent access to the cloud. That is a separate switch, off until you turn it on.


---


## Current Passion Projects

### [YourToolshed](https://yourtoolshed.com)
> Stop buying things you only use once. Borrow from friends, lend what you have.

<div align="center">
<a href="https://yourtoolshed.com">
<img src="images/toolshed.png" alt="YourToolshed" width="600" />
</a>
</div>

<br/>

### [Recall](https://sharedrecall.com)
> The stories your family would lose otherwise. Talk through a memory and Recall interviews you, writes it down, and keeps it.

<div align="center">
<a href="https://sharedrecall.com">
<img src="images/recall.png" alt="Recall" width="600" />
</a>
</div>

<br/>

Instead of staring at a blank text box, you have a conversation — a capture agent asks follow-up questions until the memory is actually worth keeping, then saves it. Behind the scenes other agents tag each memory and build out a family tree from the people and relationships you mention, so the collection organizes itself as it grows.

You can also send someone else a story prompt. They get a link, answer in their own conversation, and the memory comes back to you — which turns out to be the easiest way to get stories out of the people least likely to sit down and write them.

You choose what to share and with whom: a share grant exposes a filtered slice of your memories to another person, and they can ask questions answered only from what you've shared with them.

---

## Raspberry Pi hosted tools

| Project | Description |
|---------|-------------|
| [Calendar App](https://github.com/damont/calendarapp) | Family weekend planning with sports schedules and configurable child groups |
| [Golden Incubator](https://github.com/damont/golden-incubator) | AI-powered collaborative requirements gathering — chat + live doc, split-screen |
| [Daily Paper](https://github.com/damont/dailypaper) | Personal newspaper app with old-timey aesthetic, powered by AI agents |

I'm also developing app templates for spinning up projects quickly with simple auth, agent-friendly integration, solid backend data models, and mediocre UIs - [See my skill for building quick container apps here](https://github.com/damont/buildnew).

One pattern I'm excited about: giving users a token that authorizes their agent directly, then exposing API docs so agents can figure out how to interact with the tools on their own — no MCP needed. 

Each app exposes its API docs directly, so an AI agent like Hermes can read them and interact with the app using just a user token — no MCP server or custom integration required. Because agents already have access to email, websites, and other external services, your custom apps plug right into that same ecosystem.

<div align="center">

```mermaid
flowchart LR
    subgraph Apps["Apps"]
        direction TB
        Calendar["Calendar"]
    end

    subgraph Docs["API Docs"]
        direction TB
        CalAPI["Calendar API"]
    end

    subgraph External["External Sources"]
        direction TB
        Email["Email"]
        Web["Websites"]
    end

    OC(("Hermes"))

    subgraph Foundation["Foundation"]
        direction TB
        Auth["Token Auth"]
        Skills["Skills"]
    end

    Calendar --> CalAPI
    CalAPI <--> OC
    Email --> OC
    Web --> OC
    OC ~~~ Auth
    OC ~~~ Skills
    Auth --> OC
    Skills --> OC
```

</div>

---

## Experience

**Director of Software Engineering** — Sonic Automotive *(9 years)*
> My team focuses on improving and automating operational decision making. I started there as a Python developer and we've worked across numerous stacks and infrastructure — on-prem, Azure, and now AWS.

**Software Engineer** — Schweitzer Engineering Laboratories
> C/C++ development for a couple of years.

**B.S. Computer Engineering** — University of North Carolina at Charlotte

**B.S. Chemistry** — Clemson University (a very long time ago)
