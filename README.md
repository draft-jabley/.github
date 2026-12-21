# draft-jabley/.github

The organisation's profile page, [profile/README.md](profile/README.md),
which GitHub shows at https://github.com/draft-jabley.

Its list of drafts is made by [tools/drafts](tools/drafts), run by
[.github/workflows/profile.yml](.github/workflows/profile.yml) each night,
whenever anything here changes on `main`, and by hand from the Actions
tab (profile, Run workflow). It looks in every public repository that is
neither archived nor a fork for files named `draft-*.md` (kramdown-rfc)
or `draft-*.xml` (xml2rfc) at the top of its default branch, and takes
each draft's title, authors and abstract from there, and its latest
submitted revision from the Datatracker. A new draft repository appears
by the next morning, with nothing to do here.

The list is in the sections that [profile/sections](profile/sections)
gives, which says which drafts go where; a new draft lands in the
section with a bare `*` until it is given a place. Edit the text
around the `<!-- drafts:begin -->` and `<!-- drafts:end -->` lines in
profile/README.md freely; what is between them is rewritten, so
arrange the list in profile/sections rather than there.

To try it by hand, with gh(1), jq(1) and curl(1):

    tools/drafts fetch draft-jabley /tmp/drafts
    tools/drafts render draft-jabley /tmp/drafts profile/README.md profile/sections

Problems or suggestions: an issue or pull request here, or mail to
jabley@strandkip.nl.

The code is under the ISC licence in [LICENCE](LICENCE). The drafts it
lists are IETF Contributions, under the IETF Trust's terms.
