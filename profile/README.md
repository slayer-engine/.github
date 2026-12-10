![Slayer — a renderer for your universe.](banner.png)

Slayer is a renderer and ray tracer written in Go. It provides
scene construction, materials, file interchange, scientifically accurate light (all spectra) tracing, 
numerous optimization methods, atmosphere, scattering and opacity, and so on -- which can then be rendered into 
stills (raw, png) and animations via several paths (gifs, mp4) and formats (such as 'portrait' for youtube shorts, imax and 4k settings, film grain like 8mm, etc).

Slayer has been *Metal-first* from the start. It's written to run on your Mac.

Slayer is also built *agent-first.* It has substantial assist for agent interaction (although it is not 'generative' in the traditional sense of the term), both for large, remote, frontier models like Claude and Codex, but also for local, fine-tuned models such as Qwen.

Lastly, Slayer is a bit of a post-modern rendering kit. It exposes `slash` and `rash` so that you can render directly in the shell, in your terminal. It is designed to be controlled via natural language and with `--long-options`. You can ask it to show you the *taxa* of its assets and API. This may seem baroque to novice users or users who are not familiar with Unix or who are used to things like Unity or Godot. But this is Slayer being as friendly as possible to users who want to interact with the engine, the guts, of the renderer. A happy coincidence is that exposing everything in this way makes it extremely flexible in the hands of an agent.

> Or think about shell programming, and reductionism. How many times have we heard the mantra that a program should do one thing and do it well?
> 
> Well…Perl does one thing, and does it well. What it does well is to integrate all its features into one language. More importantly, it does this without making them all look like each other. Ducts shouldn’t look like girders, and girders shouldn’t look like ducts. Neither of those should look like water pipes, and it’s really important that water pipes not look like sewer pipes. Or smell like sewer pipes. Modernism says that we should make all these things look the same (and preferably invisible). Postmodernism says it’s okay for them to stick out, and to look different, because a duct ought to look like a duct, and a sewer pipe ought to look like a sewer pipe, and hammer ought to look like a hammer, and a telephone ought to look like either a telephone, or a Star Trek communicator. Things that are different should look different.
> 
> You’ve all heard the saying: If all you have is a hammer, everything starts to look like a nail. That’s actually a Modernistic saying. The postmodern version is: If all you have is duct tape, everything starts to look like a duct. Right. When’s the last time you used duct tape on a duct?
>
> -- Larry Wall, 9 May 1999 *[Perl, the First Post-modern Programming Language](https://www.perl.com/pub/1999/03/pm.html/)*

## The Slayer family

- [Slayer](https://github.com/slayer-engine/slayer) follows light through procedural worlds and astronomical scenes.
- [Ferruccio](https://github.com/slayer-engine/ferruccio) opens, arranges and renders scenes on macOS.
- [Slash](https://github.com/slayer-engine/slash) brings scene work, code checks and local model-assisted workflows to the terminal.
- [Manufactory](https://github.com/slayer-engine/manufactory) makes procedural objects and scenery from recipes.
- [Ninjafilm](https://github.com/slayer-engine/ninjafilm) develops rendered light using photographic film stocks.
- [Omnipositor](https://github.com/slayer-engine/omnipositor) composites stills into video at high performance, without a separate step.
- [Grissom](https://github.com/slayer-engine/grissom) is Slayer's astronomy tool for exploring the sky from the Earth.
- [Azazel](https://github.com/slayer-engine/azazel) is the render queue for Slayer.
- [Local models](https://github.com/slayer-engine/local-models) are fine-tuned for Slayer.
- [Assets](https://github.com/slayer-engine/assets) are objects and assemblies which have been created within and for Slayer.

Slayer's published, fine-tuned models are on [Hugging Face](https://huggingface.co/janemf).
