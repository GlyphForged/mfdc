# Mostly Functional — It works, más o menos.

Third time's the charm? NoFoxTuGiv made it so I couldn't be hired, GlyphForged
is apparently confusing, so let's try this again. Gave it a bit of thought, and
decided on a brand name I could stand by that won't get me flagged for using
naughty language.

Mostly Functional. Even comes with a tagline: "It works, más o menos.". I dig
it. Pay some respect to my heritage in the tagline, and still plays some tongue
in cheek self deprecating humor. As has become my style, this will be my initial
design notes and a devlog, because it's the best way I've found to make myself
write this rather than pass the job off to a clanker.

## The Sketch

- Go + HTML. Keep it simple, stupid.
- Host my games, my projects, my code snippets, and my ramblings. But really
this time.
- CRUD for the ramblings, hell, CRUD for the posts.
- HTMX for any dynamic shit. Maybe shoehorn in a bit of dynamic shit so we have
  to learn HTMX.
- Not letting JavaScript anywhere near my server.
- JSDoc for our JS. Feels like a sane spot between JavaScript and TypeScript.
- Pure modern CSS. It can do some fun shit now.

All in all, I want this to be a bit of a back to basics, for the love of the
game project. I can churn out shit with Codex, but it doesn't spark the same
joy, we are Marie Kondo-ing this bitch.

## The steps

I'll have to pivot along the way I'm sure, but the basics would seem to be:

1. Learn to build a server in Go.
2. Learn to build a router in Go.
3. Learn to build a renderer in Go. (Go Templates?)
4. Learn to build durable basic auth.

I'm sure there will be a bunch of little shit along the way, but as best as I
can figure as of 11pm that should be the crux of it. I need to handle a page
request (the router), render the response, and serve the response. And I need to
be sure that I lock admin shit behind auth that can handle attacks from your
average script kid.

I figure the actual webpage part will be a fun little diversion when the Go and
server learning makes my silky smooth brain hurt.

## The Challenge

Not a single line of LLM code, no LLM READMEs or documentation. I consult the
docs, I do my best, I write ugly, horrible code that is beautiful because it's
mine. Once I have a functional webpage I buy the website and start migrating my
brand. Gives me time to stew on it as well so I'm not finding some clever way to
make myself feel better about doing this shit 4 times.
