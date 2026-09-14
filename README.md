# Vibestudio template registry

The registry is the authoritative catalog of Vibestudio's official workspace
template repositories. `foundations` names the Base, Personal, and System
sources; `entries` names the optional templates and records their verified
published promotion. `development` names template-shaped development tooling
and the workspace templates that compose it locally without publishing it as
part of those templates.

Vibestudio development tooling clones and synchronizes this registry first,
then requires one local checkout for every catalog entry. Runtime releases do
not fetch this file: their exact template pins remain part of the signed release
configuration.
