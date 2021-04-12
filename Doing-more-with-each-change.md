I recently came across
[this](http://vimcasts.org/blog/2014/08/doing-more-with-each-change/) article
and I don't quite agree with it though.  A rant about how seriously we should
take articles like this.

## Save for later

Perhaps I should revisit this idea in 'n' number of years, where 'n' is a
natural number *(or a positive integer, for those who don't know. Yes I', so
smart, I love it)*, but right now this would do more harm than good to me.

First, this is a change to my workflow, so it will take some effort to ingrain.
That should never be an argument by itself, but right now I will have enough
ingraining to think about and I feel that this would be too much all at once.

Second, this is the kind of change that will prompt me to correct it by undoing
*(multiple times, haha)* and reproducing those steps differently, which will at
least double the time I spend on a change since I perform it twice.  That is a
significant increase in time that I am not willing to put up with now; as I
said, I have enough ingraining to do already.

Now the above two points are really only justifications why I should postpone
applying this philosophy, not why it is bad.  Hence I take a note here so I can
forget about it later.  This is compounded that, in 'n' years I will have
learned new, better ways to cut down on the number of steps it takes me to
perform an action, at which point the time sacrifice to implement this
philosophy will be a lot lower and I can finally make it work.

## Do you mean changes or commits?

Now, all of those are either reasons to postpone or excuses not to improve,
that's not the point.  The reason I really don't like the idea of the article
is that I already atomize my changes in a different way: with git.  Wherever
the state of the current file matters and the code has to run I can atomize the
changes I make with one commit and then continue working on the next atomic
change.  At each commit the code should run the way it was intended, whether
that be using Test Driven, Behaviour Driven or good old Development Driven
Design ([stackoverflow
term](https://stackoverflow.com/questions/3144173/what-is-the-opposite-of-tdd#:~:text=In%20TDD%2C%20you%20develop%20to,you're%20paid%20to%20do.),
not to be applied in the real world if avoidable).  If I have to make multiple
changes to get there then git doesn't care.

The way I understand it there are two reasons to do more with each change.  It
minimises the number of steps you need to take to achieve something you want to
accomplish, which will save you time, potentially a lot of time.  This
philosophy runs deep in Vim already, you don't need to tell me again.  In fact,
that is why Vi was developed in the first place, to minimise the number of
letters that need to be transmitted over a connection.  These days the
connection behind the keyboard is a lot faster, but the keyboard still exists
and is usually the bottleneck of our thoughts, so the idea of minimising the
number of key presses needed to perform any particular action will still save
us time.

But there is a limit to how much time this will save.  I detailed above why it
would cost me a lot of time right now to try and implement this philosophy
quite as much as advertised. I also detailed why, in the grand scheme of
things, it might save me time to implement it later in my life.  Even so, here
I am talking about saving time, or more accurately keystrokes, not undo steps.
The two are not always mutually interchangeable (example pending).

The premise of the article seems to be that, using vim's philosophy of
figuring out the minimum number of keystrokes to achieve an action we also
save on undo steps.  That is a pleasant side effect, not gonna lie.  It also
only really matters when you use your undo tree, so one day I will be happy
about that, but not right now.  This would allow you, of course, to use the vim
undo tree as your version control.  In any other text editor that would be
unthinkable, but vim can do it all, if you really want it to.  I really really
don't.

### Don't take it too seriously

Well, that was an interesting rant.  I still don't want to take the article too
seriously, but it is dawning on me that that may be exactly the idea.  I am
already working on ingraining ideas like the minimal number of keystrokes into
my brain, but I am not perfect at it.  I stand at the beginning, so there are
lots of tricks I need to learn to really make the philosophy of minimum
keystrokes work for me, but I already reap the benefits of it.  I have
already boosted my confidence and saved time by keeping that idea in mind, even
though I don't implement it flawlessly.  The same can apply to any philosophy,
it is a heuristic that can help improve, not a methodology that needs to be
implemented right away.

The idea that one git commit shouldn't *(necessarily)* map directly to one vim
change still applies though.  Depending on what you consider a commit.  I
usually use squash and merge when I am done with a piece of work, so I don't
care how atomic my commits get.  I actually am working on making them smaller
and more atomic for that very reason.  That is, of course, when I use branches
at all.  In my dotfiles and a lot of smaller projects I don't bother splitting
them, or I have another reason to branch in order to separate things more
clearly.

This is less clean, but if I needed things to be clean I would also have
automated tests etc.  All in good time, probably, but not right now.
