The Story
You've just landed in Rio de Janeiro, Brazil. The afternoon heat hangs over Guanabara Bay, your phone is almost dead, and somewhere across the city - past the arches of Lapa, the crowds of Copacabana, and the slopes below Corcovado - there's a final destination waiting. The clock is ticking.

You won't be navigating alone. In this workshop you'll build an AI player agent that takes on the Lost in the City quest on your behalf. It will:

Pick up missions from a game server and report back the answers.
Phone a transport expert, Agent42, to decide whether to grab a taxi, hop on a bike, or hoof it - based on the weather, traffic, and route.
Consult a city guide knowledge base to dig clues out of Rio de Janeiro's neighborhoods, history, food, and hidden corners.
Remember who the player is between runs, and write a clear log of every model call, tool call, and decision it made.
Whoever's agent solves the most missions, fastest, takes the leaderboard.

What You'll Build
A single Python agent, built with the Microsoft Agent Framework, that combines four capabilities you'll add one step at a time:

MCP (Model Context Protocol) - connect to the game server to start quests, submit answers, and progress through missions.
A2A (Agent-to-Agent) - call Agent42 as a peer agent for weather-aware transport recommendations.
Knowledge retrieval - query an Azure AI Search knowledge base over the Rio de Janeiro city guide to answer the trivia-style missions.
Memory & logging - remember the player ID between runs and capture every prompt, tool call, and response in a session log you can inspect.
By the end you'll have a working agent that plays the game end-to-end, and you'll have seen how the framework, MCP, A2A, and retrieval fit together in a real application instead of a toy demo.