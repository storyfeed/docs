# Changelog

## Unreleased

- Document `hide()`, which leaves records private to one audience (a note marked internal) out of a named feed using the model's own scope. Named Feeds gains a Hiding Private Records section, the testing page lists `FeedAudience::assertHides()`, and Composing Feed Entries uses `hide()` in place of the `query()` filter, which failed on PostgreSQL (storyfeed/storyfeed#312).

- Every verb the docs teach is one word. The world's check-ins are `arrive`, with payloads regenerated through core. Activity Scopes records `pay` from a `pay()` method in place of `confirm_payment`. Story Classes binds `reopen` in place of `re-open`, and says to name verb methods with one word. A world test now fails on any multi-word verb in a pack or passed to a verb API on a page (storyfeed/storyfeed#312).

- Retrieving Feeds and Named Feeds use one-word verbs: the sample note is `create`, `except()` drops it by that verb, the `query()` example leaves out activities on notes by their type, and the narrowed kitchen feed asks for `reprice` instead of `note`. The world's payloads are regenerated through core (storyfeed/storyfeed#312).

- Activity Content records its order note with `create`, like every new record, and declares the note's headline for its type with `Story::for(Note::class)->verb('create')`, in place of the `post` verb. The world's payloads are regenerated through core (storyfeed/storyfeed#312).

- Composing Feed Entries now uses one-word verbs (`log`, `expect`, `pay`, `create` for every new record), adds a Verbs section, lists object types with `objectType()` in every restricted feed, and shows how to keep records marked private (an internal note) off an audience's feed with a `query()` filter instead of a second verb (storyfeed/storyfeed#312).

- Add the Composing Feed Entries cookbook page: an 11-step procedure for adding a new kind of entry, four common mistakes with before-and-after code, and the rules for headlines, labels, roles, actors, payments, bodies, groups and audience feeds. Composing a Coherent Activity points to it (storyfeed/storyfeed#310).

- Document `children($limit)`, a presentation cap on every group's `children` list that leaves `count`, the headline and samples unchanged and sets `children_truncated` when it drops members (storyfeed/storyfeed#252).
- Document the page entity map: the paginator's top-level `entities` map, the entity `entity_ref` field (null off a page), the `storyfeed.payload.inline_entities` opt-out with `{type, id, entity_ref}` stubs at every depth, the always-empty `media` map in that mode, and resolving entities before media (storyfeed/storyfeed#249).
- Document `samples($limit)`, which caps every group's sample lists without changing the node's shape (storyfeed/storyfeed#248).
- Document two page media map caveats: `inline_media` off applies only to paginated output, never `get()`, and renderers need the whole paginator, not `->toArray()['data']`, with `appendPage()` merging maps for load-more (storyfeed/storyfeed#244).
- Document the page media map: the paginator's top-level `media` map, the entity `media_ref` field, the `storyfeed.payload.inline_media` opt-out, and how renderers resolve through the map with an inline fallback (storyfeed/storyfeed#244).
- Document render-time headline bindings: `FeedHeadline::make()->bind()` from a headline closure or a registered headline, merging with stored bindings (the render-time value wins), group behaviour, when to bind at render time instead of publish time, and the name rules (storyfeed/storyfeed#238).
- Document literal headline bindings: the Payload v1 `bindings` field on activity and group nodes, `bind()` and `bind:` when recording, the `add_bindings_to_feed_activities_table` upgrade, and `FeedItem::bindings()`. The Recording Value Changes recipe binds the names instead of concatenating them into the headline (storyfeed/storyfeed#237).
- Fix schema generation and document entity names for the consolidated v0.23 migrations (storyfeed/storyfeed#60).
