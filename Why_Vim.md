These are some notes I took some months ago on what I think makes vim work for
me, at least at the time. It's a bit cheesy at times, but well meant.

## Why vim

I like using vim essentially for three reasons, technically four:

### Efficiency

This one I find the least important in and of itself, but it is apparently very
important to many people out there.  Hence there is a lot of stuff written
about it and nothing really for me to add. 

The caveat here is that it takes a few months or years of putting in time and
energy into remodelling your workflow until it starts to really pay off.  A
little bit like touch typing but with more time investment that never really
stops.

### Latency

This ties into efficiency but it is different.  Just like your average internet
throughput is different from your latency.  If you want to download a lot of
data you will want a fast connection, but you don't really care if it blips
along the way or how long it takes for messages to go back and forth between
you and the server.  When you do work over the internet (server, cloud, colab),
play in multiplayer or stream something you very much do care that every
package of data arrives at its destination instantly, irrespective of the
actual amount of data per second that you actually transfer.

With vim I approach it in a similar matter.  When I have an idea I want to be
able to put that idea to the keyboard as hassle-free as possible so I can keep
my train of thought.  Anything that cuts down the time between the idea and its
execution means the computer becomes more of a tool.  Kind of like they always
say in the movies *don't think of the sword as an object, think of it as an
extension of yourself*. Cheesy, but somewhat describes what is going on in your
head when you start to get good at using any tool, physical or digital.

### Back to Basics

I arrived at vim as I was trying to cut down on the clutter in my system and
workflows and sort of *get in tough with the machine*. I hated the gap that
existed between my intentions and what was actually going on inside the
machine.  So I tried to fill in that gap with knowledge, as you do.

First I went back to MS-DOS, remembering how my father tried to teach me stuff.
That gets very annoying to work with very fast, but it is one of the most basic
things you can do on a computer.  No graphical interface (at the time I was
using notepad++, but aside from that obviously), no progress bars, syntax
highlighting, nothing.  It either works or it doesn't and you have to figure out
how to get there.

Then I switched to bash, which is a lot friendlier.  But since I was in bash it
made sense to edit files inside my bash terminal.  This is where vim enters.  I
also went back to reading about the basics of git and consequently ditched my
git-GUIs and I generally tried to remove anything that unnecessarily puts
distance between what I see happening and what is going on under the hood.
That doesn't mean no graphical interfaces, I still use chrome, but I keep them
to the minimum necessary.  GUIs are supposed to visualise things, not clutter
your vision, and my back to basics philosophy reminds me to ask myself that
question before adding graphics to my workflow.

### Full Control-ish

This basically results from *Back to Basics*, so it's really reason *3.5*.

Vim is built on its plugins, not its core libraries.  Those plugins are all
script, not compiled code.  It necessitates you being able to see what is going
on, and take your editor apart as far as you are willing to go.  If I have a
problem I can track it down myself, if I want another feature I can implement
it myself.  This philosophy runs deep in vim and affects every aspect.  The most
important difference to an IDE where you can download plugins is that I am able
to and almost required to understand most of what the plugin does before
downloading it.  I look at the documentation, take a look at the code etc.  I
might even just take a subset of the code for myself and adapt it as needed.

The reason I never did this with other IDEs is that it requires me to get into
how that IDE works.  That is more than doable, but I never did it.  With vim I
did, because even basic use of vim means to have a basic understanding of what
is going on under the hood.  That distance between what I see happening and what
is happening is very small in vim so my brain often goes straight to how to
implement a solution when I run into an issue; whereas in other IDEs I first
would have to work my way into the going ons under the hood.  On top of that, in
vim I just open the scripts that make things happen, in other IDEs I dig around
for compiled code, that's not much help.

### Improvements

When starting to work with vim the idea is to rethink how you're used to text
editing and consciously manipulate your workflow.  This should become a habit
not only in vim, but in vim you will naturally do that again and again.  Vim is
built on its customisation, and when you run into something it doesn't do yet
it is up to you to figure out a customisation that allows you to do that.
Whether that is a plugin or your own code, or some kind of combination between
them, you have to work on it.  Since you already worked on it you will probably
remember most of the changes to the way vim works, but it won't be much more
work to adapt yourself to make use of the new functionality.  The result is
that your workflow has improved, hopefully.

The point of vim in all this is that it has a way to enforce good habits, plus
it is conducive to those customisations because of the way it is built.  Not
only is it designed to easily be expanded by plugins, but I would argue it is
even more designed for automation.  Everything you do in vim is a series of key
presses, which you can map straight forwardly into your vimrc.  It is the most
basic customisation of vim, with good reason, and it is the first thing you
learn after `hjkl` motions and `:q`.  That trains on good habits of always
looking for ways to improve your workflow, and always being ready to implement
them too.  Even if they are temporary improvements that you will throw away in
a few days they still saved you some time in those few days and cost almost
none.

### Philosophy

As stated above, vim has a way - actually more than just one - of training on
good habits, but they don't need to be limited to vim itself.  The vim
philosophy is nice to adopt and it feels like practicing it in vim helps me
make the most of it outside of vim.  As esoteric as that sounds (I am not
usually esoteric, I'm a humanist) there is one last benefit I want to list,
which happens to be philosophy related.

Because your own personal vim will be customised in different ways over time it
is a never ending project.  Until vim I used to be obsessed with finishing a
program and never having to tough it again.  I wanted to write code that didn't
have to be improved in the future, but that obviously wouldn't ever get done.
It was frustrating to have to go back to edit the code after working so hard
not to have to do just that.  Even worse, what if it was useless?  Not everyone
has this kind of problem, some have the opposite problem, but my vim
configuration will never be finished.  By design it will always be adapted to
whatever I am doing, so I don't really have to worry about spending time on
perfection.  More than that, the point is to save time in the long run, so if
something takes forever to implement I compare the time it would save to the
time I spent on it.  I can calculate them both roughly and directly compare
benefit vs cost.  This is a good habit that vim is training on me and that has
started to rub off on other things.  It is almost theraputic.
