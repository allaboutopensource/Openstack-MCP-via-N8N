# Openstack-MCP-via-N8N
The n8n workflow receives a chat message, processes it through an AI Agent using AWS Bedrock and memory, then responds back to the user via the Respond to Chat node.


The workflow starts with a Chat Trigger node labeled “When chat message received,” which listens for incoming user messages.

Once a message is received, it passes the data to the AI Agent node for processing.

The AI Agent acts as an orchestrator, using connected resources to generate intelligent responses.

The AI Agent is linked to an AWS Bedrock Chat Model, which provides the underlying LLM for natural language understanding and generation.

A Memory node is connected to the AI Agent, enabling conversational context retention across multiple turns.

The AI Agent also connects to an MCP Client node, which serves as a tool for performing specific tasks or retrieving external data.

After processing, the AI Agent outputs a response containing the generated text.

This output flows into the Respond to Chat node, which sends the AI-generated message back to the user in the chat interface.

The Respond to Chat node can optionally wait for a user reply and store the message in memory for continuity.

The workflow supports multi-turn conversations, combining AI reasoning, memory, and external tools for dynamic, context-aware responses.








<img width="1107" height="579" alt="image" src="https://github.com/user-attachments/assets/18831d45-8994-477d-905c-12157b7a9c35" />
