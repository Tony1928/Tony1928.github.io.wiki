===python===
<pre>
Crawling restrictions in robots.txt
Example robots.txt on http://neuro.compute.dtu.dk with rule:
Disallow: /wiki/Special:Search
Meaning http://neuro.compute.dtu.dk/wiki/Special:Search should not be
crawled.
Python module robotparser for handling rules:
>>> import robotparser
>>> rp = robotparser.RobotFileParser()
>>> rp.set_url("http://neuro.compute.dtu.dk/robots.txt")
>>> rp.read()
# Reads the robots.txt
>>> rp.can_fetch("*", "http://neuro.compute.dtu.dk/wiki/Special:Search")
False
>>> rp.can_fetch("*", "http://neuro.compute.dtu.dk/movies/")
True
</pre>