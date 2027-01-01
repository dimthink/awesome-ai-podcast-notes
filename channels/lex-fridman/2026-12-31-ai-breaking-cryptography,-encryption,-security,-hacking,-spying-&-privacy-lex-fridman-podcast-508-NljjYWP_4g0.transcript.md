---
title: "AI Breaking Cryptography, Encryption, Security, Hacking, Spying & Privacy | Lex Fridman Podcast #508 - 原始文稿"
channel: "Lex Fridman"
published: "2026-12-31"
source_url: "https://www.youtube.com/watch?v=NljjYWP_4g0"
video_id: "NljjYWP_4g0"
variant: "transcript"
---

# AI Breaking Cryptography, Encryption, Security, Hacking, Spying & Privacy | Lex Fridman Podcast #508 - 原始文稿

- **Channel:** Lex Fridman
- **Published:** 2026-12-31
- **Source:** https://www.youtube.com/watch?v=NljjYWP_4g0
- **Main:** [AI Breaking Cryptography, Encryption, Security, Hacking, Spying & Privacy | Lex Fridman Podcast #508](2026-12-31-ai-breaking-cryptography,-encryption,-security,-hacking,-spying-&-privacy-lex-fridman-podcast-508-NljjYWP_4g0.md)

- The following is a conversation
with Bruce Schneier, a legendary cryptographer and security
expert, and author of many books, including A Hacker's Mind and
his classic book, Applied Cryptography. For more than 30 years, he
has been studying how systems get broken and how to
make them more secure. This is the Lex Fridman Podcast. To support
it, please check out our sponsors in the description, where you can also
find links to contact me, ask questions, give feedback, and so on. And
of course, one more thing, Happy New Year. It is going to be a wild ride of a year. The good news is we're in this
together. I love you all. And now, dear friends,
here's Bruce Schneier. Bruce, you've worked in
cryptography and security for more than 30 years. So let me
ask you how you feel about everything that's going on. So if we
just rewind the clock by about a year, AI has made incredible progress in the
space of software engineering, programming. Recently, some of the hardest problems
in the history of mathematics have been solved, and now we're seeing a
lot of progress being made in the field of cryptography
and security in general. So how does this all feel? Are you excited?
Are you scared? What percent excited? What percent scared? - It's overwhelming, just
the sheer magnitude of the changes and how fast they're
coming, just trying to get a purchase on what this new
reality looks like. I generally write to make sense of the world.
I write essays, I write books, and it's hard. It's hard to
write something because it changes while you're writing,
just after you've written. - Yeah. Do you find that your intuition
that you've sharpened over decades now about the nature of
security, from cryptography to the bigger picture of security, to the bigger
picture of technology and society, to the bigger picture of human civilization,
but now with AI, everything is moving so much faster that I
find some of the world experts in whether we're talking about
mathematics or computer science or cryptography, their intuition is a bit
broken because it's like you can't quite apply it properly because
everything's moving so quickly. - You know, I tend to have intuitions about how things interplay with each other, and I
think a lot-- But security really is that attacker, defender, the
dynamics between the two. So that's still pretty
stable. I'm able to make, I don't know if sense of is
the right word, I'm able to understand what's happening, but
it's the second order effects that I think are much harder to predict. And our intuitions tend to fail
us there, but I'm used to that. - Wait. So the dynamics of attacker and defender,
it feels like it's fundamentally different now in terms of speed and
scale. Like if you look at the number of patches, even just from
Microsoft, just look at the, the set of vulnerabilities
that have been released. - I think of it in four
different dimensions: speed, scale, scope, and sophistication. And yes, AI can change one and
sometimes all of those things, and that will
change the balance between attacker and defender. That
changing balance isn't new. We can see that in warfare over the
centuries. We see it in computer security. It's-- It is gonna change again.
Where it'll stabilize, we don't know. What always interests me is when
changes in degree become changes in kind. Now, hackers have always
been able to reverse engineer exploits from patches. It used to
take a long time, you know, weeks, months. Now it's minutes, possibly faster. And yes, that changes
the dynamics of patching. What's interesting to me is does patching work anymore, right? The
way we used to do software is we'd basically do a
mediocre job writing it- ... throw it out there. People
would find problems. We would fix them. We would update the
systems, right, and restore security. And that only worked
in that slower cadence. If you have a faster cadence, patching fails as security paradigm
'cause as you said, there just isn't the time anymore. So now
we have to go back up the stack and spend a better time writing
the software. And here's where AI both takes away and gives. AI's really good at finding vulnerabilities
in the development process. So we can imagine a future
where, sure, the AI is finding vulnerabilities quickly, and
there's no time to patch, but now we're releasing software with far
fewer, you know, possibly none to some hand-wavy definition of that,
vulnerabilities in the first place. So that particular
dynamic, right? That's one minor aspect, but important,
of computer security, patching and updating and
vulnerability finding is changed by AI, and we don't know the new equilibrium. - I don't know if it's possible to even
with AI develop software without vulnerabilities. It feels like
the real world is sufficiently complex. There's, as you know, just innumerable edge cases that are
only discovered once you ship the thing, even unless it's somehow provably
correct as the piece of software. So it seems like another paradigm which
you've kinda spoken to is kinda like the biological organisms. You
just ship the thing, and in real time, without human in
the loop, self-heal, self-modify as it discovers the
vulnerabilities in real time, in seconds. That's another paradigm, potentially,
of what software becomes. Maybe it needs to be, like, super
ultra dynamic instead. - And that's a possibility. So you
think about vulnerabilities- It's not all of them, but we
can imagine that an AI of a given complexity will find some
class of vulnerabilities, right? So the question really is, who gets
to find them first? Does the attacker find them first, or does the defender find
them first? So in this notion of the AI testing software before it's released, the software creator will be
using the AI to find all the vulnerabilities that the attacker would
be able to find using the same AI. And we can imagine patching those. I think
of that as being part of the development process. We could also
imagine a world where the best models, I mean, what's happening
today, Anthropic, OpenAI restrict the best models to the
companies, and everyone else, the attackers, get a
less good model. So in that world, the defender has an advantage
'cause they're using a model that's more sophisticated, presumably
finds more vulnerabilities than the attackers do. This notion of what I think
of as a self-healing network I think is super fascinating. So I read an essay by Jacob Sansbury, the CEO of
Spawn, a gaming company, and what he's writing about, he's one
of the biggest Claude users on the planet. He has a massive
compute budget. He's having the AI make real-time changes to his game live while millions
of people are using it, which is just, would be
freaking crazy six months ago. And, you know, gaming is kind of a
vanguard here 'cause it both matters and it doesn't matter. There are things you can
do in a gaming software you couldn't do for banking or airlines. But he's showing
us a world where the AI can do that, where you can have a self-healing network,
where there's some kind of homeostasis. I also think about a world
where software becomes cheap, where it's easy to make,
where if I'm running an AI agent and it needs a spreadsheet, doesn't
go download it from Microsoft. It writes a spreadsheet. And if it needs it 10
minutes later, it just writes another one. In that world where software is ephemeral, do vulnerabilities matter? There's
a piece of software that only I use for the space of a few minutes. I don't think anybody cares how many vulnerabilities
are in it because it's never gonna be attacked. There's no time. - So it's more akin to biological
systems in that case because we're all humans, but just the
entire ecosystem of living organisms on Earth, they're all
like individual amalgamations of a bunch of code. But it's
all different, and it adjusts in real time, and
it self-heals, and there's redundancy, but it's all like a giant mess,
and the mess is actually a feature, not a bug. - I think the biological metaphors
will matter more here. Now, I mean, years ago, we would
write about the problems of, of software monopoly, right? The fact
that a single operating system was used by everybody, and a vulnerability in that
operating system affected everybody. But we're postulating in
this world of ephemeral software and a self-healing network, like
true biological diversity in software, where each instance of
the operating system is unique, where you're right,
that a vulnerability in one doesn't necessarily affect
another. Now, we can imagine still these
viruses. We call them class breaks, right? It breaks the
entire class of systems. But still, there's gonna be this
genetic diversity in software. - So maybe you can educate
me here in different channels of security that we're talking
about. So we've kinda been talking about vulnerabilities, sort
of bugs in software. That's one. There's another avenue that
you talk a lot about, which is vulnerabilities and bugs in
humans, like social engineering, The flaws and the peculiarities of us
humans in our mind and how we could be manipulated outside of the
software code. And then there's cryptography, which is kinda
more formal mathematical components of software that you can, like, solidly prove something about and rely
on for very sensitive, important stuff. That feels like three buckets. Are
they... Is there some overlapping, or am I bucketing things incorrectly here? - No, there's always overlap, right? In
security, everything affects everything else because attackers often
don't take one direct route. I would add vulnerabilities in
societal systems, right? So the bigger things that are
happening in the world. - Collections of humans. - Collections of humans, but also
collections of humans and systems through which they operate. - Oh, like legal systems. - Like legal systems, right? Not just 10 people standing around, but
an organization with organizational structure or a tax code. Um, now, in
security, we're always looking at context because in the end,
security is about people, right? It's someone who wants
to do something they shouldn't do, they're not allowed to do, which means there's
some other people who are deciding a set of rules, what they should and
shouldn't do. And we have a lot of different techniques for
ensuring people don't do what they might want to do. Some
of them are social, right? social embarrassment if someone
behaves inappropriately. Legal systems, someone breaks a rule that society somehow imposes. And
then technical systems, right? Door locks, burglar alarms, software login pages, cryptography. I mean,
these are all mechanisms to keep people from, like, misbehaving
in some hand-wavy way. And they all work, and AI is
affecting all of them because AI is affecting everything. - And people have been freaking out
on the cryptography side of things - And we know this through
decades of systems. Cryptography is really hard to get
right. A lot of people get it wrong. But as bad as the cryptography might be
in some system, there's a software bug that's worse. And the NSA even
says this these days, right? They, they will say that they exploit
software, and you mentioned people, they exploit people because often
exploiting people leaves less trace. So a bunch of years ago Rob
Joyce, he's since retired, but he was the NSA's chief hacker
at the time. He's giving a talk at a USENIX conference,
right? Basically says, "You know, there's lots of software
bugs, lots of vulnerabilities. We tend to do credential stealing." Now, it's the NSA, wheels within wheels.
Is he saying that 'cause it's true? Because he wants us to believe that? But I think it's largely true
when you look at cyber criminals. It's much easier and more fruitful
to steal someone's credential than it is to exploit a software bug. - Can you explain credential stealing? - So someone steals your login, your
password, right? And they're able to impersonate you and get into a network. - But they don't do it by breaking
cryptography. They don't do it by taking advantage of a software vulnerability.
They do it through social engineering, you mean, like phishing? - Yeah, they more likely do it through phishing,
and we'll see that even the government attacks, even when we see, you know, North
Korea engaging in cyber attacks to steal money. Largely it starts
with someone's stolen credential. Now, there are software vulnerabilities
that become part of that, right? I might want to install a malicious
piece of software on your phone, on your laptop, so I can eavesdrop on you
entering a credential. That's how I steal it. Or I might fool you into
going to a fake website, typing in your data. I mean,
this is kind of the sea of cyber crime that we all live in every
day. But it really is the mundane things that are the vulnerabilities
right now. Now, AI might change that, right? Because remember,
speed, scale, scope, sophistication. The immense scale of what
AI can do will allow them to do these kinds of exploitations
in ways we've never seen before. - You know, it is true that there's a huge
number of things in society that we rely on cryptography for, banking,
messaging, a lot of the stuff we do online, basically
things that protect our privacy. - Not just your privacy, right?
It's your data, right? Banking is less about privacy and more
about where's my money. It's protecting the
integrity of your system, right, to make sure there aren't unauthorized
changes, protecting availability, so if something stays up, it doesn't
go down. Often cryptography is a part. So we might think about cryptography in
terms of privacy, in terms of secret codes, but really it is a
fundamental building block for all of internet security, and
you sort of, we know now that everything is a computer. And
when I started doing this in the in the 1980s, cryptography was really
about messages. We had a very much radio view of the world.
There's a sender, there's a receiver, there's an eavesdropper,
and cryptography protects that communications channel. But today's
much more sophisticated. Cryptography underpins pretty much everything we do. It's a minor technology. It's hidden,
but it's critically important, and without it, lots of things
fall apart. I mean, you logging into a website falls apart. - So how screwed are we, Bruce?
This changes on a day-by-day basis, but in the space of cryptography,
there's been a lot of up and down in terms of people
having all kinds of feelings. Some people are living
in denial one day and then freaking out that
everything, the world of cryptography RSA is going to be broken,
elliptic curves are going to be broken, everything is going to be broken.
You know, I can throw a million quotes at you. So in December 5th
Anthropic and OpenAI said in a joint statement, "In recent months,"
quote, "while testing unreleased models, researchers at Anthropic and
OpenAI separately found weaknesses in some of the cryptography
that protects the internet. The weaknesses are in the
underlying mathematics." So if there's weaknesses in the underlying
mathematics, given the progress that's been made in the space of mathematics, at least
me, it makes me sweat. How do you feel? - I feel okay. I mean, I'm
excited a little bit. - Yeah. Okay. - Cryptog- - Lay it out. - Okay. And there's a lot here. I mean, cryptography, we cryptographers
are used to things being broken all the time. This is
inherently an adversarial science, unlike paleontology
or anything else where there are theories, and we
discuss and we debate theories, and theories get disproved, and there are
new theories. Cryptography is all about attacker and defender. Individuals
propose things, and then the community attacks it, and then if it survives, we use it. I mean, when I said
earlier there's very little proof in cryptography, that's what's going on. We don't get to say, "I can
prove this is secure." What we say is, "I can't break it,
and all those other smart people over there can't break it
either." And because we have some confidence that all those
smart people are pretty smart, we think that it is secure. But always- In cryptography, there are
super intelligent aliens, and those are the intelligence services,
right? So the NSA in the United States, counterparts in other parts
of the world, have their own secret cryptography, and we're always unsure or suspicious that the NSA can break
things that we can't, right? That they know tricks that we don't. - Can we explain that, just to take
that tangent? The NSA and maybe other intelligence agencies, they
want to break encryption and not tell anybody so they can do spying
more effectively. I guess that's their- - That's the cra- and the
NSA has two missions. One is to spy on everybody, and the
other is to protect American military communications, networks, computers so
that nobody can spy on them. So they do both making and breaking. - How can that possibly go wrong? - Hey, that is what we've
been saying for decades. So in this adversarial science, one,
we assume things will get broken, and we learn from all those
breaks. So the exciting part of all of these AI announcements
is we're learning a lot of new cryptography. Like, we are
learning how to build better systems. Every single break teaches
us how to do it better next time. - Okay, but that's from a
scientific perspective. You're talking about that the
process of cryptography, developing algorithms and discovering
vulnerabilities is a scientific process that's beautiful. There's
a lot of fascinating structural mysteries
within numbers themselves, that we should discover to make
stronger algorithms and so on. That said, we-- the negative,
the scary part for people, and I'm sure for you as well, but for
the community and for all humans, is that there's already systems that
are running that are relying on the kind of assumption that this, these cryptography algorithms work
and they're very hard. There's a lot of assumptions underlying cryptography,
like factoring is very hard, or it's kind of assumed P is not equal NP. Now, if you have a lot of
breakthroughs in mathematics that are completely shocking, for example, Riemann hypothesis, what if there's
breakthroughs in mathematics that discover some kind of very
strong and generalizable structure within prime numbers
that allows you to do some funky mathematical stuff that breaks some of the algorithms that rely
on prime numbers not having a pattern or factoring
being extremely difficult? - So that would be bad. But- - But- - But, okay - ... what are the odds of that happening? - But what are the odds of that happening?
But so let me sort of step back, right? So I was talking about the
mathematics, right? The beauty of making and
breaking, designing and analyzing. But you're right. Eventually,
things are fielded into real world systems where they matter. So
cryptographers are an incredibly conservative bunch. When we say this is secure
and good enough to use in the real world, there's an
enormous security margin that we built into these systems,
and it's things like, well, to break this will require, you know, a computer running for four
times the age of the universe, or a computer that is as many atoms as in the universe, and these are not made-up
numbers. These are actual security margins that we build in because
for exactly that reason, that we expect that we
don't know everything. We expect our assumptions will fall.
We expect attacks to get better, and what we want is when
the attack gets better, oh, this will now take one-tenth
the age of the universe to break, which is an enormous advance in the science,
but no one's reading anybody's email. So often our systems are built
with a lot of redundancy, a lot of security margin so that we
can take what was the normal pace of human cryptanalytic advancements.
And over my career, I have seen multiple times we've replaced
algorithms because attacks are getting better. We replaced our encryption
functions. When I was starting, it was DES and then became IDEA and AES. We've
replaced our hash functions from MD4 to MD5, to SHA, SHA-1, SHA-556. Our public key algorithms, we've increased
the key size, right? We mentioned RSA and factoring, so the modulus size
has gotten bigger, 512, 768, 124, 248. Elliptic curves,
they've gotten bigger. And the hope is, right,
that we can outrun the attacks, and there's a lot of reason
to believe why we can. I love to talk about the inherent difference between attacker
and defender, which matters a lot here. But what we're talking about
here is the possibility of fundamental changes, the nature of
how we think of this mathematics. So, you know, the recent
Anthropic OpenAI announcement was against elliptic curves of a
particular size, and it's a size that nobody recommends using anymore
from a couple of years ago, well before AI had this capability. - You're talking about P-256? - Right, P-256. - But a lot of systems rely on P-256. - You know, I'd love to talk
about the difficulty of companies and organizations upgrading
their cryptography. That's really important. Back in the '90s, 2000s when Microsoft had to update from
MD5 to SHA, it took them a decade to do it, to get it out of
every place in their software. That's totally unacceptable in this world of
fast-moving cryptanalytic advances. - Right. So we should be very
clear, like what we say, P-256, you know, that's not recommended. That kinda implies like nobody's
using it a little bit, like loosening the minds of people, but it actually
a huge amount of systems use it. - It is, it is unfortunate and surprising. - And you as a student of human
nature and humanity and society and software, over all these years,
you know how slow it updates will be, especially, which is crazy,
on the systems that humanity relies on most, banking, any of the
infrastructure stuff. They just move, they move slow. - Yeah. And- - And this is the fundamental challenge.
This is, I think, why people are scared. - And this is bigger than cryptography, right?
If there's a software vuln... And we've seen some of this in the past few
years, where a vulnerability is found in one of the systems
we use on the internet, it's very common, and even
worse, it's a vulnerability that has to be patched
in unison, that it can't be I patch my system and I don't care
about you, that if we all have to patch it or it's not gonna work, and the patch
can't be backwards compatible. So we need this agility, right? In
this world of fast-moving AI hackers, cryptanalysts,
you know, mathematicians, we're gonna need to be more
agile in our security. - Yeah, and you're big on agility. I just
have-- And I have to linger on this 'cause you're full of optimism
today, and I appreciate that. - We can get to the pessimism. - But, you know, I do think
many of our institutions that we rely on, banking and so on lack the agility required to
deal with the kind of stuff that seems to be coming, which requires... I believe there will be significant
mathematical breakthroughs which challenge cryptography, and it's can only be dealt with by updating
software extremely quickly across all these systems, as you're
saying, not on the scale I saw like South Korea, something like
five years. There's just, just this language and
timescale that is from a generation and a time that's
before this agentic AI era, which is fundamentally different time to
be alive as for software engineers. - I think that's right. So
let's talk about a possible breakthrough and what that might
mean. So you mentioned RSA, and that gets us security from
the difficulty of factoring, of breaking a large number into its primes. And so taking two big numbers
and multiplying them is easy. Reversing that is very, very
hard. And that asymmetry is what we use to build
a cryptographic system. - And nobody knows if factoring is hard. - Nobody knows if factoring is hard.
Again, very few proofs in my world. All we can say is, "I can't do it,"
and all those smart people over there who've been trying for
decades, they can't do it either. - And by the way, the smart
people he's referring to are the very smart people that have been
in shock over the past couple of months about breakthroughs like the
quasi-Riemann hypothesis or the general Riemann hypothesis or Navier-Stokes or unique games or any of the other
mathematical problems that have been cracked by AI. And so there is a state of
shock a little bit in the mathematics community. Of course, mathematics
community is different than cryptography community 'cause cryptography and security
folks are used to the chaos of the attacker and defender exactly as you're
articulating. So I feel like they're more nimble, agile, and used to this, but the
rate of progress is scary, insanely fast. - Which is right, and over
the decades, factoring has gotten easier for four basic reasons.
One, computers have gotten faster, right? So the same
calculation might be 10 times as fast, 100 times as fast
as it was a few decades ago. Two, there's more networking,
which is another speed thing about the hardware, just enables the
calculation to happen faster. The third is that the factoring
algorithms get more efficient, so we just tweak them over the years. Factor
of two here, factor of five there, factor of 10 there, and that makes factoring
faster. And the fourth is occasionally there are fundamental
advances in the mathematics of factoring. And all those together
mean that the key lengths, you know, that I recommended
in my 1993 book, are no longer true. And over the years, we've increased our key sizes as
factoring has gotten easier. Now, we have, in recent decades, moved away from simple RSA, and we've
done it not because of of AI, but because of
quantum computers, which, again, this is an example of us being
conservative. We don't know how to build, don't exist, yet we want to make
sure our algorithms are resistant to them. So yes, there's always a lot of
legacy, and legacy is a problem in software and vulnerabilities
and in cryptography. But a lot of our good
systems have moved away from the older stuff. Now,
the newer stuff could also be vulnerable. There are some ways
I am actually more worried about the newer things
than the older things. - Because they're less well-tested. - Right. 'Cause remember the rule, I can't break
it, and all the other smart people can't either. Well, if the algorithm's new, all those
other smart people haven't had a lot of time to analyze it. So some of these post-quantum algorithms, and I'm
sure we'll talk about those, and, and we saw one Anthropic result
against them a couple of weeks ago I think they're more worrisome,
but again, that's good. Uh, we have new post-quantum standards. Never
occurred to me for a minute that they would last, right? But they give us targets, and targets focus research, and
research helps us develop new targets, so the cycle continues. - But it feels like we're in a new era where there could be
legitimate leaps in, on the mathematical aspect of things
that could make big, big leaps, as we've been speaking about
on factoring and so on. What do we do in a situation where
there's a significant, something like P-256 elliptic curves or RSA or one of the encryption algorithms
that asymmetric encryption, public-private key, or
symmetric something is broken? By broken, I mean not the cryptographic
broken, I mean like in the conventional sense of like there is
a pretty low-cost, efficient way of breaking in and stealing people's
private information or being able to falsify sort of banking transactions,
stuff like this. Are we ready for something like this? - If you think about it, we have a lot of
experience with something incredibly similar, and that's there's a software vulnerability
in a major operating system that renders all computers open to attack. We had one a few weeks ago,
right? Microsoft issued a rare for them out-of-band patch because a vulnerability was discovered and being
exploited that was incredibly significant. Now, Microsoft is good at this,
right? They are good at releasing patches, pushing them out. Most people
have automatic updates turned on, and, well, the world didn't end.
Most people didn't realize this happened. It was extremely significant. If this happens in
cryptography, it is, I think, harder to fix because it isn't
just one piece of software, one vulnerability. So imagine that elliptic
curves get broken to a point where the actual parameters that we're using
operationally are no longer secure. I mean, that's the kind of catastrophe you're
looking at. Not that elliptic curves are broken, but that a particular implementation
of elliptic curves that has been a government standard,
recommended, there are thousands of applications out there,
they are deep embedded in our systems, and suddenly there is a known weakness. Remember, remember, that
weakness was already there. It's been there since the beginning, and we
don't know if anybody knew about it beforehand, but
now suddenly it's public or it's secret, but it's been
protected by a company who has terrible network security and
other governments are going to rush in there and grab it. You
know, that it's out there. You know, depending on how this goes, there are gonna be insecure applications,
and maybe things are turned off. I mean, we've seen this. We've seen
when there are big internet vulnerabilities discovered, there are sites that go down, and then eventually patch and come back
up again. We can imagine this happening. There's gonna be a mad scramble to
patch, to update the system with some larger key size, maybe another algorithm, right? Hopefully, that's enough. You
know, if we're really catastrophizing, more major changes might be
required. I mean, what we find in breaches, major breaches
we've seen already, that if the communication system doesn't work,
then you can't even coordinate a defense. So I'm thinking about Sony, the
attack by North Korea against Sony. It was a major attack
on their entire network, and the people, the humans who had
to respond couldn't use their email, couldn't use their
messaging platforms, had to go out and buy extra phones,
and they had Post-it notes on, on boards, that the infrastructure necessary
to coordinate a response was down. So if we're catastrophizing,
you know, let's assume that that collapses as well. Now, I
mean, I don't find this as likely. My guess is we're gonna see advances, that
the AI will accelerate what has been this human process of finding
vulnerabilities, improving systems. It'll accelerate it to a rate
that's gonna be hard to keep up, and this is true in cryptography and
in conventional computer security, and we're gonna struggle. But AI is
gonna help us on defense as well. So even as we struggle,
we're gonna put in better systems in place. So I
mean, in general, I am short-term pessimistic, long-term optimistic.
I think the end game is the defense has a huge advantage here, but the interim is gonna be an absolute
mess 'cause the attackers are more nimble. - So I should say from a computer
science perspective that I have, and perhaps this is something you
feel as a cryptography expert, I have a general excitement about
the rate of progress on the defense side. It's an overwhelmingly intense
excitement, but I'm trying to put that aside and not forget the catastrophic
events. And I think I probably agree with you that
the catastrophes that await us are less likely to be on the cryptography
side. They're more and more likely to be on other aspects that involve humans.
I'll give you one small case if it's okay. A friend of mine's Google Gmail
got hacked. They sent out emails. They tried to blackmail him, and
this probably happens to a large number of people, even at this early
stages of AI. It's just because you mentioned the communication system,
if you take over somebody's communication system, you can do so much psychological
damage and financial damage, and you could just take over another person's
life. And if you can do that at scale across multiple people, that doesn't require
cryptography. That doesn't require even software vulnerabilities. That's
just basic social engineering. - And email's particularly bad because
if you think about it, your email is your authentication system. There
are lots of systems where if to log in, you respond to an email. So
someone can take over your Gmail, they can get your social
media, your banks, sort of everything, so it gets
really bad. There's a really important asymmetry in
cryptography that makes it more-- gives the defender a
better advantage than in normal software vulnerabilities. So
if you think about software, software has bugs, some bugs are
vulnerabilities, some of those are exploitable, and there is this sort
of arms race between the attacker finding them and exploiting them,
and the defender finding them and fixing them. And that arms race is pretty
even, right? Both sides will use, smart vulnerability finding
tools, now increasingly AI, and we can imagine as AIs get better, more subtle vulnerabilities can be discovered
by both the attacker and defender. So cryptography doesn't work that way. Cryptography, there is a huge
inherent advantage to the defender. So in cryptography, we deal with
keys, right? These are gonna be secret numbers that make the
cryptography work that are unique to each instance. So we all might
use the same algorithm. We talked about RSA, I mentioned DES, but
everybody will use a unique key. This is really important because it
allows us to analyze the math in general, but everybody can have their own
private communication. So that's-- Separating algorithms from key
was invented in like the 1400s as a way to make cryptography better. So sort of hand-wavy a
little bit, the amount of effort to encrypt is proportional
to the key length. So I might use, and this is a
common key length, 128 bits. If I want to increase the security,
let's say I add 10 bits to the key. Instead of 128, it's 138. The speed drops, you know, by 8%. It's a
little bit slower to encrypt because encryption takes longer. But I have
increased the work to break by a factor of 1,000, and that
inherent asymmetry is all through cryptography.
Little improvements in security mean there are massive,
massive costs to attack. - And even if you have breakthroughs
on the mathematics, oftentimes, at least in the human era, the breakthroughs on the mathematics
have been shortcuts that, increase the efficiency,
but it's very difficult to, to beat that 1,000 that you've just added. - The 1,000, or I might
add, you know, a billion, or a billion billion. I mean,
we took our key lengths from 64 bits to 128 bits.
We added a crazy amount of difficulty, and we're gonna double it
again because of, we're worried about quantum computers. There's a cryptographer,
a British cryptographer, name is Ian Cassels, and he once said that
cryptography is a mix of math and muddle. And this is important, and we've been talking about the
math and breakthroughs in the math. Very often, it's the muddle
that keeps you secure. And in normal symmetric cryptography,
like workhorse algorithms we use every day, have a lot of muddle. - Can you explain muddle? - So I'm gonna stay with conventional
cryptography. We call it symmetric cryptography. These are encryption algorithms
that are encrypting vast amounts of data. So they are encrypting your voice exchanges on your phone.
They're encrypting movies as they're going across the internet.
They're encrypting your web traffic. And these algorithms are really complex. They involve bits moving around. We can
put up block diagrams on them, and they're really not
explainable with math. So AES, which is the current standard, someone was able to write down the mathematical
equation for it, and cryptographers were aghast. Like, what do you mean
you can write down the math? And most cryptography is much
more complex than that. So almost doesn't matter how the math improves, the muddle protects you.
Now, of course, not entirely. There are always advances
in cryptanalysis, but largely they're protected
by muddle. Public key cryptography, really what we've been
talking about, elliptic curves, RSA, has a lot more math than muddle, right? So the math-muddle
ratio is much higher. And that makes them more
vulnerable to these mathematical breakthroughs, right?
If someone can factor efficiently, they can break RSA. Because someone
knows a new way to think about numbers, it's really hard for that to
translate to these symmetric algorithms, and that's a very
deep thing. So I can imagine losing public key cryptography.
I think it's unlikely. I'd be super surprised, but I can imagine it. It's really hard to imagine losing
symmetric cryptography 'cause it means math is fundamentally different, like
fundamentally different than what we think it is. - So symmetric cryptography, so far as
we understand, is safest. Going to Perplexity here, AES as
you've been describing, illustrates the combination
of math and muddle It is a precisely specified
mathematical algorithm, while the term muddle informally evokes its
repeated transformations of the data. AES-128, AES-192, and AES-256
apply 10, 12, and 14 rounds respectively. Those operations
that are deterministic and reversible with a key, not random damage
to the message. So the useful reading is precise rules can create
complicated scrambling. - Scrambling is a good word, right? I
mean, factoring isn't scrambling, but AES, these algorithms are scrambling.
And you mentioned rounds. I mean, that's another parameter that we
can change. Like, we know AES is a mathematical primitive.
We know how to make it insecure, have very few rounds. We
know how to make it secure, have 1,000 rounds. That's easy. But what we try to do, because we
have to deal with the real world, is to have an instance of
it that is both secure and not too expensive to run, right? Given me enough compute, I can easily
create a secure algorithm, but I'm always in a constrained
environment. I have to worry about speed or latency, or maybe I'm an IoT
device, I don't have as much memory, or my CPU's really small. And in those constrained environments, we're always
making trade-offs between security and performance, security and
size. And that's where it gets interesting. That's one of the reasons
cryptography is so interesting, but that's where vulnerabilities can creep in if
we're running too close to the edge for performance reasons. - So I hate to ask you this, but
just looking forward into 2027, what do you think are the odds of a break
of any of the public key cryptography algorithms, anything from elliptic
curves, RSA, maybe lattices? You know, there is
prediction markets on this. - There are, and we should talk about lattices,
'cause I think that's another interesting example of how this is all
flowing. I think the odds are, one, that there will be
new cryptanalytic results in all of them, right? There
are things out there that we humans don't know yet that's
pretty low-hanging fruit the AIs will figure out. So there
will be advances, 100%. The real question to ask is,
will those advances threaten the key sizes, the implementations
that we use today? And there, it really depends on
the details. I think factoring will be okay. I think
elliptic curves, I mean, I, I'm not gonna lie, I've always
been suspicious of them. You know, and elliptic curves- ... the idea was we can get by with shorter
key lengths, because remember, better performance, with elliptic
curves than with conventional Diffie-Hellman key exchange,
because a bunch of the shortcuts for Diffie-Hellman were not available
in the elliptic curve field. And that always struck me as optimistic,
but it held true for decades. Maybe it's not true. Maybe we need
to up our key lengths in elliptic curves, because those
tricks that work in normal Diffie-Hellman work in elliptic
curves. We don't know. So the odds are higher that there will be these tricks
that'll force us to increase our key lengths. Lattice systems, talk a
bit about lattice systems. They are old. They are not new. They've
pretty much never been used 'cause the other stuff was more
efficient, and lattices were more complex and therefore
harder to study, so we cryptographers are more suspicious of them.
So given that something is simpler and more elegant, we went with that. Fast-forward
into the 1990s, and we conceive of the notion of a quantum computer. So a quantum computer is
a different way of doing computation than normal
computer. So normal computers have von Neumann
architecture, and they work in a certain way.
Quantum computers, in theory, allow superposition of
computation, and they enable computations that are not possible with
conventional computers. So quantum computers exist right now only in toy versions. There is no useful working quantum
computer in existence. And when I teach this, what I'll say is that going from today to a working
quantum computer is hard. And when I say hard, I don't know if it is land a person on the surface
of the moon level of hard or land a person on the surface of the
sun level of hard. Like, both are hard, but they're very
different levels of hard. But even though this
computer doesn't exist, we can hypothesize about how it works.
We can simulate it. We can study it. And in the 1990s, Peter
Shor invents an algorithm using a quantum computer that makes
factoring easy. And we're all saying, "Uh-oh," right? "This computer
that doesn't exist could break our algorithms. We better fix them."
Because, like, we are conservative, and, right, what we want is the
math to be ahead of the physics. We like changing our algorithms
when there's no emergency. So we have come up with these
algorithms that are, in theory, secure against quantum computers.
They are all relatively new. They are all much less
studied. And a few years ago, a few became standards.
Now, if I were betting well before AI, my guess was all
those will fall, right? Because now that they're standards, a lot more smart
graduate students are gonna study them, and we're gonna learn a lot about them. But I
think this is great because that's how we develop better ones, and let's do this now
before quantum computers exist. So AI is here, and I think AI will give us breakthroughs in these
post-quantum algorithms. They're much less studied, and I think there's more space for new, for low-hanging fruit in
cryptanalysis. So I expect them to to fall with the parameters we're using.
Maybe some will fall with all parameters, and that we're gonna have
to re-secure them. But now something we're gonna have to
do because of this increased speed is we're gonna have to increase the parameters even
more. So when I started you know, in the 1990s, RSA 512, 512-bit modulus was normal. People were saying, "You
know, that's kinda dicey. Go to 768." Some people were saying, "Go to
1024." We've increased to 2048. Maybe next time we don't double.
Maybe next time we quadruple. Maybe go, we'll go a
factor of eight because if the speed of analysis,
the speed of attack starts increasing, we need our
jumps to be bigger. And that's probably something we'll do in defense.
I mean, if we're gonna make people change their algorithms, we don't wanna make them change it
again in six months. We want it to be good for a bunch of years. - And we'll talk about the role
of companies and governments in all this, but I'll just mention
that a lot of the prediction markets kind of agree with you on elliptic curves, ranging about, over the next
year, about 70% chance that 256-bit elliptic curves get broken. - So you know there was a result last
week. So two human cryptographers using AI came up with new results
against P-256. Still not practical. And it's interesting that, and we
talked about whether it's a theoretical break or a practical break. You
read the paper, and the reason the attack doesn't work is not because of the the complexity of the computation, but
there's a very large constant term, right? So just the way to implement
the algorithm makes it infeasible. Again, shows you that just because you have a
mathematical breakthrough doesn't necessarily translate to a practical breakthrough. - But I think what else, in parallel to all of this,
with graduate students and all this kind of stuff, companies are scrambling company,
by companies I mean Anthropic and OpenAI, and AI companies are
scrambling to figure out, like, what are the procedures, what are the
protocols we should be using here internally. You could already feel,
like, trying to figure out as they aggressively push for
breakthroughs, what do we do? And then we come up with breakthroughs, how do we, share that information properly?
I mean, it's a weird world. They've already messed up how they shared
mathematical breakthroughs. It's just messy. And, but you can't afford
to be messy when you have cryptographic systems, real-world
systems that people rely on, right? - You know, here I'm really not impressed
with the companies, right? In cryptography, we're used to
large government agencies, secret agencies that
want this information. Anthropic versus, I don't know,
the Russian intelligence service, totally not a fair fight. There is just
no way a commercial company without military-grade security is gonna
keep that information secure from the top dozen countries in the world. - Okay, I gotta take that tangent. Really?
So, okay, this, you gotta educate me here. Who is better at AI, Anthropic
or the most powerful intelligence agency in the
world, whatever that is? - It's not AI. It's the network
security, right? So do you believe that, I'll
make this up, the Chinese military isn't already
in Anthropic's networks? If their AI comes up with something,
it's gonna be what, minutes before that information is known?
Like, you can't protect your secrets against a
military-grade adversary. That's just, it is not a fair fight. So I assume that as soon as
Anthropic discovers something, it is known by different intelligence
agencies around the world. Like, maybe not, but you have to assume it. - So NSA knows about it. - In the US, we hope intelligence agencies are
following the law, and the law says they're not allowed to spy on American companies. So if they are, then the
NSA will learn about it when Anthropic tells them. But other countries
are not following US law, of course, and they're going to be spying. - So this goes a little bit into
the Edward Snowden direction. What is the check on power
in the NSA? What exactly, if they have this kind of power, and we'll talk about the
kind of power you get if you get increasing control of AI systems, what is the check from a government
perspective, from a structure of society perspective that the NSA has
on them not to abuse that? - I mean, I'll give you two answers, and
because this is contested. The NSA will say that we are constrained by the
law. We are constrained by judges, sometimes in public, sometimes
in secret. We're constrained by executive orders. Sometimes they're
public, sometimes they're secret. And the rules in which we operate are
boxed in, and we have a lot of attorneys in our organization to make sure we
follow those laws and rules. That is what they will say. What pretty
much everybody else says is the NSA is completely unconstrained, that they
are pushing those rules all the time, that they're
interpreting them in the most aggressive ways possible,
and they regularly do things that break the spirit,
if not the letter of those laws, the spirit, if not the letter of the
Constitution, and are immoral and illegal. And so the real answer is nothing
constrains them. They are incredibly powerful. Their mandate
is to spy on everyone everywhere, and they have
an enormous budget and are singularly capable of doing
that. Whenever we learn about details of what the NSA does,
we're both you know, not surprised and surprised. Like,
oh yeah, like every time the NSA is a villain in a movie, they
do this sort of thing, and then, oh my God, what do you mean
they're doing that sort of thing? - So if something, let's say factoring is solved or RSA is solved or
something like this, would the NSA hold onto that, keep it
a secret, and use it? - So we don't know. Right
now, that decision is governed by a federal
order. This is known as the Vulnerability Equities Process.
And we'll start simple. Let's say the NSA discovers a flaw in an iPhone. I mean, think about it. There are
two things they can do with it. One, they can keep it secret and use it to
spy on the people they want to spy on. Problem with that, of course, is someone
else might know about it and use it to spy on us. Or they can, like, make it public. Maybe they call the
vendor and say, "Hey, you've got this problem, you need to fix it." And when they do that, they make it so that they can't
use it to spy on adversaries, but that no one else can
use it to spy on us. That is known as the vulnerabilities
equities debate. It is balancing offense versus defense.
And the problem with the debate is you get one or the
other, right? Either everyone gets to spy or no one gets to spy.
So the question we're asking is, would the NSA prioritize
offense or defense? What they will tell you,
they'll prioritize defense, that if a vulnerability of
that magnitude is known that makes so much of the United States,
the free world vulnerable, they will work to fix it, and that will hold
true for cryptography as well. In the real world, we find
lots of examples where the NSA doesn't do that,
where they hold it for attack. There's a phrase
the NSA uses. It's called NOBUS. It stands
for nobody but us. So what There's a little bit of conceit here,
right? We found this vulnerability, either a math vulnerability in
RSA or a subtle vulnerability in Windows, and we think
it is so subtle and so clever that nobody but us
could discover it. Therefore, we, the NSA, feel safe keeping it secret, using it in the offense because,
you know, we're protected by this NOBUS blanket. Turns out
NOBUS is largely bullshit. It is not true. Vulnerabilities are
discovered all the time, multiple times. And my hope is that if the NSA finds a vulnerability of this magnitude,
they realize, like, it's just three months before some other AI
model's gonna discover it, either in China or in public. We better
get ahead of ourselves and fix and patch and regain security.
But this debate has been going on in the intelligence community, in the
security community for years. I come strongly on the side of
the defense, right? As long as your phone is in out of the pocket of every government official
and police officer and judge and CEO and nuclear
power plant operator and election official, keeping it as
secure as possible is paramount, and taking vulnerabilities and using them
on the offense, leaving us vulnerable, is very dangerous. - You mentioned to me offline the Shadow Brokers. What
are the Shadow Brokers and what does it teach you about the NSA? - So this is a story from 2017, and there's a group called the Shadow Brokers.
It's a hacker group. Nobody knows who they are. We believe that it was a front for
the Russian government, but there's no proof. They release an enormous
trove of NSA hacking tools that they got somewhere. When
we got to look at them, we the community, it looks like
they were installed on some external server,
maybe in Germany, and they were grabbed somehow some years
before and released in 2017. The Shadow Brokers had some back and forth with
extortion. It didn't make any sense. But this-- so these are
2012, 2013 attack tools that were released in 2017.
And the neat thing about them is that we were
able to look at specific vulnerabilities that the NSA had secret
in 2012 to 2013, and then their status five years later when they were
released. So there were eight vulnerabilities total. They all had
cool code names. NSA is great with code names. One of their, I
think their best skills. And of those eight, three of them were independently discovered and
patched. One of them was discovered by cyber criminals
in the wild and patched. Four of them remain secret until the
Shadow Brokers release the NSA tools. All right, so if we're thinking about NOBUS,
I mean, that's at least one real-world, example of independent discovery. It
tells me that NOBUS is not reliable. And one of those vulnerabilities it's called
EternalBlue, that was the NSA code name, turned out to be a really nasty one, that if I look at that, I would
say, "Wow, this is really important. We need Microsoft
to patch this immediately." But it was one of the ones
that the NSA kept for offense until they were forced to tell Microsoft
about it because of the Shadow Brokers. - Going to Perplexity, EternalBlue
is an NSA-linked exploit to remotely compromise vulnerable Windows
computers. The Shadow Brokers publicly leaked it in April 2017. What it
did, EternalBlue targeted a flaw, CVE-2017-0144, in Windows' implementation
of SMBv1, an older network protocol used for sharing
files and printers. What's interesting to
you about EternalBlue? - EternalBlue is a really powerful
vulnerability, and we know that after it was released, I mean, after the patch was
issued, it was the key vulnerability into very severe pieces of malware, WannaCry and NotPetya. One
of them was North Korea. And so here, even after the
patch, they're used by the offense to wreak, like, extraordinary
havoc and do major damage. - So these, there's all these
tools linked to the NSA that we have history about, so you
presume that there's a large number of tools today that we don't know about. - The best trove of information
we have on the NSA is from Edward Snowden, and
this is a snapshot in 2013, and we have a lot of information
about the capabilities, and they were impressive. I mean, you
think about it, it's like cyber criminals, but with a
legitimate budget and a legitimate product roadmap, and they're taking all of the techniques
of modern software engineering and applying them to hacking
tools. And it turns out they do a really good job. And certainly the NSA
hasn't stood still in the past dozen years since Snowden, and my guess is their
capabilities are equally extraordinary today. - Do you think Snowden is a hero and
history will remember him as a hero? - I think he will. Whistleblowers
have a lot of trouble in society because whistleblowers betray their cohort for a higher principle. Whether they're a corporate
whistleblower or a government whistleblower, they are betraying their colleagues
because of some greater principle. And as such, they're generally
viewed as a betrayer. You know, people in the
US military back in 2013 were angry at him, that
he betrayed his country. But he believes he's saving
his country. He's revealing things about his country that he
wants fixed. As time goes on, right, the people who are angry become
less important or they die off, and history generally remembers the abuses
that the whistleblower has shown. So if history is a guide,
Snowden will be remembered as someone who exposed NSA abuses, and many of them, and that the
documents he provided with journalists shined a light, a much-needed
light, on a very secret part of US government that shouldn't be
secret, that people should know about. - Yeah, we talked about check on
power. I think that is one mechanism that checks the power of the NSA, so I
think what Edward Snowden did is a heroic action. - At great personal cost. - Yeah, great personal cost. - He's still in Russia. He's not been
able to come home. Now, he's made a life there, and he's doing his
best, and, you know, he's internet generation, so we all make do with
where we are if we have power and internet. But it's still a big
deal, and it's, I'm sure it's hard. - And it's also hard to be
ostracized by your, like you said, cohort, community. We're social beings. It sounds like a silly thing to say, but
you work for a company or you work for a government, it's hard to walk away from
all that knowing that you'll be... There's an asymmetry of power, so you'll
be lied about in the short term a lot. There's going to be very powerful people that want
to destroy your reputation and all that kind of stuff. And then to put your
own principles above all that, it's what- I hope there's m- as AI gets more and more powerful,
I hope there's heroes like that, that walk among us. - I used to have him Zoom into my class, so
we haven't talked about it yet. I, uh- - Of course you did. - ... I teach cybersecurity policy at
the Harvard Kennedy School, at the University of Toronto, and I
would have him Zoom into my class. And my class was 100
students. It's a graduate class. And there was a bunch of military
in that class. And I would tell them, I said, "You know,
if you, for reasons of either ethics or your job,
you feel you can't be here during this conversation, you're excused.
Please don't feel you have to. But I recommend you stay, because whatever your position is, whether
you think he's a hero or a villain, your opinion will be changed by this
hour-long conversation, because he's human, right? And there are good things, there are bad things,
there are things he's saying that are rationalizations, there are
things he's saying that are not true." And then what I told
my class is, "After he's gone, I will stay for another hour, and
I will do my best to tell you the truth, and I will answer the
questions he wouldn't answer. I will tell you where I think he
was not being totally honest, where he might be fooling himself, and we'll talk about the complicated
person that the human is and not just the caricature of what
you might think he is. - Yeah, that tension. That tension between people that are currently working
in government and this symbol of the flaws of government at a
particular moment in history. - And it's interesting, we're seeing the same
sort of thing play out with the AI companies. You know, we're seeing people
come out as self-proclaimed whistleblowers. I mean, this stuff
is happening. You should be aware of it. The company's not telling
you these things. And, you know, history will tell us,
you know, what of this is true, what of this was actually
worrisome, what of it was, was far-fetched and things we didn't have to
worry about. It's a very tumultuous time. - On the cryptography front, on the security
front, on the NSA front, there's this concept of harvest now, decrypt
later. Can you explain that concept? 'Cause it kind of connects
to all the cryptography stuff we've been talking about, all the concerns maybe
about the NSA we've been talking about. This idea that you can gather a bunch
of encrypted data even though you don't know how to decrypt it and just wait.
Wait until you know how to decrypt it. - Uh, so think of what we talked about. We've
talked about cryptanalysis getting better. We've talked about things becoming
insecure as we learn more. So it turns out, if you have
a big enough data center, you can start collecting things
today that you can't decrypt, that maybe tomorrow you can, maybe next
year you can. And it's funny, like well before all these AI data
centers, there was the Utah Data Center. Utah Data Center is
this massive data center, probably not massive anymore, but back
then it really was, that the NSA built in the middle of Utah. And we were all sure they were using that
to collect all sorts of data that they couldn't decrypt to
decrypt later, to do some massive precomputations that maybe will allow
them to decrypt things more easy, but to, you know, do all sorts of things
that you need a massive data center to do. So there is this notion that
governments are collecting data today that they believe, by some, you
know, measure of belief, that they will be able to decrypt sometime
soon. Now you think about it, what sorts of data is that gonna
be? 'Cause a lot of our secrets aren't secret for very long. You know,
this year's secret automobile test drives are next year's
models, right? So it's so, so things like products, even
drug discovery, in a few years either becomes public or, you know,
it's a new drug or it's not a new drug. Identities of spies. Well, that's something
that needs to remain secret for a long time. The CIA will keep
identities of spies secret until the spy is dead and all
their children are dead, right? So you can imagine this could
be an 80-year-old secret. So there are some long-term secrets. And there's a belief that this harvest
now, decrypt later is happening. And if you think about it, that stuff doesn't become public,
right? When the NSA is able to decrypt something that it
couldn't decrypt, it doesn't announce it. It doesn't issue a press
release. It doesn't provide the data. It keeps it secret. Now
maybe eventually it releases the data. So historical example the Soviet
Union would use one-time pads in the 1950s to encrypt very sensitive data. Turns out money was tight, and they reused
their one-time pads. It became two-time pads. You know, anything about cryptography, that is
the single worst thing you could possibly do- ... with a one-time pad. The NSA figured that out. I'm
not sure how. Maybe they were told. Maybe they just checked to
see, but they were able to decrypt messages. And we now know that story
because it is ancient history. But for harvest now, decrypt later, the agencies are gonna keep
that stuff private. So anything that you might be worried about
the time horizon of that's long, you need to have a
lot of redundancy in your cryptography, 'cause you're not just
worried about the cryptographers of today, you're worried about the cryptographers
of 10 years from now, 20 years from now. - So what's your general
view on mass surveillance and where things are going? You've been
a privacy advocate for a long time. So we've been talking about NSA. They are
kind of a serious violation or a threat at a mass scale to our right,
human right to privacy. - What we've learned over
the decades is that, sure, governments will invade
our privacy, but corporations do too. I mean, most exquisite surveillance
tool ever invented is your smartphone, right? It knows where you are at all
times. It knows who you talk to. It knows when you wake up, when you go to
sleep. It's the first and last thing you touch when you do that. It knows
who you sleep with because you both have one and they're next to
each other. And this device we willingly put in our pockets every
day. We carry it around with us. So we willingly go on
Facebook, go on Google. We give up our privacy for free internet
services. And, you know, a couple decades ago The NSA realized, you know, we
don't have to spy on everybody. These companies are spying on everybody
already. We just need to get ourselves a copy. And one of the revelations from
the Snowden documents was how much the NSA piggybacks off
corporate surveillance. This is mass surveillance, right? It's not
follow that car, it's follow every car. It's not I'm gonna put a trap-and-trace
register on your phone because you are a known criminal. I'm gonna figure out
who you call. It's I'm gonna subpoena Verizon and get the call records of
everybody. And it's this mass surveillance that is unconstitutional
and wrong. I mean, targeted surveillance is
something we accept. You know, we willingly give the police
extraordinary powers of investigation to solve crimes, and
we do that because we want less crime. But to ensure that the police don't
violate this, we have processes. We have a warrant process. Police goes in front
of a judge and says, "Here's my evidence. I need to wiretap this person. I need
to, you know, invade this person's privacy. I need to break into their house and
look at their documents," whatever it is. Mass surveillance gets around that,
right? It's watching everybody. And you know, back in
Snowden's decade, it was, Data from the internet, data from
phones. Today, it's things like Flock cameras and other
smart technologies. It is more information from your phone and Internet of Things. It's from your
car. You know, all of these devices collecting data about the
people that are using them, that is being used in both government
and corporate surveillance. And the two very much go hand in hand,
separately but interacting in the United States. Country like China,
where corporations and governments are much more intermingled, it is more direct. But, you know, we're pretty much under
surveillance all the time simply because of the computers we use. - What is the biggest damage you're concerned
about with mass surveillance? So for me, I love America, and there's a
certain kind of individual freedom, That is part of the American spirit. And one of the things I worry about with mass
surveillance, one of the many things, is that a kind of fear permeates
the public, where it's, where everybody becomes a little bit
nervous to speak up, to speak their mind. When nobody speaks up, you get this
kind of sense that nothing is wrong, and then authoritarian
governments or abusive governments or abusive companies
can gain more and more power, and you have a sense, well, it
feels a little wrong, but nobody else around me thinks it's
wrong, so I guess I'll just kind of ignore it, and life is pretty
good, and you just convince yourself of a narrative, and then before you
know it, you're in North Korea. - I mean, privacy is important for a
lot of things, for personal liberty, autonomy, for democracy,
business competitiveness. What you're talking about is
something really pervasive, and, and the term is a chilling
effect, right? That if you could be observed, you will watch your
speech and actions, and you will conform, and you will not say things that
might be looked upon badly. You will not do things that someone,
the authorities might notice. And it is real. And you're
right that it doesn't just affect you, but it affects the environment
because you get your cues of what's okay to talk about by what other people
are talking about. And if everyone's worried that if they say something, police are gonna knock on their door, they're
not gonna say it, and now no one knows what anyone else is thinking.
Everyone is afraid of that. that does happen. Chilling
effects are documented, and they affect social progress. So I think
about, I don't know, something like an issue that has changed
over the decades, like gay marriage or marijuana legalization, right?
It goes from immoral and illegal to illegal, but some people
think it's moral, to it's moral, but it's still
illegal, to it's moral and legal. But in order for
that step to happen, to go from immoral and illegal, you need
experimentation. Someone has to try pot once and say, "You
know, that wasn't that bad." And then over the years, over
the decades, there's more social acceptance, and
then the law catches up. But if you imagine
surveillance arresting the first person who tried pot or
people who are engaging in gay sex, then it never becomes socially acceptable 'cause it's
stamped out in the beginning. So privacy is necessary for
social progress, and I think that is the most important value. - But all kinds of, like, political
progress, intellectual progress, ideological progress. - 100%. - So that's... You know, we sometimes talk negatively about
social media. There's a lot of crazy people. There's so much division. There's all
kinds of crazy shit being said online. But sometimes when I'm feeling better about the
world, I'll just look at social media and all these people talking shit and all
these conspiracy theories and all craziness and weirdness, the full
range of humanity there, and I say, "Damn, I'm glad to be in
America." You know? Like, just seeing that you can say, you can be extremely
critical of the President of the United States, and it's great. - And we are a messy species. I
am not on any social media. - You're not. - None. Zero. - It's just fascinating. - I know it makes me a freak, but
makes me highly productive as well. - Yeah. I find that social media can
be distracting to clear thinking. And, you know, slow, deep, clear thinking
is required to understand the world, even when the world is changing
as quickly as it currently is. So we mentioned mass surveillance.
How do you think AI is changing the mass surveillance world, the threat
of mass surveillance and the dynamics of mass surveillance? - So mass surveillance is
older than AI, right? It's, it's your phone. It's where you
are. It's who you're with. It's what you're purchasing. It's who you're
calling. It's who you're texting. And the ability to do that is decades
old, right? It's collecting the data and analyzing it. That's big data.
That's not AI. What we couldn't do was eavesdrop on the
conversations. So it was very easy to collect data on who's calling who,
but to know what they were saying required a person to eavesdrop on
the conversation, and that you couldn't do in a mass way. You
had to do it individually, and that's what AI is changing,
right? AI, because it can make sense of things, it can summarize
things, it enables mass spying in the same way that the
internet enabled mass surveillance. So the internet, you could
follow every car. That's not AI. But listening on every conversation,
that is AI, and that's suddenly possible. And you can imagine
a country, like they take China, eavesdropping on every phone call, and, you know, if something untoward
is said, forwarding a summary to some human security official who will do whatever they do, and that's
something that wasn't possible for AI and AI makes possible. I think that
is the thing to worry about, that next step to go from
surveillance to spying. - Before I forget I have to ask, what
do you think is going on with all the outages that we're seeing? The
banking system, airplanes, all the systems we rely on all around
us, they seem to be going out, on a daily basis, shutting
down, coming back up, and then everybody's acting
like nothing's going on. - You know, and there-- So there was a week
where it was like Microsoft, it was the FAA, it was some banks,
and I'm getting a lot of calls on like, "Are these related?
Is this a conspiracy?" Because of course, we humans see conspiracies
everywhere. We see patterns everywhere. It turns out they were all independent.
It was all just a really bad week. It was all a coincidence.
But I think we're seeing in general this increase in volatility,
right? As AI is increasing the pace of everything, we're updating
faster, we're releasing patches faster, we're doing more things, and, you
know, we're running close to the edge. So I think things are getting more
volatile because everything is. - Do you think this is a short-term thing?
I mean, my hope is it's just really software teams that gotten
used to the stale, slow progress of things are now like speeding
up, waking up, like figuring out the processes for how to update all
their software at a rapid rate, and then obviously through that process
as they develop it, breaking the system. But this seems like hopefully a
short-term phase for all of these systems. - I hope it is. I mean, AI has the
promise to speed up development, to make software better, higher
quality, to make systems more resilient. If we choose to do that, I
mean, resilience and security are costs, and they don't pay off
immediately, so lots of companies will skimp on those costs. But
potentially AI can do a lot of good here, making our systems more
resilient making patches better, just reducing these
failures. I think near term, it's gonna be a lot more
volatility. A good example is Windows monthly update. So if you have a
Windows machine, second Tuesday every month is Patch Tuesday, and Microsoft
will release a patch, sort of all the things they
found in the month before. You go back a year and a typical
Patch Tuesday would fix between 50 and 100 vulnerabilities, right?
'Cause that was the pace of human-discovered vulnerabilities.
Uh, November, it was like 1,500. October was like 1,200. I don't
even know what December is. And that reflects AI, right? AI is a
vulnerability finder. But it really shows how the defense wins here
'cause an attacker finds a vulnerability, they use it to break
into systems, and they do it at some rate and to some damage.
Microsoft finds it, they patch it, they fix it, and from now until the end
of time, that vulnerability is gone. And one of the things we're gonna
learn over the coming year or two is the answer to a debate that has
gone on long in cybersecurity, is are vulnerabilities sparse or
plentiful? If they're sparse, then if I find five and fix them,
I've done a real good service. If they're plentiful, if they're
millions, then finding and fixing five is irrelevant. The data to watch is how many vulnerabilities are in
Microsoft's Patch Tuesday every month. If it continues to
go up, if it's 2,000, then 3,000, then 5,000, we know that
the vulnerabilities are plentiful, right? AI is finding more and more
of them. But if they tail off to 2,000, then 1,500, then 1,200, then 500, we know they're getting harder to
find, and they're more sparse. And my guess is that in a year or
so, researchers are gonna go back to Windows 95, Windows NT, Windows Ancient and look for the vulnerabilities
there. So we're gonna learn. Did we get better? Did we get
worse? There's gonna be a lot of interesting historical analysis of old software, and we're gonna learn a
lot more about how vulnerabilities work, how we introduce them, how
long they stay. I'm actually really excited about this result because we've
been debating this for freaking decades, and to have an answer
would be pretty cool. - Yeah, so it's fundamental
study of the space of vulnerabilities in real world systems,
in the space of real world systems. Yeah, it's a really
interesting question is basically underlying that question
of sparsity is can we get to the bottom of it, basically solve
all, most vulnerabilities? - And is Apple better than Microsoft?
Like, we can compare the two companies. We can look at open source projects over
the decades. Is Linux better than Windows? All these things, we have an
oracle that can answer it. - Just looking at your life, I know you're
not one to talk about feelings much, but, like, how does it feel that, that so much of the world is
changing before our eyes to where it seems like all the code that's been
written, all the great programmers of the past decades that built all
these incredible systems, all of that in a snap of a finger, and now across
a few months have become kinda obsolete, it, and revealed as being not that beautiful of code. It can be done
much better and done much better in automated ways, and it's just sad to lose so much human-created beauty in the realm of
engineering, software engineering. Do you feel that? - I mean, that's true, but you also know
that code's pretty ugly, that when you dig under the hood of pretty much any piece
of software, it's kind of a mess in there, and we've always, on the internet,
just barely made things work. All right, and the beauty is the fact
that you mean this hasn't collapsed yet? How is that possible? And we're really good
at that. We're really good at, like, pedaling just ahead of the chaos and
keeping it functioning. But there's a lot of technical debt.
There's a lot of things that we know we should fix if we
only had the time or money. And programming's gonna change.
You know, programmers have different feelings about it. I'm excited about the
possibilities. I think a lot about the fact that things are gonna get more
secure, that after this volatility where things are much more dangerous, things
are gonna get more secure. And having an AI write the code,
being able to step back and talk about what I want
rather than how I want it done, I think will be a huge change
and advantage to humanity because that's gonna be our ceiling,
right? You know, if I wanna build a house, I can only get the best
house I know how to ask for. And it's the same thing with software.
We're gonna have to learn how to get much better at asking 'cause the
AI can do whatever we want, but if we don't tell it what we want,
it's gonna do something kinda random. And that's where the beauty is
gonna be, in that ideation. What do I want it to do? How do I
want it to look? How do I want it to interact with people? And
that's a different skill, and it's gonna be a hard transition
period. I mean, this is, this is as volatile as the
Industrial Revolution, but I think it's gonna be really
interesting and unrecognizable. - Yeah, and there's going to be a lot of social and
political turmoil, which is scary, just like the Industrial Revolution, just like when the
printing press came out. We remember the printing press as a great invention,
and it is, absolutely. It's the foundation of modern civilization,
but there was a lot of turmoil. - And Industrial Revolution, I mean, I
think that the AI revolution will be greater than Industrial Revolution. So I
think of the Industrial Revolution as the first time that we as
a species were able to consume calories outside our
body at scale, and that change made everything modern possible. Pretty
much everything I can see in this room was made possible 'cause
of industrialization. AI is the first time that
we as a species can do cognition outside our bodies at scale,
and I think the changes will be equally unrecognizable, unimaginable.
Just like you couldn't take someone pre-Industrial Revolution and
have them predict what it looked like in the 1950s, you couldn't possibly take one of us
to predict what the world will look like after you can do thought, computation,
right, cognition at scale outside our bodies. It's gonna
be an unrecognizable world. - Do you think there is some threat to
human civilization from AI, as some folks talk about? - I don't. I am not a doomer. I
think that's a lot of projection. I think it's people projecting their
fears onto AI, and reality is much more convoluted. I think what we are gonna see are super
empowered humans with AI, and that's what I worry about. It's not AI doing things.
It's that people with AI doing things. - AI giving a lot of power to humans
and humans abusing power, being corrupted by power and abusing that power. - AI is a power-enhancing technology. And if you wanna use it
to make the world better, AI will help you to do that. If you wanna use
it to make the world worse, AI will help you as well, right? It increases the power
of the people who are using it. So here's the problem, that it makes- society
more volatile. So we can imagine a graph of how much damage 10
angry people could do before they're subdued throughout
history, right? You can imagine them in ancient history, in Roman times,
the Middle Ages, through the Renaissance, gunpowder's
invented, right? You know, technology makes them more
capable of doing damage to today, where we can
imagine a group of 10 people creating a large
explosive or a bioweapon, right? AI will increase the amount
of damage those 10 people can do, right? So I am worried
that with this super empowered intellectual capability given by AI,
10 people can do a lot of damage before they're subdued, and the
worry is they can do so much damage that they will affect society. Now, I thought about this, and I think,
like, did I just explain the Fermi paradox? Like, did I just explain why no
civilization gets beyond this point because the five sigma people could just ruin it
for everybody. I hope that's not true, right? But this is kind of that
Nick Bostrom way of thinking, that the volatility of people means that we can no longer rely on the
fact that, you know, there's only so much damage you can do, so I'm
worried about you, but not that much. - Isn't that the bigger
philosophy of security, the dynamics between attacker
and defender, that maybe one of the reasons that explains
the Fermi paradox, that we haven't seen aliens, is that
eventually the attacker wins? - And the attacker wins if they can do
so much damage before the defenders respond. Defense is almost
inherently responsive, at least the way we do it. I mean, we can
imagine, you know, shackling everybody in chains and keeping them in their house and
never letting them out and nothing bad could happen, but nothing good could happen.
But in a free society, we generally let people do what they want, and if they
break the rules, we punish them. But that only works if the cost of
breaking the rules is relatively low. Like, you murder a few people. That's a
tragedy, but it's not you drop a city, right? If the danger is you drop a city, you can't wait for them to do it, and I
think about that primarily in the biosphere. Like, what will happen if bad
actors are able to create bioweapons? 'Cause there's gonna be
someone out there that just wants to ruin it for as many people as possible.
Right? That's their goal, is to harm, to cause chaos, to cause death, and we
need to figure out how to stop them. Now, we need to work on our defenses so
they're faster and more agile, so detection response. But we also
need to deal with prevention, and how do we do that
without stifling freedom? And what happens if we move
to a world where we can't? - And then if you stifle freedom, that
has the 1984 effect potentially, where abuse comes the other way, and
it could be also equally disruptive. When you destroy the human
spirit, you can destroy, human civilization in a
different way by suffocating it. - So we need defense to win. We need
to figure out how defense can win in this back and forth in security, how we can either survive
what the offense can do by reacting quickly or preventing
it in a way that doesn't prevent a bunch of other things at the same time. - Well, it's one really important
thing you said, respond. So we have to be in a situation
where a single attack can't destroy all of human civilization. So, like, nuclear weapons are
already sneaking up on that. There could be bioweapons
or AI. So one response to that, one way to make it resilient
to where attack can't destroy human civilization is, of course, the Elon
propagate throughout backups in space, Which is a very hopeful vision. But, of
course, the rate at which we can do that is constrained by physics, unfortunately, 'cause it's a very hard
problem. Maybe that problem is fundamentally harder than the problem of creating cognition outside of our bodies,
like you said, and then maybe that explains the Fermi paradox. - I mean, security is prevention, detection,
response, I guess, and recovery, right? So normally in our world, we do detection response,
right? I'm not wearing a bulletproof vest. If someone wants to shoot me, they would
shoot me. But what would happen is they would get arrested, and they would get tried,
and they would get thrown in jail. And that detection response hopefully has some back channel towards
future prevention, right? You're not gonna do it 'cause you don't wanna get caught. That, of course, back channel fails with
suicide terrorism. We learned that in 2001. But it is responsive. But if the damage the person does is so great as you
mentioned, you mentioned nuclear weapon, you can mention bio, then we
can't rely on detection response. So there's a long-standing balance
that might have to change. There are some really
unpleasant ways to look at this, and there are hopeful ways to look at
this. It's hard to know what's gonna happen. You know, I worry that we as a
society will be very reactionary and, you know, cause ourselves harm in an ill-fated attempt to get
some near-term security. We'll sort of see how this plays out. - So emotion, like you write about,
talk about, is a part of security. - Emotion's very much a part of security.
It is the part of security that often touches you first. Uh, I'll write that security is both a
feeling and reality. It's actually a very- Overloaded word. Like, what does security
mean? It means all sorts of things, but you can feel secure when
you're not, and you could be secure when you don't feel it, and we know that
in the United States about people's views of the crime rate, which often varies wildly
from what the actual crime rate is. I first encountered this
when a friend of mine, had a baby, and I went to visit
her in the hospital, and it turns out, I didn't know this, that
nowadays you go to the hospital, they put an RFID bracelet on the
baby's wrist. They put a corresponding bracelet on the
mother's wrist, and then when the baby is too far from the
mother, an alarm goes off, right? Obvious security measure
prevents baby snatching from hospitals. So of course, I go home and start researching,
how common is baby snatching from hospitals? And it turns out
it pretty much never happens. But if you think about it, if you
have a new mother with a baby and you need to take that baby away to
do some medical tests or something, you want to reassure that mother
who might be scared about baby snatching. So a little bit of
what I call security theater goes a long way to make the person feel
better, even though it doesn't actually solve for a legitimate threat. - Can you explain security theater? And you're kind of implying that there's
a good side, a usefulness, a practical usefulness, and maybe even an
ethical usefulness to security theater. - I mean, there is, but I came to that late.
Security theater is a term I invented. Probably my greatest contribution-
... to popular culture is the term security theater. And
what I mean by it is like that baby bracelet, security that looks
good, but doesn't do anything. And I coined the term just after September
11th, after the terrorist attacks, when we saw a rise of kinda
dumb security measures. So two I remember is that there were
National Guard troops stationed in airports. They were often on rubber
mats just after security, carrying big guns. Those guns had no
bullets 'cause of course, these are 20-year-olds at airports. Don't give
them guns with bullets. That'd be dumb, right? Total security theater.
But people who are afraid to fly, they might see that
soldier and feel better. Second thing I would see are
ID checks in buildings. So you-- in New York, you walk into a building, they
wanna see your ID. What do they do with it? Nothing. They just look at it. I assure you, every
single terrorist has an ID. Like, it doesn't do anything. It
is security theater. So this is my term when I'm
deriding security measures that we're implementing in
this very fearful aftermath, but that don't actually provide
security. And I used it as a term of derision. But it really was a
few years later, actually when I went to the hospital and saw that
baby monitor, that I realized that sometimes when your feeling
and reality are out of whack, you need to make the feeling
better so it matches reality, and there some security theater can be
valuable. Doesn't do security. It's doing therapy. It's doing psychology. - Well, it's properly
recalibrating your feelings- - It is - ... to match real- - It's properly recalibrating
is a good way to say it. - Yeah. That's fascinating.
But how you do that well is a difficult optimization problem
that perhaps should not be trust-- we shouldn't trust our government to do
that optimization problem, as perhaps, I don't know what your feelings are, but
I'm guessing us taking our shoes at the airport is not an effective
security measure against terrorism. - Uh, it is not. And when I would
write about it, you know, I used to write about the TSA all the time.
Uh, Kip Hawley and I, he was the head of the TSA back then, he
we would have debates I would call security theater. Certainly
taking your shoes off the liquid ban. Remember the liquid ban? Absolutely ridiculous. You know, I think about
it. I'm thinking if I'm going through airport security and I have a gun with
me, and the TSA finds a gun, at the very least, they make my day
miserable, right? They call the FBI, and I spend the entire
day having to explain myself. If I walk through with a bottle
of water, equally dangerous, they take it, they throw it into a bin
with all the other dangerous bottles of water, and let me go through. And what
that means is there's no cost to trying. Like, doing a terrorist plot
with a gun on an airplane is a non-starter. You're
likely to get caught. Doing a terrorist plot
with a bottle of liquid is easy. Like, you try 100 times, and one
time you'll get through, and now you're done, right? Because the
cost of getting it wrong just wasn't great. So the theater
was in the fact that they just prohibited the bottle of water,
but didn't take it seriously when you tried to sneak that bottle in. - And also, of course, it has a
cost on the efficiency of the, um, the secure interaction
in this case, meaning like a regular person going through a TSA, you're
talking about millions, whatever it is, tens of millions of people that are now experiencing
the friction of having to take their shoes off or having to pack in a certain kinda way that
they don't bring the things they actually need on the airplane because the TSA does
not allow it, and that creates friction. And, you know, you could probably make
systems extremely secure by just having infinite friction where nobody can get in. - Right. I mean, and the joke is, in computer
security is that a secure computer is encased in concrete and dropped to
the bottom of the lake. Right? I mean, yes, that is a secure
computer, but it's also a completely unusable computer, and that's always the
tension in security. We want systems to be secure, but they need to be functional.
Right? I mean, I want my house to be secure, but there needs
to be doors and windows. So I put in a door lock, which
is a way to get a door that only I can operate and
others can't. Or maybe I put bars on the window, so I get light
through and air through, but I get no people- through. And we're
always playing this, this balance in security, trying to
figure out how to make it usable, but also making it secure. And
some of it is generational. I mean, my grandmother did not
grow up with locks on her door, and probably found it really annoying
to be forced to carry a metal object and have to stick it in a lock every time I
wanna go into my house. What are you talking about? That's ridiculous. And now it's normal. But, you know, 10
years ago, we would say the same thing about two-factor authentication. What
do you mean I have to go to my phone and get a code off a,
off an SMS or from a, authenticator app? And now it's
normal. So we tend to get acclimated to these security measures,
and what we would refuse to do becomes second nature. Some of airport security is like that. I mean, if you
fly regularly, you know the drill. You know that you're gonna have to take your liquids out, take your
laptop out, take your shoes off, and you're used to it. It's
only when people who don't fly start flying, you realize, like, not
everyone understands what's going on. - Uh, since you mentioned it real
quick two-factor authentication, is there, which aspects of modern
security that we all interact with, and even privacy stuff, cookies, that bothers you or you think
is a good idea or a bad idea? So, like, two-factor authentication,
good idea, security theater, bad idea, and what about cookies in terms
of privacy and all this kinda stuff? - Two-factor authentication is a
great idea. I mean, so the basic problem we have is that people are terrible
at choosing and remembering passwords. And, you know, we saw this- - Password one, two, three - ... you know, we saw this
through the decades, that computers can do password
guessing, where they just try every possible password, and
as computers got faster, they were able to guess more and more complex
passwords. Maybe about 10 years ago, the password complexity the average
person could remember and the password complexity the average computer
could guess, the lines crossed. So basically, you cannot remember passwords that are good enough to
stop modern computers. A bunch of caveats there, we'll get
to them in a second, which means passwords are no longer good
enough. Now, we're doing a lot to replace passwords, so two-factor's one way to do that, and if you
notice some websites, they don't even bother asking you for a password. They just say, "I'm
gonna send you an email, type this number in." And that is a real-time interaction that is more secure 'cause it
defaults to the security of your email account and your
phone, right, your object. Uh, there are authenticator apps which do the same thing,
go to the app and look at the code and type it in, sort of a real-time way to either augment or replace passwords. Passwords
are static. If I lose it, it's gone forever, but these tokens
are one-time. They're either unique for the moment, or they change
every minute. They're much more robust ways of doing authentication.
Lately you'll see passkey, right, where the computer
remembers the credential, and it's using the fact that you
can log into the computer as a security mechanism. I have
long recommended a password wallet Password Safe is mine,
there are others, which, where you can get a very large, complex,
random password and store it in this secure database, and then that
becomes the single thing you have to secure, and you can protect all your
other passwords that way. Few things, caveats here. Not all
systems you can do brute force passwords check. So for example,
if you log into your bank and you get the password wrong a dozen
times, your account will lock up, and you probably have to go to the
branch and get it unlocked. So that's to prevent someone from guessing every
possible password until they get it right. Right? They get 10 wrong
guesses, and they're done. Your phone doesn't lock up, it slows down. So if
you type the wrong PIN in a dozen times, now it might take a minute before you type
another PIN in, which basically means someone who has your phone trying to guess the PIN, it'll take them a lot longer than
trying every possible PIN quickly. - Yeah, but of course, all
those things are the ideal form of security. The actual implementation,
like with the bank and so on, it just seems like everybody
tries to implement their own version of this
two-factor authentication thing or their own version of any kind of standard, and it's the silly stuff
around it that create a lot of friction and bad experiences and mess and- - Right. And that's the same with so many
systems, right? We get the core right, but the stuff around it gets messed up.
We're doing better. Google Authenticator is standard, and if you're gonna use
it, use it in the standard way and that works, and Google made it good,
and they promulgated it out there. I guess password rules are different
everywhere. That's super annoying. We should fix that. - One of my favorite things on the internet is when I'll use LastPass. I'll generate,
like, a 20-letter password or whatever, and it'll say, "The maximum
length of the password is 16." - Like, why is there a maximum? I know, like, what
are you doing? Or you can't use this special character, you have to use
that special character. I- - Yeah, exactly. - Unique password worlds are annoying 'cause-
... I try to tell people, "Here's what you should do," and they go to a
website, "Well, I can't do that." So you always got to remember a few passwords
that are high secure, maybe to your password wallet, maybe to something that's so secure
you don't wanna put it in your password wallet, and there are two basic techniques
to do that. There is the XKCD technique- ... and there's
the Schneier technique. The XKCD technique is to pick four words and string them
together. I think the cartoon had horse something battery
staple, right? And you can remember four words, you type
them in, and that is secure. I'm not crazy about that.
What I like is a sentence, that you remember a
sentence, a phrase, and it's the first letter of each
word with maybe some changes, maybe some punctuation, and
that's very random. So it could be here's a sentence that you have to remember.
So H-I-A, but the A is an at sign, S-T-T-H-T-R, period, and
maybe I'll put three periods. So I've just invented a
password that can't be cracked, and everybody watching, listening,
don't use that one. Like I've said it out loud. Do your own sentence.
It's probably best if it's a sentence that is slightly risque that
you don't wanna write down 'cause you're embarrassed. You're more likely to remember it, and you're
less likely to write it down. But come up with a sentence and then a
production rule from the sentence to the password. So that's my mechanism. - What about cookies? As a privacy
advocate, how do you feel about cookies? - Let's talk about cookies.
Cookies have an honorable past. So the problem with the web
is that it's stateless, and by that I mean when
you enter in a URL, you get a page. You enter in another
URL, you get another page. The two pages have nothing to do with each other. The
website has no idea you're the same person. It's just giving you web pages based on
your URLs. And if you think about that, internet shopping becomes impossible
'cause they can't have a shopping cart that persists. You
can't have, I don't know, preferences for your news site that
persist, and that everything is atomic and nothing goes across the session.
So early days of the web, someone invents a cookie, and a cookie is
just a random string of numbers, and the idea is that when
you go to the shopping site, you're given the page and this random
string of numbers, and what you do is the next time you send a
request to that site, you give back that random string of numbers.
So now the site can say, "Oh, look, it's the same person as last time. This is their
shopping cart. These are their preferences. They're looking at the size and the color and
delivery." I'm just making this stuff up, right? So cookies enable
persistence over web interactions. That's all fine, but cookies have
become unique identifiers of people, and largely that was okay when the web was atomic and this
website was that website, and another website was a different website, and
they didn't interact with each other. But at the same time,
companies like Google are inventing embedded ads, right? So ads that follow you around from website
to website because the website has a blank empty box, and it sells the
right to put an ad in that box, and Google buys that right,
and in that box, in that code could be a different cookie. So now
there is a cookie that Google can use to identify you as you go
from website to website. So it was a fine idea that was abused for internet-wide surveillance
by these large companies that did internet advertising, that
wanted to advertise to the person rather than around the things
the person was seeing. - So at which point does that go into the
land of abuse of power? So that's mass- ... surveillance, but, you know, there's
gradations of mass surveillance, right? - So if you think about it, advertising used to
be based on the place the advertising happened, so a particular television show, particular
magazine, particular intersection. Advertisers would put their
advertisements in places where they thought people who were interested in
their product were likely to be. So if you had, oh, hunting equipment, you'd put it
in a hunting magazine. If you had literary stuff, you'd put it in The New Yorker.
This television show was viewed by young people, this television show by old
people, right? So advertising was based on where it was being advertised. Internet advertisers flips that,
that advertising is not based on the place, but based on the person.
So because of surveillance, the advertisers know where
you go, and they put the ad where you're gonna be. So think
of it like a billboard that's programmed to recognize
your face and then show you an ad tailored to you. Sure, that's
been done in movies. I think it was done in Minority Report, right?
That you can imagine ads tailored to the person in the real
world. That's easy on the internet. So that's when internet advertising changes
to become surveillance-based, to become, uh, "I need to know everything about you,"
because I'm not just relying on the fact that you subscribe to this magazine. I'm
relying on everything about you to tailor an ad directly to you because
I can sell that for more money, right? You are a more
valuable ad target the more I know about you, and there's
an entire real-time auction system. You go to a
website, and that little box which is gonna show an ad
is auctioned off in real time to people who want to show you an ad. - So I know you have mixed feelings about cryptocurrency, but it's
worth at least asking on, um, from the cryptography side if you have
concerns about the recent acceleration of cracking different encryptions of, of whether Bitcoin can withstand
this rate of acceleration. - You know, Bitcoin uses
256-bit elliptic curve cryptography. It's not the same
curve that everyone else uses. The designer chose a unique
curve, but it's no larger. - Yeah, it's secp256k1. - Yeah. It's on the edge, right?
I mean were I designing that system, I would not use that curve
today. Were I able to upgrade that to a larger curve, I would do so
immediately. Remember the rule, we wanna do the upgrades before it's an
emergency. So I would and, you know, it, it is on the edge. Maybe
it'll stand, maybe it won't. - I think there's paths for migration,
but the people who own the coins have to take deliberate
action. The concern is somebody like Satoshi, there's a large number of Bitcoins
that if you don't upgrade the system, then somebody could sign that,
basically spend his money. - Yeah, there's enormous number of Bitcoins
that have never been transacted. A surprisingly high percentage of
that cryptocurrency is dormant and we think is unable to be moved. But you're right, that if it
suddenly becomes easy to forge transactions, it's easy to
steal that dormant currency unless you upgrade, right? Unless
you can require a larger key size. I presumably they'll find a way. I mean,
there's just too much value in that to let it die. - What's your view in general on
the future of money? Is there security issues associated with
money? 'Cause that's probably the financial system is the thing to be attacking if you're, if you
have financial interests. - It's where the money is. - It's where the money is. - Um, I mean, certainly it all
runs on computers. I mean, money is basically numbers in a
database, which is kinda weird. Like, you spend your whole life trying
to save up for retirement, and what you get is the number six in a column
versus a number four, and you're happy. Like, why is that a thing? Which
shows you how much of a collective hallucination money is,
but it's also real. Uh, the banking system is really
good, not just at security, but at reliability. I mean,
they're used to things going down, having to unwind transactions,
figure it out. My hope is that they are singularly able to deal
with this new world. I think there is worry that,
you know, we'll lose things, but I don't think it's a big
worry. I mean, I know the UK government, the Canadian government
have told people to keep cash at home. I kinda think that's silly. I don't do
it. Like, I'm not worried about that. - So what we've been talking about, uh, cryptographic vulnerabilities,
we've been talking about software vulnerabilities. What
vulnerabilities are there in us humans, in our human brains,
in our human societies, in the institutions we've built as
a collective intelligence? - So there's two separate threads
there. The first is people, and you think about social engineering, right?
Getting you to divulge your password, getting you to click a link that
you shouldn't, right? Those are cyberattacks, but they're
cyberattacks against people, right? Against the part of us that's
hardest to patch, which is ourselves. You think about what we call pig butchering
attacks, where someone befriends you on the internet and eventually convinces you to invest money
in something, which basically means they steal it, right? Those are
social engineering attacks. We spend a lot of time thinking about
those. Humans are the weakest link, and protecting
against either malicious or just forgetful and sloppy humans
turns out to be very, very hard. I mentioned Rob Joyce of
the NSA saying that they do credential stealing more than zero days,
right? They actively target people more than computers because it's easier
and leaves less of a trace. So people are, are a weak link and something we think about
a lot because security involves people. The other half of your question, which
I actually think is fascinating, is thinking about the security of our
social, political, and economic systems. - The systems, yeah. - Yeah. So I did a whole book on
this, and basically what I'm doing is I'm trying to take
cybersecurity thinking and applying it to other types of code. So the tax code, for example,
it's not computer code, but it's code, right? It's a series of algorithms.
There are inputs, there are outputs, there are the money you made, the tax you owe,
and you can run those algorithms, and that code has vulnerabilities. We call them tax loopholes. It has
exploits. We call them tax avoidance strategies. It
has hackers. We call them accountants. We call them attorneys. And
right, it turns out all our thinking about computer code and vulnerabilities
and patching and hackers applies to the tax code,
applies to any system of rules and regulations, applies to the
rules of sports, applies to everything, right? So the
filibuster is a hack. It was invented actually in ancient Rome.
So Cato the Younger he is a senator, and he realizes, looks
around, like the rules say all debate must be completed by sundown. So he thinks, he says, "Look,
if I never stop talking, we'll never get anything done 'cause
sundown happens, then we'll close," right? Gerrymandering
was a hack invented in Massachusetts. And see, these are
all hacks of the rules, things that follow the rules but subvert their
intent. Sports is full of hacks. So curving your hockey stick is
a hack. We know the person who invented that. You curve your hockey
stick, the puck goes much faster, the game changes. Sometime in the 1970s,
that's my favorite story, someone shows up on a Formula One race track with
a six-wheeled car. And everyone says, "You can't have a six-wheeled
car." And the team pulls out the rule book and says, "Show me. Where does it say that a car
has to have four wheels?" And it turns out the rule book was silent
on the number of wheels of a car. Now, that was patched, right? So now you
go to the Formula One race rule book, and it does say that a car can have no more
than four or no less than, so don't get any ideas, four wheels, right?
Hockey, they have changed the rules about curving their hockey
stick multiple times as trying to balance offense and defense in that sport. - It's fascinating to think about. The
loopholes can be ridiculous. In sport, for example, this pretty stable
loophole in soccer, for example, It seems like the soccer players have
figured out that if they dive, if they exaggerate the foul that's committed, they're more likely to get called.
So that's several other sports do that, basketball. Some
sports, if you exaggerate how much you're hurt, you're going to
be more likely to succeed, and that has this unintended consequence
of just ridiculously overacting. Which, so you have, that's a famous thing with
soccer players. They'll do- you know, they'll get touched, and they fall, and they, you
know, as if everything in their body is broken. And it's sad and
hilarious at the same time. They try to penalize that loophole,
but it's very difficult to find that right balance because
you still want to punish actual aggressive violent
behavior on the pitch. So it's fascinating that these loopholes
kind of emerge, and when they're ridiculous, it's most clearly visible that loopholes are present in any system,
any rule system they emerge. - And they're harder to patch, right? Microsoft
can just patch a vulnerability, right? They could issue 1,500 patches in a
month because they're in charge, right? A sport has a governing
body that if they see a violation, they can try to fix it.
It's harder with things like the tax code. It's harder with laws. If you
think about the carried interest loophole, this is the loophole in the
United States, been around for decades, and allows certain kind of investors
to get favorable tax treatment. It's a loophole we've known about, and we've
been unable to patch it because there's a constituency, there's
a lobby keeping that loophole. There's never a lobby for keeping
a Windows vulnerability open. The double Dutch Irish
sandwich, it's another famous tax loophole. This is the loophole that
companies like Apple and Google use to avoid paying taxes for many years, and it
involves the interaction of US law, Dutch law, Irish law, and an offshore
tax haven. Now, a human found that. Let's think about AI here,
right? We can imagine feeding the entire US tax
code or the entire world's tax codes into an AI and say, "Find the vulnerabilities. You can find them
in computer code. Find them here." How many vulnerabilities will
it find? One, ten, a hundred, a thousand? We don't know. Just two weeks
ago, I saw a researcher in the UK who is feeding the tax code into Lean. So
Lean is that mathematical proof language, and what he's doing, he's doing
this. Like, this is my worst nightmare, and it's awesomely cool
at the same time. He is feeding tax code of the US, of EU countries into this proof system,
trying to prove it's correct, prove it's complete, finding loopholes.
So this turns out to be possible. And, you know, I'm not worried
that you or I are gonna do this. It's the big investment banks. I find a
tax loophole, what, I save a few thousand dollars. That's exciting.
Big bank finds it, they save billions for their clients.
This kind of vulnerability finding at AI speed and scale in these
economic systems could destabilize taxation,
and patching it is hard. - So that, then the same kind of dynamic
applies, attacker and defender. The folks who develop, design, and
run the tax system need to then patch the loopholes. - But patching loopholes often requires
passing a law, and we know how hard that is. That once a loophole
appears and people taking advantage of it, because remember,
a loophole is technically legal, but violates the spirit, right? So the law says I could do this. You
just didn't intend it, and you don't like it. But too bad, fix the law. But now
I'm making so much money, I'm gonna, right, give campaign
contributions to ensure there is a lobbying body not wanting to
close the loophole. That's the carried interest loophole problem. The thing
I think about a lot right now, the thing that's relatively new, is the
relationship between money and power and the way money can be
used to affect policy, which can create more
money, and that flywheel that is mostly US money
in politics and income inequality, that is self-perpetuating.
Now, we've been here before. This isn't unique in our country,
but getting out of it is hard because the mechanisms to get
out of it are subverted by the very problem we want to
solve. I think about that a lot. System design in politics is really
hard because there's just so many- people in ways to subvert these systems, and so much is riding on
subverting the systems. - I mean, you've written quite a
bit about this and most recently about politics, about government. What... How do you see the future
of where we're headed, how we can make for a better democracy,
for better political systems? - I think about that a lot. I think about
democracy, because democracy is, in my view, an information system,
right? It's a way we take our individual preferences and
turn them into a group output, right? It's how we figure out what to do, and it is one that we believe is fair. I
mean, we could have a system where, like, the king gets to decide, which is also
a way to figure out, like, what we do as a group based on what we all think,
but only one person's opinion matters. Or it could be the oligarchs who decide or the
money who decides. We have a system where everyone gets to vote, and it's got lots of issues. We can complain
about how it works. That's basically, uh, the system of democracy. And, right,
modern technology is fraying a bunch of it. We can talk about misinformation.
We can talk about money and politics, all the ways that the system
is anti-democratic. We talk about the filibuster, gerrymandering, or
the Electoral College, right? All these systems that are kinda failing.
The update system is failing, so most constitutions in the world
are updated all the time. United States, we don't. Our mechanism
for repairing our system is itself broken, and we don't have
a repair mechanism for the repair mechanism, so we're kinda stuck. Uh, I think about, you know,
very broadly, and this is, this is back in sort of theoretical land,
the modern constitutional democracy is the best form of government
mid-1700s technology can invent, right? Because travel and communications
are hard. We need to pick all, one of us to go all the way over
there and pass laws in our name. Now, travel and communications are easy now. We don't
have to do it that way. We can pick another way. It's also a system, well, both democracy and
capitalism, I've been talking about them, like, together, that leverages
conflict to solve problems. Right? Both of those systems rely on competition to figure
out what the answer should be, and that made sense in the mid-1700s
because cooperation was expensive and competition was cheap. Fast-forward
to today, and cooperation is way cheaper, right? Technology's enabling levels of
cooperation we've never seen before, and competition is extraordinarily expensive.
Think of the billions spent in the last US election, like, and that was just
billions wasted to figure out who gets to decide. It wasn't
even to decide anything. And I wonder, I mean, thinking
about your alien coming down, how they would invent a democracy for the information age, right? I mean,
it's not... This isn't a capitalism versus communism debate. This is a what is
the thing that makes sense in this world? Like, it would-- Would it have voting in the same way?
I mean, voting's kinda weird, right? I am a very complex
individual with all sorts of wants and desires and trade-offs,
and the policy space is equally complex with all sorts of trade-offs
and things we can do, but I can't affect the policy space. So my complex
preferences have to get shrunk down to two or three bits, who do I
vote for, and then they expand it out again. That's, like,
woefully inefficient. Like, can I imagine, and I'm not... Now
we're just making this up. A society where everybody has a personal
avatar trained on their political preferences, and 100 million avatars go into
a virtual congressional hall and debate directly and then decide
directly. Would that be good? Maybe. Right? Do we want to vote
once a week instead of once every couple of years? We can
do that. Is that a better idea? You know, how can we reimagine
how these systems would work? Now, getting from here to there I think
is impossible. I mean, we can't even reform the Electoral College. We can't even get
rid of gerrymandering. We can't even do simple things, multi-member districts, you know,
all these reforms that have been talked about for years and decades. - But you can imagine political
systems that move faster? - You can imagine that, and also if you can
think of a, like a, of a new country appears. I mean, there, the problem with a lot of
these systems, and whether it's the tax code or politics, is that people are
invested in the way they work now, right? We have developed our retirement plans based on the economics of
today. We developed politics. We developed our tax strategies based on
the rules, whether they're good or bad, and make any changes,
and they hurt somebody, right? Way different than
if you're Microsoft, or at least you don't care that it hurts the
cyber criminals when you patch the vulnerability. That because these systems are embedded
in society at this great level where the answers matter and there is a democracy that
decides what the answer should be, that it's just not as easy, right? If you
were a dictatorship, then you just fix it, but that has its own problems. - Yeah, the difficult thing
with complex systems, especially ones that include such complex
organisms as human beings, is it's very difficult to predict
how the ideals of the system actually manifest themselves, all the
unintended consequences, but it's worth trying, right? - Also, because it's hard to predict, we need
to be agile. I mean, it gets back to agility. - Right. Agility is essential. - Like, we're never gonna predict everything.
But how can we recover, repair, improve when we see there's a problem?
And I think that's inherent, especially with technology, 'cause
technology just changes so many things. You'll never be able to get the answer and say, "Here's the
answer. We're done. Now we're gonna do something else." Whatever we come up with is gonna
require constant monitoring and vigilance and update. So we need a
system that can self-heal, and this mean, right, we're back to software,
right, the self-healing computer network. I mean, how do we build
these systems so that they maintain homeostasis in the face of all of these, whether they're accidental,
environmental, or malicious human perturbations? - What kind of stuff do you hope to see?
You know, there's an in a couple years, an election coming up
in the United States. In which direction do you hope it gets
nudged from a technological perspective? Like, how do we integrate AI? Any of this kind of ideas that you're
talking about into the, into our very slow-moving political
system and very divided political system? - I like to see technologies that distribute
power rather than concentrate power. I think the more that a tech will raise the average power of the
individual, the better it is. The more it raises the power of the
already powerful, the worse it is. And in AI, I think we
see both examples of it. So I don't know. Let's think about AI in the
legal profession. There's an enormous number of startups because there's so much
money in lawsuits. There are AIs that search legal precedent. There
are AIs that help write briefs. There's an AI system that analyzes
juror facial expressions to see when they're paying attention, right?
These are all tools that will be integrated into the legal profession. To the
extent they make the best attorneys even better, they increase the power differential, and that's bad. To the
extent they make the average attorney better, they decrease the differential, and that's
good, like more access to justice. And that's, I think it's played out
differently in every field, law, medicine. I know in
customer service agents, AI works the other way, that
it tends to make the average customer service agent better and doesn't do
much for the best. In programming, it tends to make the best programmers even better
and only raises the average programmer a little bit. I think that changes. So I
wanna see policies that distribute AI power and don't concentrate it. So whether it is reducing the
power of the AI tech monopolies, whether it is ensuring access to
the technology for everybody, all different policies
that allow everyone to to get the fruits of this transformative
technology rather than have it just go to a few. - How worried are you in general
about backdoors in software? - And so a backdoor, this just have two
different definitions that people will use. A backdoor is one of these vulnerabilities that someone knows about and is exploiting.
Now, those are naturally occurring, right? There was a mistake when the software
was being written, and there's a vulnerability. It can be used to break into the system,
and someone has it, and that's a backdoor. To me, a backdoor is
something deliberately added. So we can imagine the NSA going
to a company and saying, "Hey, you know, here's a secret order. We want
you to put a backdoor in this system," or China going to one of its companies and
saying the same thing, right? "We're in charge. You're not. Here are the rules.
Need you to put a backdoor in this system." And a backdoor will allow
someone who knows about it to break in. Everyone else thinks it's
secure, but the person who has the backdoor knows how to break in.
Another way a backdoor might happen is there might be a rogue employee at a company. So a few years ago, there
are two Twitter employees charged with spying for Saudi Arabia, and
you can imagine if they're programmers, they could maybe slip a backdoor
into the code that they're working on at behest of their government. So this is bad, right? I mean, this
is like the definition of bad. It's a vulnerability added into
a system deliberately to benefit some actor. It is bad
because, one, it makes the systems insecure, and two, it's fragile. Like, why do you think
you're the only one who knows about this, who's gonna discover this? So, you know, China puts a backdoor
in a system or the NSA does, someone else is gonna learn about it.
Someone else is gonna figure it out, and now you've made a vulnerability that
others can exploit. The goal is if you're writing a
backdoor, you can make it subtle, right? You can make
it such that nobody else will find it. So I'll give
a couple of examples. We know how to put backdoors in
silicon, in hardware. We know how to do it in a way that
is non-discoverable. We know that a silicon fab can throw an extra layer into the chip, not
tell anybody, and there's a backdoor known by the person who
put it in and not known by the people whom are getting
delivery of the chip. So there's a fear that that kind
of backdoor is in hardware. - So backdoor, in general, gives you the
power to, if you know the code, if you know something, you can get access, you can
get private information, you can get- - Or you could turn things off. Remember the
panic against Huawei network equipment, right? The panic was about eavesdropping,
but really was about backdoors, right? Does China have a backdoor
in this network equipment where in the event of
hostilities, diplomatic something, they can turn it
off? They can send a code into the switch, and it shuts down,
right? That's a real risk. You know, right now
Canada is worried about that- For the fighter jets that it's
contracted to buy from the United States. Is there a backdoor in this airplane where the US can shut it down,
can reduce its performance? And those are real risks. There's
also possibly backdoors in software and in cryptography. So we had a
backdoor issue, oh, I don't know, 15 years ago. It's a random number generator
called Dual_EC_PRNG. That's a mouthful, but that was an NSA-developed random
number generator that made it into a NIST federal standard.
It involves elliptic curves, and it has a bunch of parameters that
no one knows where they came from, right? The NSA invented them, and
cryptographers proved that it was possible to put a backdoor in there such that the NSA, who knew the secret, would
be able to predict the random sequence. That has all sorts of
security implications. Now, we can't prove there is a backdoor, but
we can't prove there isn't, which makes it very suspicious. - And there was... I mean, there's
a lot of examples of, but famously, there's a backdoor in XZ.
Somebody slipped a backdoor into this small compression library that
is used across Linux, and that seemed to involve a pretty sophisticated
social engineering effort. - Yeah, that was befriending
a lone developer. We've seen backdoors in Juniper firewalls.
We've seen backdoors in Cisco routers. There's a great story of a backdoor that
almost, but didn't, get into Linux. And, like, we don't know who's putting
these in. We don't know what country. We don't know if it's a
criminal organization. We just find them and get rid
of them when we find them. - I mean, how many backdoors
do you think are out there? - We have no idea. I mean, it's like how
many vulnerabilities are out there? I think we'll learn. I think AI will
find these sorts of things, and we're gonna learn a lot about the
history of computing, but we don't know. - How hard is it to take down
the internet, do you think? - I think what we've learned is the internet's
surprisingly resilient. You know, we've seen a bunch of examples of
pieces of the internet go down, of key protocols go down, of massive problems, and yet it stays up. Now, the internet
really just barely works. It, it's held together by twine and
tape, but it is held together. - Is that surprising to you? Like,
just looking from the '90s- - It's totally surprising. Like, why
does this work? No one has any idea. My guess is if you really wanted to and
were sufficiently resourced, you could. Probably not for that long, but you
could. That's my guess. I don't know. - It feels like the more vulnerable aspect of
the internet is more like the power grid, the stuff that's underneath it
versus the networking layer. - Right. But remember, the internet is really
good at dealing with hardware damage. I mean, that's the point. The internet was built
to survive nuclear war, right? The internet was built to deal with hardware
outages. So the power goes out here, the internet just routes around
that problem. If you wanna take down the internet as a whole, it's software,
'cause it's the same software everywhere. - You've written quite a bit about
hacking. What's the most beautiful hack? - Yeah, I mean, good hacks are
brilliant. Good hacks are simple. Good hacks are almost like judo, right?
They subvert the power of the system to do something else. In computers,
they're all complex. Out in the real world, you know,
when you see something like, The filibuster, when you see- Right? Like- ... hacks where, you know, this country
wants to eradicate rats, so it's gonna pay a bounty for rat tails, and then people
think, "Well, I'm just gonna breed rats. That's way easier."
Right? Those are the clever- ... hacks because they're
people who just wanna survive, right? You go to countries where,
you know, cheating the tax person is a national hobby, and there is a
great hack. I will talk about one. This is something-- I do this in my class
when I talk about security countermeasures. So sometimes you'll see a sign in a store in front of the register, and it'll say, "Your
purchase free if you don't get a receipt." Now, that is a security measure, and it's a super interesting one.
So way back in the early days of commerce, only the owner of the store would
handle the money, right? Employees not allowed to. And in fact, an early cash register was
a box, was a locked box that only the owner had the key to. As stores get more
complicated, employee's gonna operate the register, but the employer needs to watch
the employee 'cause the employee can just steal from the cash box. Early
registers just had a bell that would ring when the drawer was open, so the
owner can look over and see what the employee was doing. Then someone invents
the register tape, right? The audit trail of what happened
at the cash register, and the idea is that every time
the drawer is open, the tape knows what the purchase was, what the
change is, and you can do a tally at the end. How much was in the drawer at the beginning
of the day? How much was at the end of the day? And if you worked at a fast food restaurant, you
know that any discrepancy might be docked from your pay at the end of the day, right? So
that's all to prevent employee theft. So now if you're an employee who
wants to steal, you need to get a transaction off the register,
right? So someone walks up, "I wanna buy this thing.
Here's $20." "Fine, go." "I put that in my pocket."
So now the security countermeasure is to make sure
things stay on the register, on the tape. So the employer could
stand there and watch the employee, but that's stupid 'cause the whole point is
to have the employer go someplace else. But there's one person involved in this transaction
who doesn't care at all what happens, and that's the customer. Customer just wants
to buy the thing they bought. But by putting a sign up on the register that says, "Your purchase free
if you don't get a receipt," the employer is hiring the
customer as a guard. - That's brilliant. Yeah. - So the customer is now watching the employee
to make sure they get a receipt. There are other ways to do this. There's
a country, I think it's Taiwan, where your receipt is also
an entry into a lottery. So now everybody wants their receipt
'cause it's a lottery ticket. So those are really clever
hacks to hire the customer as the guard of the
employee for the employer. - Yeah, these kind of emergent little,
like, social technologies, right, that make that keep everybody
honest. That's fascinating. That's fascinating. Unintended. - Totally unintended. I think the world's
full of these because people are looking for advantage. I mean, that's
what life is. We're always looking for an advantage and people don't wanna be
taken advantage of. So how do we build systems that enforce this fairness? - Yeah, without a centralized supervising
authority, it's just kind of on the local scale enforce the fairness. - And this is always a back and
forth, right? This is always attacker versus defender.
It's always an arms race. - So we've been talking from multiple
directions about both exciting and scary world that we're going into here in
the upcoming year. What advice do you have to young folks you teach about
how to take on this world, how to have maybe how to choose their
career path? That's one. So in computer science and
security, in AI, and also how to, Outside of career, just how to
live a life they can be proud of. - Yeah, I think it's hard. I think things
are changing so much and so fast, it's hard to give advice that sustains. Remember when prompt engineer was a job
description? For like a period of six months. It appears as a job description, it's
there and people are hiring it, and then suddenly it disappears and no
more. And how do you plan a career in a world where jobs appear and disappear within a few months?
I think, you know, people have to be agile. I mean, I think
the skill right now is to be able to adapt 'cause changes
are happening so fast. What does a programmer look like last year
versus this year, let alone this year versus next year, versus in four years or
eight years when you've completed your degree? We have no idea. Like, we
know they'll be there. We know software's gonna be a thing. We don't
know what it's gonna look like. So when people come to me and ask
advice, and I do get asked a lot, I say, you know, on the one hand,
you have to in some ways not look, like pursue the thing you wanna do
because that's gonna make you happy and you'll figure out a way. And second
is to take all of the creativity and agileness and all the experience
you've had with new technologies growing up, 'cause you've grown up in the
middle of massive technological changes, and just know that's gonna
continue and get worse, and learn to ride that,
learn to enjoy that. experiment. You know, I know a
lot of people who are anti-AI, and I know people who say, you know,
"I know about AI because I tried a chatbot once in 2023." You've gotta
keep using the technologies. You have to know what they can do. You have to
have experience with them. You have to be knowledgeable about them. They're
gonna change everything, and you want to be able to ride the wave instead
of being left behind by it. Easy to say, hard to do, and I think
it's gonna be a really volatile time, but that's the advice I give.
It's the best I've got. - Yeah, and it's clear that this AI revolution
is going to reconfigure the different loopholes of our society. - It changes equilibria. That's
what it does. All these balances we're used to. I
mean, the balance between submitting and accepting in academic
papers or poetry journals, I mean, all the tools that we had to
balance that now no longer work. Representatives getting letters
to their constituents is all imbalanced. Applying for jobs, in everything, it's just changing
as some things get easier and some things get harder, and we need
to really find new balances, but things are still changing, so any
new balance we find is only temporary 'cause things are still changing. Question
really is, when is this gonna calm down? Is it gonna calm down in a
year? In a few years? In never? I mean, those are our
options, and we don't know. - What do you think is the wildest thing
you'll see next year in terms of in the space of security? Progress on RSA? - I think we are gonna see
advances in cryptography. I think they will definitely eat at
our public key systems. I think we're gonna see a lot more sophisticated
cyber attacks. We're already seeing incredibly sophisticated cyber attacks
because of AI. The Binance attack by North Korea is a good example of that, where they're
stringing together a bunch of vulnerabilities and then moving the money at computer
speeds and laundering it. It was a really impressive operation. But I think
we're gonna see equally impressive defenses. I mean, defending
at computer speeds will change everything, so I think, you
know, that's gonna happen as well. I mean, there is that time
mismatch, right? I mean, always the criminals, the dissidents, the lower class can use a new technology
faster 'cause they don't have any bureaucracy, right? Governments,
corporations, products, it's all slower. But once it kicks in,
I think it works better. So I think we'll see a lot of volatility there. - So do you think the fundamental dynamics, the cat
and mouse game of security will stay the same? - I think that's human. I mean, I,
it... Who has the upper hand changes, but the offense versus defense, not
something that's changeable. I mean, that is just so fundamentally human. - On the topic of AI As compared to humans, I think you
mentioned there's four different ways that AI can supersede the capabilities
of humans early on in the conversation. I was wondering if you
can lay out the four. - Right. So I think of it as
speed, scale, scope, and sophistication. Now, an AI doesn't
have to be better than people, but just better in one of those
ways. So take speed. I am actually way better at identifying
spam email than a computer is. But if I get a million emails a second, doesn't
matter how good I am. We're gonna use the computer because it's faster. Scale. 2016 Russia hires a bunch of
people to create propaganda for a US election. It is better
propaganda than AIs can create. But AIs can create it at a
scale that humans can't. It could have 100,000 chatbots in
different rooms talking. So the scale makes AI superior. Uh, scope is another example. And I
think about mathematics there. A lot of the mathematical results
come from the fact that the AI is taking this area of mathematics and
applying it to that area of mathematics. Now, a human could do that, as long
as we had a human that knew both. But the scale of the AI's knowledge
is that it knows all the areas of mathematics and can put
each pair of them together, which makes them superior. And the last
is sophistication. And by that I don't mean the AI is smarter. I mean
that it can work with more variables at once. Think of the AI playing
chess or Go or doing protein folding. It's being able to solve a more complex
problem because of larger working memory. So those are the four, speed, scale,
scope, and sophistication. And when I see an AI improving in
one of those dimensions, I always look at what happens
when it exceeds the capabilities of people. And I think that's the world
we're moving into, where AIs will do those things better than people. - Nevertheless, as a limited human
myself talking to another human, it feels to me that humans are extremely special, and maybe it's a difficult
thing to articulate, but there's some, Eternal wisdom to us humans, wisdom in our compassion towards
each other, wisdom about the way we interact with the
world and reason about the world, Having a deep understanding of the
importance of our world that perhaps the mechanization that AI does, the automation
of everything, of collecting all the different variables, understanding
can sometimes lose in the way that the mathematization of the world
can lose. So what do you think is special about us humans? - I think it has to do with the way we
interact with each other, that we are a social species. We've
evolved to live in groups, to support each other, to survive or fail as social units, and that really
colors everything about us in a way that I think can be mimicked,
but not truly replicated. Now, maybe when you see AIs instantiated in
bodies, when they have a physicality, they can be in the world in that same way. But as long as they're the sort of
disembodied language and thought, I think it loses a lot of that humanity that makes us human,
but, like, that makes us alive, right? That makes us primates or mammals. I'm not sure how
far down it goes. But that, to me, is the specialness.
You mentioned meaning, right? I mean, fact that we need to find
meaning in things, the fact that understanding is not just a way
to survive, but a way to thrive. When I think about, like, Maslow's hierarchy
of needs or, you know, some of the, some of the higher needs
are inherently human. And even though AIs are trained on us,
right, they replicate our language, they act very human because all
of their training is human, they do lack that socialness,
and I think the answer is a hole in their training
data. So we think about AI training data. They are trained
on the best of us, academic papers, fine literature, the best
of humanity's writing. They're also trained on Reddit and 4chan. - Wait, what are you saying? - Well, but look at what's missing. What's
missing is every single face-to-face human interaction that happens in
the world, us at our most human with somebody face-to-face talking.
AIs have no visibility into that, and I think that hole shows. - And it's hard to articulate into words
where, how that manifests itself? - It's really hard because
AIs are fantastic mimics. They can mimic us like nobody's business. - Boy, I think humans are gonna make
it. I know there's a lot of s- - I'm on team human - ... security threats that we're facing
of all different kinds, and many of them you've articulated
brilliantly throughout your life and there's going to be new
interesting ones, and nevertheless, I have faith in us humans. It's a huge honor that you would talk
with me today. Thank you so much for your work, for writing a, a legendary book and many more after.
Thank you for everything you've done for cryptography, for security, for computer
science, for our world, and thank you for talking, hey, Bruce. - Thanks for having me. - Thanks for listening to this conversation with
Bruce Schneier. To support this podcast, please check out our sponsors in the description,
where you can also find links to contact me, ask questions, give feedback,
and so on. And now, let me leave you with some words from
Diffie and Hellman in their classic 1976 paper that introduced
public key cryptography to the world. Quote, "We stand today on the
brink of a revolution in cryptography." And I can say the same thing
about today, at the end of 2026, looking into 2027, that we once again,
friends, stand today on the brink of a revolution in cryptography. Thank you for
listening. I hope to see you next time.
