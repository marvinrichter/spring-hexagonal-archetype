# AGENTS.md, spring-hexagonal-archetype

The generated project is the "after" state of all three patterns in
`jvm-modernisation-playbook`. Keep its module layout stable, because the
playbook's examples and text point at it.

The template carries one vertical slice, the Order domain, from REST to JPA.
Add a second slice or an extra feature only when Marvin asks for it; the
archetype is a reference, and every addition is something a reader has to
read past.

Maven Central gets a release by hand with `-P release`, which holds the
central-publishing and GPG plugins. The release workflow only cuts the
GitHub release: the repository has no Central or GPG secrets, and a plain
`mvn deploy` fails for lack of `distributionManagement` (fe26d0b).

This is an open-source project, not a consulting pitch: no freelance or
"available for hire" framing in the README or the generated files.
