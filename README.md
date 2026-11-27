# Manga translation pipeline using Agents to verify the work
Most automatic manga translation relies on a cascading pipeline of models. This approach is optimal for speed and compute efficiency, but is often lacking in quality. Specifically typesetting is an incredibly complex part to get right, and most, if not all, automatic translation pipelines fail in this regard.  
A good method of getting higher quality is to keep the editor in the loop by way of a visual editor the user can go through to manually fix typesetting/translations, but this comes at the cost of efficiency per page.  
With LLM's and Agents becoming more potent at visual reasoning, and language reasoning, Agent-based translation pipelines offer an interesting alternative that lie in between the previous two approaches.  
At the cost of efficiency, but still allowing for autonomous work, agents offer a potential pathway of getting high-quality typesetting and translation work done, without requiring large manual labor.  
This repository (will) contain an attempted implementation of a fully-featured manga translation pipeline, that is accessible through agents and their harnesses by way of an MCP server. The penultimate goal of this is to find out to what extent agents can offer assistance and perform qualitative work in translation of manga.


