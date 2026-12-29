![slayer: a film studio made of words.](https://raw.githubusercontent.com/slayer-engine/.github/main/profile/banner.png)

Say what's in the scene. [Slayer](https://github.com/slayer-engine/slayer) builds it, lights it and shoots it.

Ask for a wolf and you get bones, muscle, a coat and a walk, and from then on "wolf" is a word you can use. Put him in a meadow. Put him outside a burning gate at night. The city from one film is where the next one starts.

None of this comes out of an image model. You, or an agent you're talking to, write down what's there, in a file you can read and change. Slayer works out the light, ray by ray, and the same file gives you the same picture every time.

## Films

<table>
<tr>
<td colspan="2" valign="top"><a href="https://youtu.be/fEnq13SDtCU"><img src="https://raw.githubusercontent.com/slayer-engine/.github/main/profile/front/architeuthis.jpg" alt="A dolphin leaps ahead of a racing yacht, with the sun going down behind them."></a><br>▶ <b><a href="https://youtu.be/fEnq13SDtCU">Architeuthis</a></b><br>Two dogs, a captain and a very large submarine, on their way home. Modeled, designed and rendered in Slayer, all of it.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://youtu.be/Vep1mq3oPcw"><img src="https://raw.githubusercontent.com/slayer-engine/.github/main/profile/front/moon-lake.jpg" alt="Green lasers cross above a dark lake at night, between columns of fire, with black fir trees on either side."></a><br>▶ <b><a href="https://youtu.be/Vep1mq3oPcw">Moon Lake</a></b><br>The first one with a proper set. The moon is a lamp, the lasers play along with the music, and it's where our rigging began. <a href="https://youtu.be/SC68rnj8thQ">See how it's played</a>, with every lamp, beat and cue beside the film.</td>
<td width="50%" valign="top"><a href="https://youtu.be/YtIAWfbQoYk"><img src="https://img.youtube.com/vi/YtIAWfbQoYk/maxresdefault.jpg" alt="A black hole in a whirl of gold and violet light, with a white jet from each pole."></a><br>▶ <b><a href="https://youtu.be/YtIAWfbQoYk">Episode 1: The Story of Miami</a></b><br>How an effects library turned into a ray tracer.</td>
</tr>
</table>

## Stills

<table>
<tr>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/slayer-engine/.github/main/profile/front/ornithopter.jpg" alt="An ornithopter in the shape of a beetle, its wing cases up and its wings of stained glass spread, against a sunset."><br>An ornithopter, after a beetle. The wings are stained glass.</td>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/slayer-engine/.github/main/profile/front/submarine.jpg" alt="A long, rusted submarine of trusses and tanks under green water, two beams of light reaching down to the stones."><br>The submarine, looking for something she dropped.</td>
</tr>
<tr>
<td valign="top"><img src="https://raw.githubusercontent.com/slayer-engine/.github/main/profile/front/warg.jpg" alt="The head and shoulders of a huge shaggy wolf with a torn ear and a scar over his eye, snarling."><br>A warg, before breakfast.</td>
<td valign="top"><img src="https://raw.githubusercontent.com/slayer-engine/.github/main/profile/front/toadstools.jpg" alt="Red and white fly agarics standing in deep green moss."><br>Fly agarics. The moss is all there too, stalk by stalk.</td>
</tr>
<tr>
<td valign="top"><img src="https://raw.githubusercontent.com/slayer-engine/.github/main/profile/front/lift.jpg" alt="Two dogs with purple collars standing side by side in a panelled lift, looking out."><br>Going up.</td>
<td valign="top"><img src="https://raw.githubusercontent.com/slayer-engine/.github/main/profile/front/command-deck.jpg" alt="A round window of brass ribs behind a captain's chair, seen past a thick pressure door."><br>The command deck, with nobody on watch.</td>
</tr>
<tr>
<td valign="top"><img src="https://raw.githubusercontent.com/slayer-engine/.github/main/profile/front/city-of-signs.jpg" alt="A city at night, towers with lit windows and signs for sake and cold beer."><br>Ten thousand people live here.</td>
<td valign="top"><img src="https://raw.githubusercontent.com/slayer-engine/.github/main/profile/front/city-of-fire.jpg" alt="A walled black city round a great tower, with rivers of lava running past it."><br>And here. The same planner laid out both. This one has a much worse landlord.</td>
</tr>
</table>

## How it's built

Slayer has been *Metal-first* from the start. It's written to run on your Mac.

It's also built *agent-first*, for large, remote, frontier models like Claude and Codex, and for local, fine-tuned models such as Qwen. You can ask it to show you the *taxa* of its assets and API, and what it answers is what you can put in a scene. [The agents' guide](https://github.com/slayer-engine/slayer/blob/main/AGENTS.md) is where to point yours.

The quickest way in is [Takin](https://github.com/slayer-engine/takin). Give your agent an empty folder and point it there. It fetches every part of Slayer, builds them all from scratch and draws a first picture, and nobody has to mind it.

## The Slayer family

- [Slayer](https://github.com/slayer-engine/slayer) is the studio. It builds the scene, follows the light and makes the picture.
- [Scrith](https://github.com/slayer-engine/scrith) is the fundament. Shape, material, physics and light, for all the rest to stand on.
- [Takin](https://github.com/slayer-engine/takin) builds all of it from nothing, in a folder on your machine, while you do something else.
- [Manufactory](https://github.com/slayer-engine/manufactory) makes the things in a scene, from trees to towns.
- [Assets](https://github.com/slayer-engine/assets) is the prop store: scenes, models and rigs that are ready to use.
- [Ninjafilm](https://github.com/slayer-engine/ninjafilm) is the film stock and the darkroom.
- [Omnipositor](https://github.com/slayer-engine/omnipositor) puts the stills together into a film, without a separate step.
- [Ton Lōc](https://github.com/slayer-engine/tonloc) is the podcast engine: narration, cards, captions and conformed cuts, without a bespoke pipeline for each episode.
- [Grissom](https://github.com/slayer-engine/grissom) is Slayer's astronomy tool, for exploring the sky from the Earth.
- [Slash](https://github.com/slayer-engine/slash) is all of it, from a terminal.
- [Azazel](https://github.com/slayer-engine/azazel) is the queue, for when everybody wants to draw at once.
- [Local models](https://github.com/slayer-engine/local-models) are small ones, taught to use Slayer on your own machine. The published ones are on [Hugging Face](https://huggingface.co/janemf).

![say it. shoot it. keep it.](https://raw.githubusercontent.com/slayer-engine/.github/main/profile/closing.png)
