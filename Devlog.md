# Devlog of HistoriasInteractivas / The idea - #0

HistoriasInteractivas was born from a class project that required creating a functional software application, documented in a GitHub repository. The goal was to build something original, an idea that hadn't been done to death, so I initially thought about making a Discord bot that uses AI to generate stories.

But that felt a bit too generic and dull for me.

So, I turned to AI itself for help in refining the concept. That’s when the idea for HistoriasInteractivas truly came together: a fusion of human creativity and AI storytelling. What started as a basic idea evolved into an interactive platform where users and AI co-write stories in real time on Discord.

# Devlog of HistoriasInteractivas / Initial Development - #1

At first glance, the most challenging part might seem to be writing the code and making everything work, but to my surprise, that wasn’t the case. The coding process was quite smooth, as I had a clear vision from the start and was able to structure my ideas into well-defined functions, each with a specific purpose.

However, due to my lack of experience with data privacy and security, integrating API keys securely through `.env` files proved to be more difficult. On top of that, applying AI effectively within the bot required a bit of research and experimentation.

Despite these challenges, the early development phase was an exciting learning experience and laid a solid foundation for the rest of the project, besides all the motivation that generates.

# Devlog of HistoriasInteractivas / Testing time - #2

While testing the functionality of HistoriasInteractivas, I encountered several problems:

- Discord's character limit: I wasn't aware that Discord messages had a maximum character count. This caused all the bot's responses to be cut off, significantly affecting the storytelling experience. It was a major setback that almost made me switch platforms or even abandon the project altogether. However, such a change would have required a lot more time and effort, which I couldn’t afford. My solution was to instruct the AI to keep its responses within a character limit, which worked well and allowed me to continue developing the project.
- Code and AI issues: At first, I was working with a different AI model from OpenRouter, which suddenly stopped working in Discord for no apparent reason. This created a big problem, as I had to change the API key and adapt my code. Switching to another model meant that some functions stopped working as expected, and I spent quite a bit of time debugging and rewriting parts of the implementation.

After several hours of work, I was finally able to see the light at the end of the tunnel, just because every function in the code was doing exactly what it was supposed to! This marked the end of the coding and testing phase.